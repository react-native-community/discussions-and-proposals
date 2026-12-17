---
title: Web error reporting in React Native
author: Rubén Norte
date: 2026-12-16
---

# RFC0000: Web error reporting in React Native

## Summary

This is a proposal to use the Web’s `reportError()` and Window `error` events for JavaScript error reporting in React Native. Code can report a failure without throwing it from the current call, and applications and libraries can observe failures without replacing a global handler. Window `unhandledrejection` and `rejectionhandled` events let the same observers track unhandled promise rejections and learn when they are later handled. `console.error()` remains the API for diagnostics that should not be treated as uncaught errors.

The scope is JavaScript error reporting in the initialized React Native runtime. We propose migrating away from `ErrorUtils` and `ExceptionsManager.handleException()` together, after a compatibility period. This proposal does not change the default production runtime shutdown policy or cover native crashes.

## Basic example

An application or telemetry library can listen without taking over React Native’s default reporting:

```javascript
function installErrorObserver(sendToTelemetry) {
  function onError(event) {
    sendToTelemetry(event.error);
  }

  window.addEventListener('error', onError);
  return () => window.removeEventListener('error', onError);
}
```

Separately, code can report a failure it has caught without rethrowing it or scheduling a timer just to throw it:

```javascript
try {
  initializeRequiredState();
} catch (error) {
  reportError(error);
}
```

The listener runs synchronously. It does not need to call a saved handler or do anything to preserve default reporting. An application that deliberately wants to suppress the default action can call `event.preventDefault()` inside its listener. That is not necessary for telemetry.

If the application can recover and only wants a diagnostic, use `console.error()` instead:

```javascript
function loadPreferences(rawPreferences) {
  try {
    return JSON.parse(rawPreferences);
  } catch (error) {
    console.error('Could not read saved preferences; using defaults.', error);
    return defaultPreferences;
  }
}
```

Promise rejections are observed separately. A library can correlate the two events by promise identity:

```javascript
const outstanding = new WeakMap();

window.addEventListener('unhandledrejection', event => {
  outstanding.set(event.promise, {reason: event.reason});
});

window.addEventListener('rejectionhandled', event => {
  outstanding.delete(event.promise);
});
```

## Motivation

React Native has several ways to report a JavaScript error: `console.error()`, `ErrorUtils.reportError()`, `ErrorUtils.reportFatalError()`, `ExceptionsManager.handleException(error, isFatal)`, and throwing in a new task, for example `setTimeout(() => { throw error; }, 0)`. The differences are hard to infer from the names. The entry point determines when an error is reported, whether a custom handler sees it, whether LogBox opens its inspector or shows a notification, and what reaches native code. A timer rethrow also moves the report out of the current call, even if the caller only wanted to report a value.

Observation is coupled to replacement. A library that calls `ErrorUtils.setGlobalHandler()` must decide whether and how to forward to the previous handler. Two libraries can independently make reasonable choices and still hide an error from each other or from React Native. The application reporting a failure often does not even know which library installed the handler.

