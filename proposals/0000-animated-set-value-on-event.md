---
title: Add Animated.setValueOnEvent for native-driven discrete events
author:
  - Eric Rozell
date: 2026-12-18
---

# RFC0000: Add Animated.setValueOnEvent for native-driven discrete events

## Summary

Add `Animated.setValueOnEvent(target, value, listener?)`, a declarative event-prop value that assigns a fixed numeric value to an `Animated.Value` on the native thread whenever a supported direct native event fires.

The API is intended for direct native events that represent discrete state transitions, such as focus, blur, pointer enter, and pointer leave on components that emit those events natively. Unlike `Animated.event`, it does not read a numeric value from the event payload. The native driver is always used and does not need to be configured by the caller.

## Basic example

```tsx
function FocusableCard() {
  const focused = useRef(new Animated.Value(0)).current;

  return (
    <Animated.View
      focusable
      onFocus={Animated.setValueOnEvent(focused, 1)}
      onBlur={Animated.setValueOnEvent(focused, 0)}
      style={{
        opacity: focused.interpolate({
          inputRange: [0, 1],
          outputRange: [0.7, 1],
        }),
        transform: [
          {
            scale: focused.interpolate({
              inputRange: [0, 1],
              outputRange: [1, 1.05],
            }),
          },
        ],
      }}
    />
  );
}
```

An optional listener can receive the normal JavaScript event argument when JavaScript dispatch occurs without driving the animated value update:

```tsx
<Animated.View
  onFocus={Animated.setValueOnEvent(focused, 1, event => {
    logFocus(event.nativeEvent);
  })}
/>
```

## Motivation

`Animated.event` is designed to extract numeric data from an event payload and map it to an animated value. This works well for continuous events such as scrolling or gestures:

```tsx
onScroll={Animated.event(
  [{nativeEvent: {contentOffset: {y: scrollY}}}],
  {useNativeDriver: true},
)}
```

Direct native events are different. Focus, blur, and pointer-boundary events frequently carry no numeric field that represents the state an animation needs. Applications instead want to assign a known state such as `1` when an event begins and `0` when it ends.

The common workaround is a JavaScript callback:

```tsx
onFocus={() => focused.setValue(1)}
onBlur={() => focused.setValue(0)}
```

That workaround has several limitations:

- The event must cross to the JavaScript thread before the animated value changes.
- A busy or suspended JavaScript thread can delay a visual response to native input or focus movement.
- The callback cannot provide the same native-thread behavior as a native-driven `Animated.event` mapping.
- Applications that need this behavior repeatedly must build their own imperative attachment and cleanup abstractions.

The desired constraints are:

1. The fixed-value update runs on the native thread as part of native event delivery.
2. The returned value can be assigned declaratively to a supported direct native event prop.
3. Callers do not need to understand event payload shape when no payload value is used.
4. Native-driver usage is not optional or separately configured.
5. An optional JavaScript listener can receive normal JavaScript event dispatch without becoming responsible for the animated update.
6. The event-prop value participates in the same attachment and cleanup lifecycle as other native-driven Animated events.

## Benefits and use cases

### Native-thread interaction state

A fixed event value can act as a native interaction-state source. Direct focus and blur events, plus non-bubbling `onPointerEnter` and `onPointerLeave` events, can set values such as `0` and `1` without waiting for JavaScript where the underlying component and platform expose them through supported native Animated attachment. Bubbling pointer-down and pointer-up events are a related use case that may require the event-handle extension described below.

That source can drive common interaction feedback including:

- focus and hover emphasis;
- immediate pointer-down and release feedback when supported by the attachment path;
- opacity, scale, translation, elevation, color, and other interpolated native-driven properties;
- focus-within or hover-within state emitted by a native group/container component; and
- state shared by several descendants that need to react to the same native event.

This API does not make JavaScript-synthesized events such as `Pressable.onPress` native. Pointer-event use cases also depend on the event attachment design described below; they are motivating cases, not an assumption that today's direct-event-only attachment already provides the required propagation semantics.

### Native event-to-animation handoff with tracking nodes

Animated supports a long-lived tracking relationship when an animation's `toValue` is another `Animated.Value`. Internally, the native graph represents this with a tracking node. The animation is started once, then retargets when the source value changes:

