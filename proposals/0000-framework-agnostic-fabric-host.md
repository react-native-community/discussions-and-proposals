---
title: Framework-Agnostic C++ Fabric Host Contract
author:
  - Birk Skyum
date: 30.11.2026
---

# RFC0000: Framework-Agnostic C++ Fabric Host Contract

## Summary

[RFC 1018](https://github.com/react-native-community/discussions-and-proposals/blob/main/proposals/1018-cxx-strict-api.md) introduces three visibility tiers for React Native's C/C++ API (`public`, `for frameworks`, and `private`) and puts `uimanager`, `mounting`, `scheduler`, `runtimescheduler`, and `runtime` into the `for frameworks` tier. This RFC builds on that boundary to define the small, concrete contract needed for non-React renderers (such as Solid, Vue, Svelte, or custom native hosts) to drive Fabric directly over JSI without running React Fiber.

Specifically, this proposal:

- keeps layout measurement (`dom::measure`) reachable from the `for frameworks` tier rather than hiding `react/renderer/dom:dom` as private,
- adds an opaque, JSI-free constructor to `InstanceHandle` so non-React hosts do not allocate a JS object and `jsi::WeakObject` per shadow node,
- fixes two `UIManager` cloning/command pitfalls (`TextInput` native-state rebasing and Yoga constant-count sibling-family reorders),
- makes `UIManager::addEventListener`, `UIManagerMountHook`, and canonical (non-`"top*"`) event names symmetric across iOS and Android, and
- adds an empty-surface lifecycle on `RCTHost` and `ReactHost` that supports reload rebinding and non-terminating stop without `AppRegistry`.

## Basic example

With these changes, a non-React JSI host can mount, update, measure, handle events, and tear down a Fabric surface using only `public` and `for frameworks` headers:

```cpp
#include <React/RuntimeScheduler.h>
#include <react/renderer/core/EventListener.h>
#include <react/renderer/core/InstanceHandle.h>
#include <react/renderer/core/RawProps.h>
#include <react/renderer/dom/DOM.h>
#include <react/renderer/uimanager/UIManager.h>
#include <react/renderer/uimanager/UIManagerMountHook.h>

using namespace facebook::react;

// Create a node with an opaque integer handle instead of a Fiber JS object.
auto handle = InstanceHandle::createOpaque(tag, hostNodeId);
auto node = uiManager.createNode(
    tag,
    "RCTView",
    surfaceId,
    RawProps{runtime, jsPropsObject},
    std::move(handle));

// Clone with newest native-state rebasing and Yoga family-order invalidation.
auto updated = uiManager.cloneNode(*node, nextChildren, RawProps{runtime, nextProps});

// Commit atomically to an empty surface started without AppRegistry.
uiManager.completeSurface(
    surfaceId,
    rootChildren,
    {
        .enableStateReconciliation = true,
        .mountSynchronously = true,
        .source = ShadowTree::CommitSource::Unknown,
    });

// Read current-revision layout through the same framework-tier boundary.
auto metrics = dom::measure(uiManager, *updated);
```

## Motivation

[RFC 0759](https://github.com/react-native-community/discussions-and-proposals/blob/main/proposals/0759-react-native-frameworks.md) decoupled application CLIs and project tooling from React Native Core, and RFC 1018 is defining which C++ headers belong to React Native's `for frameworks` tier. Together, they point toward a clean split between Fabric as a cross-platform native rendering engine and React as the default reconciler on top of it.

While building and shipping a zero-React Fabric host ([`@solidnative-dev/fabric-host`](https://github.com/solid-native/solid-native/tree/main/packages/fabric-host)) across React Native `0.87.0` and `0.88.1` on physical iOS and Android devices, we found that Fabric is already close to framework-agnostic. Only 36 React Native headers were needed in total (16 cross-platform C++ headers plus 20 platform shell/JNI headers, tracked in [`react-native-boundary.json`](https://github.com/solid-native/solid-native/blob/main/packages/fabric-host/native/react-native-boundary.json)), and upgrading from `0.87.0` to `0.88.1` required no behavioral native code changes.

However, calling Fabric without React Fiber currently runs into six specific gaps where Fiber assumptions leak into C++ or platform shells:

1. `react/renderer/dom:dom` is marked private in RFC 1018. Synchronous layout measurement (`dom::measure`) is a core primitive for keyboard avoidance, scroll targeting, and inspector overlays, and there is no equivalent measurement entry point in `uimanager` alone.
2. `InstanceHandle` requires `(jsi::Runtime &, jsi::Value, Tag)` and stores a `jsi::WeakObject` referencing a JS Fiber `stateNode`. A host that tracks nodes by integer ID has to synthesize and freeze a dummy JS object for every shadow node, keep it alive in a side table, and destroy the entire shadow tree before Hermes tears down so retained `WeakObject`s do not outlive the runtime.
3. Stateful native views (`TextInput`, `ScrollView`) advance shadow-node state on the mounting thread between JS commits. If a host clones a retained `ShadowNode` or dispatches a command without first calling `UIManager::getNewestCloneOfShadowNode`, it forks from an obsolete `mostRecentEventCount` and Fabric rejects subsequent `setTextAndSelection` commands as stale.
4. `UIManager::cloneNode` with a new child list delegates to Yoga's clone comparison, which compares child counts and styles rather than sibling family identity order. Reordering equally styled siblings without changing child count can leave Yoga layout marked clean and keep stale native screen positions until the host clones empty and re-appends via `UIManager::appendChild`.
5. Event interception and surface lifecycle behave differently on iOS and Android:
   - `EventEmitter::dispatchEvent` rewrites native event names with the legacy `"top"` prefix (`touchEnd` becomes `topTouchEnd`) before `EventListener` runs.
   - Android classifies some events with different priority categories than iOS (for example `scrollEndDrag` arrives with an unspecified category and `Image.load` as continuous).
   - On Android, `UIManager::addEventListener` and `UIManager::registerMountHook` work directly in C++; on iOS, registering an `EventListener` requires Objective-C++ plumbing through `RCTSurfacePresenter` / `RCTScheduler`.
   - `RCTHost` only automatically rebinds surfaces created via its `AppRegistry`-backed factory during dev reloads, so directly started surfaces must manually rebind to the replacement `RCTSurfacePresenter`.
6. Native modules built on Nitro (`react-native-vision-camera` v5 `PreviewView`, for example) pass live `jsi::HostObject` references as Fabric props. `RawProps(folly::dynamic)` cannot carry them, so hosts depend on `RawProps(jsi::Runtime &, const jsi::Value &)` being a supported, non-deprecated path.

Addressing these gaps in React Native Core lets RFC 1018's `for frameworks` tier actually serve non-React renderers without duplicating Fabric or maintaining private workarounds per release.

## Detailed design

This proposal stays within RFC 1018's existing `public` / `for frameworks` / `private` visibility model rather than introducing a parallel wrapper library.

### 1. Reclassify `dom::measure` for frameworks

In RFC 1018, `react/renderer/dom:dom` is listed as `private`. Either move `react/renderer/dom/DOM.h` (or a narrower measurement header containing `dom::measure`, `dom::measureInWindow`, and `dom::measureLayout`) into the `for frameworks` tier guarded by `FrameworksGuard.h`, or expose an equivalent measurement method directly on `UIManager`.

A framework host needs the following existing `for frameworks` targets from RFC 1018 to remain reachable under `RN_ALLOW_FRAMEWORKS`:

- `react/renderer/uimanager:uimanager` (`UIManager`, `UIManagerBinding`, `UIManagerMountHook`)
- `react/renderer/mounting:mounting` (`ShadowTree`, `MountingCoordinator`)
- `react/renderer/scheduler:scheduler` (`SurfaceHandler`)
- `react/renderer/runtimescheduler:runtimescheduler` (`RuntimeScheduler`, `RuntimeSchedulerBinding`)
- `react/runtime:runtime` (`JSRuntimeFactoryCAPI`, `JBindingsInstaller`)
- `react/renderer/dom:dom` (measurement subset)

Together with `react/renderer/core` (`ShadowNode`, `ShadowNodeFamily`, `RawProps`, `RawEvent`, `EventListener`, `InstanceHandle`, `ReactPrimitives`) and `jsi`, these form the complete cross-platform host seam.

### 2. Opaque, JSI-free `InstanceHandle`

Extend `facebook::react::InstanceHandle` with a factory that stores a `Tag` and an opaque `uint64_t` host identifier without creating a `jsi::WeakObject`:

```cpp
class InstanceHandle final {
 public:
  // Existing React Fiber constructor (unchanged).
  InstanceHandle(
      jsi::Runtime &runtime,
      const jsi::Value &instanceHandle,
      Tag tag);

  // Framework-neutral handle with no JSI WeakObject allocation.
  static std::shared_ptr<const InstanceHandle> createOpaque(
      Tag tag,
      uint64_t hostNodeId);

  Tag getTag() const;
  std::optional<uint64_t> getOpaqueHostNodeId() const;
  jsi::Value getInstanceHandle(jsi::Runtime &runtime) const;
};
```

When an `InstanceHandle` is created via `createOpaque`:

- `getOpaqueHostNodeId()` returns the `hostNodeId`.
- `getInstanceHandle(runtime)` returns `jsi::Value::undefined()` (or throws in debug builds if React's Fiber event emitter attempts to read a JS `stateNode` from an opaque handle).
- Destroying the `InstanceHandle` after Hermes has shut down performs no JSI calls and cannot trigger a use-after-free on `WeakObject`.

### 3. `UIManager` cloning and Yoga reorder semantics

Two behaviors in `UIManager` currently require subtle host-side workarounds:

1. **Yoga sibling-family reorder invalidation:** When `UIManager::cloneNode` receives a replacement `children` list, compare sibling families with `ShadowNode::sameFamily` in addition to child count and style. When child count is unchanged and styles match, a permutation of sibling families must still mark the Yoga node dirty so layout updates on screen. When all sibling families match in order (prop-only child updates), keep the existing fast path.
2. **Newest-clone rebasing contract:** Document clearly on `UIManager::cloneNode`, `UIManager::dispatchCommand`, and `UIManager::sendAccessibilityEvent` whether callers must pass the result of `UIManager::getNewestCloneOfShadowNode` for stateful views, or offer an opt-in flag / helper so hosts do not silently fork stale `TextInput` or `ScrollView` state.

### 4. Supported JSI `RawProps` path for opaque native resources

Mark `RawProps(jsi::Runtime &, const jsi::Value &)` as the supported `RawProps` constructor for framework hosts and keep `RawProps(folly::dynamic)` clearly documented as legacy/diagnostic.

Preserve the current behavior where `jsi::Object` / `jsi::HostObject` properties on the passed `jsi::Value` flow intact into generated Fabric component `Props` parsers (allowing libraries like Nitro Modules to pass `HybridObject` handles as props without serializing through `folly::dynamic`).

### 5. Cross-platform event listener and mount hook parity

- Expose `UIManager::addEventListener` and `UIManager::removeEventListener` consistently on iOS as well as Android, so iOS hosts do not need custom Objective-C++ categories on `RCTSurfacePresenter` / `RCTScheduler` to observe `RawEvent`s.
- Preserve `UIManagerMountHook::shadowTreeDidMount(const RootShadowNode::Shared &, HighResTimeStamp)` in the `for frameworks` tier. Non-React hosts need exact mounted-revision notification to safely reclaim deleted node tags and event routes only after the retiring revision mounts on the UI thread, and to measure commit-to-mount latency.
- On `RawEvent`, expose the unprefixed native event name (for example `canonicalType` or moving the `"top"` prefix to React's own `EventListener`) so non-React listeners do not have to strip `"top"` and lowercase the next character.
- Align event priority categories between Android and iOS for `scrollEndDrag` (discrete) and `Image.load` (default/asynchronous completion rather than continuous).

### 6. Empty-surface ownership, reload rebinding, and clean stop

Add a symmetric surface entry point on `RCTHost` (iOS) and `ReactHost` (Android) for hosts that drive Fabric directly from JSI instead of `AppRegistry`:

- `startEmptySurface(surfaceId, initialSize)`: starts the surface with an empty Fabric revision (`revision 1`, no children) without calling `AppRegistry.runApplication`, and notifies the installed JSI host binding once the surface is ready to accept commit 1.
- Reload registration: surfaces created via `startEmptySurface` are tracked by `RCTHost` / `ReactHost` just like `AppRegistry` surfaces, so dev JS reloads notify the host to drop retired runtime state and automatically rebind the live native surface to the new `RCTSurfacePresenter` / `UIManager`.
- Async stop acknowledgement: `stop()` completes a callback/future once the retiring empty revision has mounted, active event/mount hooks are detached, and UI-thread callbacks are cancelled, without terminating the host process.

### Out of scope

- Exposing React, Fiber, hooks, `AppRegistry`, or React JS component wrappers (`View.js`, `TextInput.js`, `Pressable.js`).
- Binary ABI stability across React Native releases; RFC 1018's source-level `for frameworks` guarantee within a minor release is sufficient.
- Any change to existing React Native apps or third-party Fabric Native Components.

## Drawbacks

- Keeping a small subset of `react/renderer/dom` in the `for frameworks` tier slightly enlarges the tracked C++ snapshot compared to RFC 1018's current draft.
- Adding an opaque mode to `InstanceHandle` introduces a small tagged union or `std::variant` check on handle accessors.
- Fixing family-order comparison in `UIManager::cloneNode` adds an O(n) pointer-equality loop over direct children when a replacement child vector is supplied during structural commits.
- Maintaining symmetric `startEmptySurface` / reload hooks on both `RCTHost` and `ReactHost` adds a small platform lifecycle surface for React Native Core to keep working across iOS and Android refactors.

## Alternatives

**Keep relying on private `ReactCommon` headers and per-framework workarounds.**
This works today, as `@solidnative-dev/fabric-host` demonstrates, but RFC 1018's `PrivateGuard.h` would turn `dom::measure` into a build error under `RN_STRICT_API`. Every non-React host would also have to rediscover `InstanceHandle` teardown ordering, `getNewestCloneOfShadowNode` rebasing, Yoga sibling-reorder workarounds, `"top"` prefix stripping, and `RCTHost` reload rebinding.

**Wrap Fabric behind a brand-new `FabricHost` facade class in React Native Core.**
We considered proposing a standalone static wrapper class hiding `UIManager` and `ShadowTree` completely. That would duplicate existing `UIManager` signatures, create a second API to keep in sync with `ReactCommon`, and conflict with RFC 1018's approach of exposing existing targets through `for frameworks` guards and umbrella headers.

**Render alternative frameworks inside a hidden React Fiber tree.**
Running another reactive framework inside React adds two reconcilers, two ownership graphs, React runtime bundle weight, and double scheduling overhead, negating the reason to target Fabric directly.

## Adoption strategy

All proposed changes are additive and require no migration for existing React Native applications or libraries:

1. Coordinate with RFC 1018 during its grace period to classify the `dom::measure` header subset as `for frameworks` instead of `private`.
2. Land `InstanceHandle::createOpaque` and the `UIManager::cloneNode` sibling-family Yoga fix behind standard `ReactCommon` unit tests.
3. Land cross-platform `RawEvent` canonical naming, Android/iOS event priority alignment, and symmetric `UIManager::addEventListener` on iOS.
4. Add `startEmptySurface` and reload rebinding to `RCTHost` and `ReactHost`.

Existing custom hosts (including `@solidnative-dev/fabric-host`) can adopt each piece incrementally as it ships in a React Native minor release and delete their corresponding workaround code.

## How we teach this

This API is aimed at framework authors and brownfield/embedded host maintainers, not everyday React Native app developers. It should not alter the main React Native getting-started guides.

Documentation can live alongside RFC 1018's C++ stable API docs as a short architecture guide ("Driving Fabric from a custom framework") covering:

- which `for frameworks` headers to include under `RN_STRICT_API` + `RN_ALLOW_FRAMEWORKS`,
- how `InstanceHandle::createOpaque`, `UIManagerMountHook`, and `startEmptySurface` manage node and surface lifetimes, and
- a minimal ~100-line C++/JSI reference example (linking to `@solidnative-dev/fabric-host` as a complete cross-platform reference).

## Unresolved questions

- Should `dom::measure` stay in `react/renderer/dom` (reclassified to `for frameworks`) or move to a thin method on `UIManager` so `react/renderer/dom:dom` can stay entirely private?
- Should `RawEvent` keep `type` as `"top..."` and add a separate `canonicalType` field, or should `"top"` prefixing move out of `EventEmitter::dispatchEvent` into React's own `EventListener`?
- Should `UIManager::cloneNode` and `UIManager::dispatchCommand` rebase to `getNewestCloneOfShadowNode` automatically, or should rebasing remain explicit so callers can observe stale-node failures if they want?
- React Native's JS wrappers convert CSS colors to signed 32-bit integers on Android and unsigned 32-bit integers on iOS (plus exceptions like `underlineColorAndroid`). Should that wire encoding be documented as part of the `for frameworks` contract, or remain owned by each host?