We want three operations that developers can choose by intent: **report a failure, observe failures, or log a diagnostic**. Multiple observers should coexist, suppression should be explicit in the new API, and call sites and observers should be able to migrate independently. Adopting Web APIs also lets cross-platform libraries share their reporting and observation code rather than keeping a React Native-specific adapter indefinitely. This follows the approach in [RFC0744: Well-defined event loop processing model](https://github.com/react-native-community/discussions-and-proposals/blob/main/proposals/0744-well-defined-event-loop.md): adopt the Web semantics that matter to shared JavaScript, while documenting the host-specific behavior.

Promise rejection tracking has a similar gap: the existing development diagnostic is visible in the console, but libraries cannot subscribe to the original promise and reason, or detect a later handler, through a public API. Rejections should remain distinguishable from uncaught exceptions, without requiring libraries to replace the engine’s rejection tracker.

## Detailed design

### API reference

- **`reportError(value): void`** reports a value as if it were uncaught. It accepts any JavaScript value, including an explicit `undefined`. Omitting the argument is a `TypeError`. Calling it does not itself throw the supplied value.
- **`window.addEventListener('error', listener)`** observes an `ErrorEvent` when the runtime reports an error. The runtime creates a trusted, cancelable, non-bubbling event and dispatches it at `window`. `event.error` holds the value being reported; it is not necessarily an `Error`. `event.message` is a readable string. `ErrorEvent` also exposes the standard `filename`, `lineno`, and `colno` fields, but callers should not assume the runtime can supply a source location for every report.
- **`event.preventDefault()`** during dispatch suppresses React Native’s default action, not the other listeners. `stopPropagation()` is not a substitute for cancellation. Constructing and dispatching an `ErrorEvent` yourself does not make it trusted or invoke the runtime’s error reporter.

This is based on HTML’s [report an exception](https://html.spec.whatwg.org/multipage/webappapis.html#report-an-exception) algorithm. Ordinary event ordering applies. For example, a capture listener on `window` can add context to a mutable `event.error` before non-capture listeners run. It should not assume that the value is mutable or even an object. Other capture listeners still run in registration order.

### Reporting and default actions

```text
Before
  Uncaught throw / timer rethrow / ErrorUtils → replaceable global handler
  ExceptionsManager.handleException          → direct exception reporting
  console.error                              → output + diagnostic capture

After
  Uncaught throw / reportError → synchronous Window error event
    canceled                   → no default action
    uncanceled                 → console output + host error reporting
  console.error                → output + diagnostic capture, no Window error event
```

In development, LogBox observes Window `ErrorEvent`s for its inspector after startup, including events dispatched by application code. A synthetic event can appear in LogBox without triggering the runtime’s default console or native reporting. Ordinary console diagnostics can still produce notifications. LogBox honors cancellation, including by a listener registered after it. The default console print goes through the existing console chain so that Metro, React Native DevTools, and application wrappers still receive it. React Native does not capture that same print as a second diagnostic or native report. In production, an uncanceled failure reaches native as a fatal report; ordinary console errors can produce a nonfatal native report, subject to existing filtering and `console.reportErrorsAsExceptions`.

React errors that escape an error boundary use the failure path. When React catches an error in a boundary, React Native shows it through the Window/LogBox path in development; in production it remains a nonfatal console diagnostic. Handling errors in a boundary is still how applications render a fallback UI. Observing a Window error is not a recovery mechanism.

During dispatch, an error thrown by a listener or reported from a listener does not dispatch another Window `error` event. It can still be logged and reported independently of the original error. Reports made during the console print for an already-reported error are ignored so that a console wrapper cannot recursively report the same failure. Each framework wrapper guards its own work without swallowing exceptions from a previous console implementation.

**Production runtime shutdown is unchanged.** The native host still applies the existing policy to an uncanceled fatal report. Only the scheduler’s own fatal handoff can clear pending scheduler and rendering work; calling `reportError()` explicitly, including from a listener, does not inherit that behavior. We plan to revisit automatic shutdown separately after rollout. This proposal does not promise that a runtime continues after a fatal report.

### Recoverable errors and console observation

Use `console.error(error)` for a recoverable failure you have handled and want to log. It is the recommended replacement for `ErrorUtils.reportError(error)` and `ExceptionsManager.handleException(error, false)` when the intent is diagnostic. It does not dispatch a Window `error` event and is not a drop-in replacement for the legacy APIs’ native reporting behavior. Console diagnostics are subject to the existing console reporting policy. If a diagnostic must reach telemetry, send it explicitly.

Use `reportError(error)` to report a failure as uncaught without throwing it from the current call. Throw when the failure should propagate to a caller or an error boundary. The new JavaScript APIs do not take a fatal/nonfatal flag. Removing that distinction from native reporting or changing the default production shutdown policy is outside this proposal.

There is no new JavaScript console subscription API. As on the Web, a library can wrap `console.error()` and forward to the previous implementation. The wrapper can also see the default console print for a failure already observed through a Window `error` listener, so telemetry that uses both should avoid counting it twice. React Native–specific reporting integrations belong in the native host. A programmatic console log API is outside this proposal.

### Synchronous event listeners

Like on the Web, event listeners run synchronously once dispatch starts, even for promise rejection events that are dispatched in a later task. A slow listener delays other listeners, the default action, and other JavaScript work. Keep listeners fast: capture the data you need and defer expensive processing or telemetry to a later task. Making a listener `async` does not defer the work it does before its first `await`. If you intend to suppress the default action, call `preventDefault()` during dispatch, before deferring or awaiting work. Deferred work is not guaranteed to run if the host shuts down the runtime.

### Promise rejection events

Both events are trusted, non-bubbling `PromiseRejectionEvent`s dispatched at `window`. The read-only `promise` and `reason` properties hold the original promise and its rejection value, without wrapping the value in an `Error`.

- **`unhandledrejection`** is delivered in a later task. After draining all microtasks, including microtasks queued by other microtasks, React Native’s runtime scheduler snapshots the promises that are still unhandled. The delivery task checks each promise again before dispatch, so attaching a handler at any point before notification prevents the event. The event is cancelable: `preventDefault()` suppresses the default development console diagnostic, but does not attach a rejection handler or change the promise’s state.
- **`rejectionhandled`** is delivered in a later task when a handler is attached to a promise that was still unhandled after its notification. It is delivered once, even if the earlier event was canceled, and is not cancelable. Attaching the handler during the `unhandledrejection` dispatch does not produce a second event.

An unhandled rejection is not sent through `reportError()` and does not also produce a Window `error` event or a fatal native report. By default, React Native logs uncanceled rejections as diagnostics in development. The events are available in both development and production on supported Hermes runtimes; production does not add a default rejection diagnostic. Other Promise implementations that cannot supply the original promise keep their existing behavior rather than emitting an event with a substitute promise.

This follows HTML’s [unhandled promise rejection](https://html.spec.whatwg.org/multipage/webappapis.html#unhandled-promise-rejections) model. Hermes reports rejection and handler attachment to React Native synchronously, without diagnostic timers. The Web events use the scheduler checkpoint and a later task, not a fixed grace period. Applications should not rely on ordering relative to unrelated timers.

The legacy React Native development diagnostic keeps its existing grace periods: 100 ms for `ReferenceError`, `TypeError`, and `RangeError`, and 2 s for other rejections. React Native owns those delays rather than Hermes. A handler attached before the deadline suppresses the diagnostic; a handler attached after it was logged produces the existing follow-up warning.

### LogBox as a consumer

The exception reporter does not need to know about LogBox. A userland LogBox could listen for `error` and promise rejection events, track later-handled rejections by promise identity, and use the console for ordinary diagnostics. LogBox stays in React Native in this proposal; the separation is what makes a userland implementation possible.

### Compatibility with installed legacy handlers

While the legacy APIs are available, a temporary adapter consults a handler installed through `ErrorUtils.setGlobalHandler()` before Window dispatch for public `reportError()`, `ErrorUtils.reportFatalError()`, and uncaught scheduler errors. This preserves the existing handler’s ability to replace default reporting without hiding failures from new observers.

| What the legacy handler does | What Window listeners see | What React Native does by default |
| --- | --- | --- |
| No custom handler is installed | The original error, not canceled | Reports the original error unless a listener cancels |
| Returns without synchronously calling the saved default handler | The original error, already canceled | Does not report it again |
| Synchronously forwards to the saved default handler | The original error, not canceled | Uses the first forwarded value for the default console/native report unless a listener cancels |
| Throws | The original error, not canceled | Falls back to reporting the original error unless a listener cancels |

The old handler is not installed as a Window listener. Forwarding does not redispatch the event; multiple forwards during the handler call still produce one event. An asynchronous forward cannot change the default action of that event. The adapter is separate from the Web reporter so it can be deleted with the old entry points. Legacy soft-reporting APIs retain their stronger native-reporting behavior while supported. Migrating a soft report to `console.error()` deliberately picks ordinary diagnostic behavior rather than preserving that stronger contract.

### Startup

Install reporting as soon as `window` is an `EventTarget`, before DOM and Performance setup. Early error events use the same native monotonic clock as `performance.now()` for their timestamps. Errors before the JavaScript reporter is installed still use the existing startup fallback; a listener installed later is not promised a replay of startup failures.

## Drawbacks

- We temporarily support two ways to customize reporting. Preserving the old global handler’s suppression semantics means a new listener can see an event that is already canceled, even if no Window listener canceled it.
- Synchronous dispatch makes listeners responsible for keeping their work short (see [Synchronous event listeners](#synchronous-event-listeners)). A listener that cancels the event can hide the default LogBox or native report.
- Removing the legacy APIs is a breaking change. A soft-report migration can change whether a record reaches native telemetry, and a timer-rethrow migration changes timing. Neither is safe as an unconditional search-and-replace.
- A library can implement its own observer list, but it cannot reliably reproduce runtime-generated events, React and scheduler integration, or the native default policy in user space.

## Alternatives

- **Keep `ErrorUtils` and add a subscription API.** This avoids removing APIs but leaves React Native-specific reporting and observation entry points alongside the Web equivalents, with no obvious migration for shared libraries.
- **Make `reportError()` bypass the legacy handler immediately.** Simpler during rollout, but migrating an application call site could silently bypass a telemetry or suppression policy installed by a dependency that has not updated yet.
- **Use the old handler as a Window listener.** This makes cancellation and replacement depend on listener registration order. It is also awkward to distinguish what observers should see from what gets forwarded to native. The temporary adapter makes that distinction explicit.
- **Route every `console.error()` through Window.** This conflates diagnostics with failures and would turn routine logs into uncaught-error signals. It would also make forwarding errors to the console a source of duplicate reports.

## Adoption strategy

1. **Canary: introduce the Web APIs without deprecation warnings.** Keep the legacy behavior when the rollout flag is off. Let applications and libraries try reporting and observing independently, including both promise rejection events on supported runtimes.
2. **During rollout: migrate React Native and Metro.** Use `reportError()` for failures and `console.error()` for soft diagnostics. Retain the flag-off behavior and startup fallback. Metro must also continue to work with older React Native runtimes and outside React Native.
3. **Stable: make the Web path unconditional, then deprecate together.** Add annotations and one-time development warnings for legacy entry points after the framework’s own callers have migrated. Keep the adapter for applications and libraries during the migration window.
4. **After the migration window: remove the old APIs and the adapter together.** Coordinate with maintainers of error monitoring SDKs and frameworks before removing `ErrorUtils` and `ExceptionsManager.handleException()` from the initialized runtime. Keep the pre-initialization fallback.

| Existing use | Migration |
| --- | --- |
| `ErrorUtils.reportFatalError(error)` or `ExceptionsManager.handleException(error, true)` | Use `reportError(error)` when the intent is to report a failure. |
| `setTimeout(() => { throw error; }, 0)` used only to report | Use `reportError(error)`. Keep the task boundary if deferral is intentional. |
| `ErrorUtils.setGlobalHandler()` used for telemetry | Use a Window `error` listener. Do not forward to a saved handler or cancel by default. If an SDK intentionally replaces default reporting, migrate that policy explicitly and avoid running both hooks for the same report. |
| `ErrorUtils.reportError(error)` or `ExceptionsManager.handleException(error, false)` | Use `console.error(error)` for a diagnostic. If the caller needs guaranteed telemetry delivery independently of console policy, send that telemetry directly. |
| `ErrorUtils.applyWithGuard()` or related helpers | Use ordinary `try`/`catch` where a boundary is needed, and decide explicitly whether to recover, log, report, or rethrow. |
| `HermesInternal.enablePromiseRejectionTracker()` used to observe unhandled rejections | Use Window `unhandledrejection` and `rejectionhandled` listeners on supported runtimes. The old Hermes callbacks retain their arguments, but no longer wait. If you need a fixed grace period, implement it in your integration. Do not install a second Hermes tracker alongside the Web events. |

A codemod could flag legacy calls and suggest replacements. Handler registration, guard helpers, and timer rethrows need review because the intent is not always visible in the syntax. Libraries that support versions without Web reporting should feature-detect `globalThis.reportError` and keep a fallback until their minimum supported version includes it; `window.addEventListener` alone does not prove that the runtime emits these error events.

## How we teach this

Document three jobs: **report a failure** with `reportError(value)`; **observe failures** with a Window `error` listener; **log a diagnostic** with `console.error()`. Link to the Web API documentation for the common behavior and explain LogBox, native reporting, and runtime shutdown as React Native-specific defaults. Teach React error boundaries separately as a way to recover UI, not as a replacement for global telemetry. Document that `unhandledrejection` observes a rejected promise, `rejectionhandled` tells you it later acquired a handler, and canceling a rejection event only suppresses the default diagnostic.

The migration guide should show the reporting and observation migrations independently, including an example of a library that only observes and one that intentionally cancels. Release notes should distinguish when the Web APIs become available, when legacy APIs begin warning, and when they are removed.

## Unresolved questions

- What migration window gives error monitoring SDKs and frameworks enough time before removal, and which integrations should we validate before closing it?
- What should replace the default production shutdown policy after rollout? That decision belongs to a separate proposal.