```tsx
function FocusableCard() {
  const focusedTarget = useRef(new Animated.Value(0)).current;
  const focusedProgress = useRef(new Animated.Value(0)).current;

  useEffect(() => {
    const trackingAnimation = Animated.spring(focusedProgress, {
      toValue: focusedTarget,
      useNativeDriver: true,
    });
    trackingAnimation.start();
    return () => trackingAnimation.stop();
  }, [focusedProgress, focusedTarget]);

  return (
    <Animated.View
      focusable
      onFocus={Animated.setValueOnEvent(focusedTarget, 1)}
      onBlur={Animated.setValueOnEvent(focusedTarget, 0)}
      style={{
        opacity: focusedProgress.interpolate({
          inputRange: [0, 1],
          outputRange: [0.7, 1],
        }),
        transform: [
          {
            scale: focusedProgress.interpolate({
              inputRange: [0, 1],
              outputRange: [1, 1.05],
            }),
          },
        ],
      }}
    />
  );
}
```

When focus changes, `setValueOnEvent` updates `focusedTarget` during native event delivery. The existing tracking node observes the new target and retargets the spring on the native side. JavaScript does not need to receive the event, call `setValue`, or start a new animation for each transition.

This separation is useful when the event state is discrete but the visual response should be continuous: the event source changes immediately, while the tracking animation defines how the rendered value approaches that source.

### One event source can fan out to a graph

A single event-driven value can feed multiple interpolations, derived Animated nodes, styles, and tracking animations. This keeps the interaction state authoritative while allowing each visual consumer to choose its own mapping or motion. It also avoids duplicating JavaScript listeners merely to keep several animated properties in sync.

### Immediate pointer feedback and Pressable-like primitives

`onPointerEnter` and `onPointerLeave` are non-bubbling W3C events. React Native marks them `skipBubbling: true` and emits enter/leave events for the relevant native nodes, so they are natural candidates for fixed native event values such as hover state.

`onPointerDown` and `onPointerUp` are different: they use phased capture/bubble propagation. A Pressable-like primitive that wants immediate native pressed feedback may need to register the fixed-value mapping through the native event handle for a particular host, rather than relying only on today's direct-event attachment path. That extension would need to define whether the mapping observes the event target, the current host during propagation, or both, and ensure the native update is not duplicated across the propagation path.

If that support is added, a primitive could expose a native-driven pressed value while retaining JavaScript Pressability for higher-level press recognition:

```tsx
<Animated.View
  onPointerDown={Animated.setValueOnEvent(pressed, 1)}
  onPointerUp={Animated.setValueOnEvent(pressed, 0)}
  style={{
    transform: [
      {
        scale: pressed.interpolate({
          inputRange: [0, 1],
          outputRange: [1, 0.96],
        }),
      },
    ],
  }}
/>
```

This would accelerate visual feedback only. It would not replace hit slop, cancellation, responder negotiation, keyboard activation, accessibility activation, or `onPress` semantics. Legacy `onTouchStart`/`onTouchEnd` have different touch/responder behavior and are not included in the initial guaranteed contract without separate validation.

### JavaScript observation remains optional

Some applications also need analytics, logging, accessibility coordination, or non-animation state updates. The optional listener supports those cases without putting the animated update behind JavaScript scheduling. Applications that need no JavaScript work can omit it entirely.

## Detailed design

### API

Add the following top-level export to `Animated`:

```ts
Animated.setValueOnEvent<T>(
  target: Animated.Value,
  value: number,
  listener?: (event: NativeSyntheticEvent<T>) => void,
): (...args: unknown[]) => void;
```

The return type is callback-compatible so it can be assigned to existing event props. In native-driver mode, however, it has the same runtime model as a native `Animated.event`: React Native treats it as an attachable Animated event value, not as a callback application code should invoke manually.

The supported contract is to pass it to a direct native event prop on a native-backed or Animated component. It can participate in `Animated.forkEvent` and `Animated.unforkEvent` in the same way as a native `Animated.event`. Calling the returned value manually, assigning it to a JavaScript-synthesized event such as `Pressable.onPress`, or using it on a component that does not forward a supported direct native event is outside the API contract.

`target` must be a scalar `Animated.Value`, and `value` must be a finite number. Passing a different node type, `NaN`, or either infinity throws during event creation in development. There is no JavaScript fallback when native attachment is unavailable.

### Native driver behavior

`setValueOnEvent` always uses the native driver. There is no `useNativeDriver` option and no JavaScript-driver mode.

When the event-prop value is attached to a native event, Animated registers an event mapping containing:

- the native tag of `target`;
- a fixed `constantValue`; and
- no event payload path.

When the event fires, the native event driver assigns `constantValue` to the target value node and propagates the resulting Animated graph update on the native thread. No event payload traversal and no JavaScript callback are required for that update.

The native event mapping contract therefore represents two distinct variants:

1. a payload mapping with a non-empty event path whose numeric payload value is assigned to the target node; or
2. a constant mapping with an explicitly present finite `constantValue` that is assigned without reading the payload.

Implementations must select the constant variant by field presence/nullability, not by truthiness, so `0` and negative values work correctly. An empty path is a transport detail for a constant mapping and must not independently mean “constant”; a mapping with neither a payload path nor an explicitly present constant value is invalid.

### Animated.Value semantics

The API installs a native event driver; it does not call the JavaScript `Animated.Value#setValue` method. Its value-node behavior matches a payload-driven native `Animated.event` mapping:

- the event writes the value node's native input while preserving the node's normal offset semantics;
- JavaScript reads are not synchronously updated, and `addListener` observations retain their existing asynchronous native-value semantics;
- attaching an event does not implicitly stop another active animation targeting the same value; and
- concurrent animation and event drivers targeting one value are unsupported because later native updates can overwrite earlier ones.

Applications should use a dedicated event-source `Animated.Value` and derive visual values from it, rather than simultaneously driving that source with timing, spring, decay, or another event mapping.

Creating this event makes `target` native-driven. The normal native-driver restrictions continue to apply: later JavaScript-driven animations on the same value and properties unsupported by the native driver are not made compatible by this API.

### Listener behavior

If `listener` is provided, it receives the normal JavaScript event argument when JavaScript dispatch occurs, using the same listener path as native-driven `Animated.event`.

The listener is observational:

- the native animated value update does not wait for JavaScript dispatch;
- a delayed JavaScript thread does not delay the native update;
- native and JavaScript observations are not atomic and no relative ordering guarantee is added;
- supplying a listener reintroduces JavaScript-thread event work;
- its return value is ignored; and
- it is removed when the Animated event detaches.

### Attachment and cleanup

The returned Animated event value uses the existing `AnimatedEvent` lifecycle. React Native attaches the native event mapping when it is mounted on a supported direct native event prop and removes it when the prop changes or the component unmounts.

This avoids requiring application code to hold a host ref, call `Animated.attachNativeEvent`, or implement effect cleanup for the common JSX use case.

### Relationship to Animated.event

`Animated.event` remains unchanged and remains the preferred API when an animated value comes from event payload data.

Use `Animated.event` for continuous payload mapping:

```tsx
onScroll={Animated.event(
  [{nativeEvent: {contentOffset: {y: scrollY}}}],
  {useNativeDriver: true},
)}
```

Use `Animated.setValueOnEvent` for fixed state transitions:

```tsx
onFocus={Animated.setValueOnEvent(focused, 1)}
onBlur={Animated.setValueOnEvent(focused, 0)}
```

The APIs are complementary rather than interchangeable.

### Supported events and platforms

The initial contract is limited to direct native event props supported by native Animated attachment. Focus, blur, pointer enter, and pointer leave are motivating categories only where the underlying native-backed component and platform emit them as direct native events.

The proposal does not add events, convert bubbling events into direct events, or make JavaScript-synthesized callbacks native. For example, `Pressable.onPress` is produced by Pressability and is not made compatible by this API. Events that require payload inspection, branching, incrementing, toggling, or JavaScript gesture/state logic still need another mechanism.

An unsupported attachment must not silently fall back to a JavaScript-driven value update. Development builds should surface the same attachment diagnostics as native `Animated.event`; production behavior follows the existing native Animated attachment contract. The first implementation should provide parity across the supported Android, Apple, and cross-platform C++ Native Animated implementations.

### Multiple values

One `setValueOnEvent` event-prop value updates one `Animated.Value`. This keeps the common case explicit and gives the API an attachable event value rather than a mapping-token return type.

Applications that need to update multiple native animated values from one event can continue to use lower-level Animated infrastructure. A future composition API could be considered separately if this becomes a common public use case.

### Testing and documentation

The implementation should include:

- native unit tests for constant event mappings on Android, Apple, and C++;
- Fantom integration tests proving that the value changes without reading the event payload;
- Fantom coverage for `0`, negative values, the optional listener, rerender replacement, and unmount cleanup;
- validation tests for non-finite values and non-`Animated.Value` targets;
- focused tests documenting active-animation interaction, offsets, native value listeners, and multiple mappings targeting one value;
- Flow and TypeScript declarations;
- an RNTester example demonstrating a native fixed-value update and optional listener; and
- Animated API documentation that distinguishes fixed-value discrete events from payload-driven `Animated.event` mappings.

## Drawbacks

- **Additional public API surface:** This adds another way to create an Animated event handler and requires documentation that clearly separates it from `Animated.event`.
- **Specialized operation:** The API intentionally handles one narrow case: assigning one scalar value when an event fires. It is not a general event transformation API.
- **Native implementation work:** Every Native Animated implementation must understand constant event mappings and reject malformed mappings consistently.
- **Listener ambiguity:** A third positional callback is concise, but a configuration object would be more extensible if additional options are ever needed.
- **Callback-compatible type versus runtime value:** Event props are typed as callbacks, while native `Animated.event` values have special attachment behavior and are not ordinary callbacks application code should invoke. This API inherits that mismatch.
- **Native-driver lock-in:** The target becomes native-driven and inherits the existing restrictions on mixing native and JavaScript drivers or targeting unsupported properties.
- **Event support is still platform-dependent:** The API cannot make an event native-drivable if the underlying component or platform does not emit it through the supported direct native event path.
- **Handler creation in render:** Like `Animated.event`, callers may create a new handler during render. Existing Animated event reconciliation rules apply, but documentation should avoid implying that handler identity is stable.

## Alternatives

### Use a JavaScript event callback

```tsx
onFocus={() => focused.setValue(1)}
```

This is the simplest API, but it makes the JavaScript thread responsible for the update. It does not satisfy the native-thread timing requirement.

### Return a mapping token for Animated.event

```tsx
onFocus={Animated.event(
  [{nativeEvent: Animated.setValueOnEvent(focused, 1)}],
  {useNativeDriver: true},
)}
```

This reuses the `Animated.event` mapping grammar, but it is difficult to read:

- `setValueOnEvent` appears to return a handler but actually returns a mapping token;
- callers must add a synthetic `nativeEvent` mapping even though the payload is ignored;
- callers must redundantly specify `useNativeDriver: true`; and
- the common one-line JSX use case becomes significantly more verbose.

For these reasons, this proposal makes `setValueOnEvent` return the handler directly.

### Extend Animated.event configuration

For example:

```tsx
Animated.event([], {
  setValue: {target: focused, value: 1},
  useNativeDriver: true,
})
```

This keeps one event factory, but combines payload mapping and fixed assignment in a configuration object whose relationship to the mapping array is unclear. It also retains a redundant native-driver option for an operation that only makes sense natively.

### Add Animated.constantEvent or Animated.eventValue

These names emphasize that a constant is involved, but are less direct about the side effect. `setValueOnEvent(target, value)` reads as an imperative sentence while still returning a declarative handler.

### Use Animated.attachNativeEvent directly

Imperative attachment can express the native operation at a lower level, but application code must manage host refs, native event names, attachment timing, replacement, and cleanup. That is appropriate infrastructure but not an ergonomic public JSX API.

### Generalize to arbitrary event worklets

A broader native event callback or worklet API could express this behavior and much more. That would introduce a larger execution model, serialization surface, and teaching burden for a case Native Animated can represent as a small constant mapping. This proposal does not preclude such an API.

## Adoption strategy

This is an additive API and does not break existing code.

Applications can adopt it incrementally by replacing JavaScript callbacks that only assign fixed values to native-driven `Animated.Value` instances:

```tsx
// Before
onFocus={() => focused.setValue(1)}
onBlur={() => focused.setValue(0)}

// After
onFocus={Animated.setValueOnEvent(focused, 1)}
onBlur={Animated.setValueOnEvent(focused, 0)}
```

No codemod is required. An automated migration should only transform callbacks whose complete behavior is a fixed `Animated.Value.setValue` call; callbacks with additional logic should either use the optional listener deliberately or remain unchanged.

The native constant-mapping infrastructure can be implemented and validated independently, but application adoption of this public API should follow RFC acceptance.

## How we teach this

The main distinction should be taught in terms of where the new value comes from:

- **Value comes from the event payload:** use `Animated.event`.
- **Value is known when declaring the handler:** use `Animated.setValueOnEvent`.

The Animated documentation should place the two APIs together and use paired examples, such as scroll-position mapping versus focus-state assignment. The native-driver behavior should be explicit: `setValueOnEvent` is always native-driven, while `Animated.event` continues to use its existing configuration.

RNTester should include a small example in which an event changes an animated property to a fixed value and an optional listener updates non-animation UI. This demonstrates that the listener is optional and separate from the native update.

## Unresolved questions

- Should the optional listener remain a third positional argument, or should the API accept a configuration object such as `{listener}` for future extensibility?
- Should the first release support only scalar `Animated.Value`, or is there a compelling fixed-value use case for `Animated.ValueXY`?
- Is updating one target per handler sufficient, or should the public API include native composition for multiple fixed assignments from one event?
- Should the API name emphasize assignment (`setValueOnEvent`) or event creation (`eventWithValue` / `constantEvent`)?
- Are there event categories for which native Animated attachment semantics differ enough that the initial documentation should explicitly exclude them?
- Should bubbling `onPointerDown`/`onPointerUp` be supported through a native event-handle attachment, and if so should a mapping observe only its native target or each current host in the propagation path?
