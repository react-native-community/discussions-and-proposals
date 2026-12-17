---
title: Platform-agnostic React Native core
author:
  - Peter Abbondanzo
  - Cedric van Putten
date: 2026-11-19
---

# RFC0000: Platform-agnostic React Native core

## Summary

React Native core should only contain shared C++ code. Today, iOS and Android are wired directly into it: their implementations live inside ReactCommon, they're picked by build logic that only knows about those two platforms, and shared code checks which of them it's being compiled for. Every other platform (macOS, Windows, Vega, HarmonyOS, tvOS) has to patch our files to plug in, then spend weeks re-merging those patches every release.

**We propose that core define one clear interface that every platform implements, iOS and Android included, and that platform code moves behind it one library at a time.** Core declares what a platform has to provide but implements none of it. Once that boundary holds, the code can sit in separate workspace packages (`react-native-core`, `react-native-ios`, and `react-native-android`) that the existing `react-native` package composes and re-exports, so it looks and behaves exactly the same to existing users. **We are _not_ proposing that we move iOS or Android out of the monorepo or change any public API (for now).**

This RFC also writes down how the work gets reviewed and who owns what: on GitHub, with pull requests routed to experts by the CODEOWNERS file we already have, core maintainers accountable for the shared contract and platform maintainers in control of their own implementations. See [Ownership and review](#ownership-and-review).

## Basic example

Here's one host point, platform colors, end to end. The graphics library declares what it needs from the host right next to the code that uses it:

```cpp
// react-native-core/ReactCommon/react/renderer/graphics/HostColor.h
#include <react/renderer/graphics/HostColorBindings.h> // provided by the platform

namespace facebook::react {
template <typename T>
concept HostColor = std::regular<T> && requires(const T& color, ColorComponents components) {
  { hostplatform::graphics::colorFromComponents(components) } -> std::same_as<T>;
  { hostplatform::graphics::colorComponentsFromColor(color) } -> std::same_as<ColorComponents>;
};

static_assert(HostColor<hostplatform::graphics::Color>,
    "graphics.HostColor: Color must convert to and from ColorComponents");
} // namespace facebook::react
```

Android and iOS bind exactly the code they use today, so nothing changes for them, or for the apps and libraries built on them, when the point lands:

```cpp
// react-native-android/hostplatform/react/renderer/graphics/HostColorBindings.h
#include <react/renderer/graphics/android/AndroidColor.h> // today's Android color code
namespace facebook::react::hostplatform::graphics {
using Color = android::Color;
using android::colorFromComponents;
using android::colorComponentsFromColor;
} // namespace facebook::react::hostplatform::graphics
```

An out-of-tree platform can implement the point on its own, or reuse another platform's implementation and only override what's different:

```cpp
// react-native-windows: an independent implementation
namespace facebook::react::hostplatform::graphics {
using Color = windows::Color;
using windows::colorFromComponents;
using windows::colorComponentsFromColor;
} // namespace facebook::react::hostplatform::graphics

// react-native-macos: derived from the Apple implementation
#include <react/renderer/graphics/apple/AppleColorBindings.h>
// Color and its conversions come from apple/. macOS only binds the point where
// it actually differs (resolving named system colors) in its own header.
```

Nothing in core changes to add either platform. If a binding is missing or doesn't satisfy the concept, the build fails with a message that names `graphics.HostColor`. There's no fallback: the headless host that Fantom runs on has its own binding for tests, but no production build ever picks it up. The point also gets one row in the contract index, so a new platform can find it without reading the graphics library. (Names here are illustrative.)

## Motivation

ReactCommon is supposed to be our shared, cross-platform C++, but in practice a lot of platform code lives there too. As of writing, ReactCommon has 82 files under `platform/ios/` folders, 49 under `platform/android/`, and 62 Objective-C++ files. That includes the entire Apple bridgeless host (`RCTHost`, `RCTInstance`) and the Objective-C TurboModule bridge. Outside of ReactCommon, `Libraries/` mixes our JS with 73 Objective-C files and 14 podspecs.

The way we pick a platform doesn't help. Core includes about 20 headers it doesn't own, like `HostPlatformViewProps.h`, and relies on whichever `platform/<os>/` folder comes first on the include path to provide them. That selection is written three separate times: CMake's `react_native_android_selector` (which is literally "Android, or else the fallback"), hardcoded `platform/ios` header search paths in the podspecs, and, at Meta, a BUCK `select()` with one arm per platform. Nothing lists these headers or checks that a platform provides them, so a platform that forgets one quietly gets the fallback. Shared code also checks the platform directly. 55 files gate behavior on `RN_SERIALIZABLE_STATE`, which only Android defines, and more than 30 others check `ANDROID`.

JS and codegen have the same problem. Out-of-tree platforms plug into Metro by redirecting every `react-native` import to their own package, which only works if that package carries a full copy of our JS. Shared JS has 267 `Platform.OS` checks against `'ios'` or `'android'` and 25 `.ios.js`/`.android.js` files, and codegen hardcodes `supportedPlatforms = ['android', 'ios']`.

Put all of this together and there's nowhere for an out-of-tree platform to put its code except inside our files. react-native-macos carries its macOS support as patches inside our `platform/ios/` files, and react-native-tvos maintains a full fork of the repo. These teams spend months on merge conflicts that a clear boundary would turn into compile errors.

## Detailed design

Each library in core declares the host points it needs next to the code that uses them, one index lists every point, and platforms implement them from their own packages. iOS and Android go through the exact same interface as any out-of-tree platform. If either of them needs something new from core, it goes into the interface and every platform gets it.

Two rules keep the boundary clean. First, core contains shared C++ and interfaces only: no Objective-C, Java, Kotlin, or JNI, and no default implementations of anything a platform provides. Portable implementations that several hosts want to reuse (most of today's `platform/cxx`) live in a separate target that a platform has to pick by name, so they stay reusable without turning back into a silent fallback. Second, core can branch on the OS or compiler for portability (`oscompat/`, the Windows export macros in `jsi.h`), but never on which React Native platform it's being built for.

`ReactCxxPlatform/` is the host we use for testing: it's what Fantom runs on, and CODEOWNERS routes it to the testing maintainers. It stays that way. Fantom is the controlled bench where core's contract tests run, but core doesn't depend on it, nothing else depends on it, and it's never a provider that a production build can fall back to. If a piece of it turns out to be portable code a real host needs (an HTTP client interface, say), that piece moves on its own, in its own reviewed change, once a production host actually needs it. Platform code that ended up in there moves to its platform, which is already happening for Android's resource loading in [react/react-native#60918](https://github.com/react/react-native/pull/60918).

### Package layout

All of these start as private workspace packages. They aren't published to npm: their contents ship bundled inside the `react-native` package, not as unpublished npm dependencies. Whether any of them is ever published on its own is a separate decision (see [Unresolved questions](#unresolved-questions)).

- `packages/`
  - `react-native/`
    - `index.js`, `index.js.flow`, `ReactNativeApi.d.ts` Public JS API + composition
    - `Libraries/`, `src/` Shared JS primitives (Phase 2 moves platform JS out)
    - `scripts/react_native_pods.rb` Shim to react-native-ios
    - `ReactCxxPlatform/` Test host for Fantom, stays where it is (see above)
    - `package.json` Bundles core/ios/android into the published package
  - `react-native-core/` Shared C++ interfaces
    - `ReactCommon/` Today's ReactCommon without the `platform/<os>/` dirs
      - `react/**/Host*.h` Each library's host points, next to the code that uses them
    - `portable/` Portable implementations a platform selects by name (today's `platform/cxx`)
    - `contract/` The index!
      - `CONTRACT.md` Human-readable list of every point, generated
      - `contract.json` Machine-readable version, generated from per-library records
    - `cmake/` `react-native-core-config.cmake`
    - `CMakeLists.txt` Canonical, platform-neutral build
    - `package.json`
  - `react-native-ios/` Apple platform
    - `hostplatform/` Bindings + iOS implementations of host points
    - `React/`, `ReactApple/` From react-native/ (+ Apple-only code from ReactCommon)
    - `Libraries/` Native iOS modules from `react-native/Libraries/*`
    - `js/` (Phase 2) iOS implementations of JS host points
    - `codegen/` (Phase 2) Objective-C++ generators
    - `*.podspec`, `Package.swift`, `third-party-podspecs/`, `scripts/`
    - `package.json` Platform manifest (`reactNative.platform`)
  - `react-native-android/` Android platform
    - `hostplatform/` Bindings + Android implementations of host points
    - `ReactAndroid/` As today: `src/main/java`, `src/main/jni`, `cmake-utils`
    - `js/` (Phase 2) Android implementations of JS host points
    - `codegen/` (Phase 2) Java/JNI generators
    - `build.gradle.kts`, `settings.gradle.kts`, `gradle/`
    - `package.json` Platform manifest (`reactNative.platform`)

An out-of-tree platform has the same shape as `react-native-ios` or `react-native-android`: a `hostplatform/` directory with its bindings and implementations, its own native code, optional `js/` and `codegen/` directories, and a manifest entry in `package.json`.

### What moves where

Shared headers keep their include paths, so `#include <react/renderer/...>` doesn't change anywhere. Only the package root moves.

| Today | Moves to |
| --- | --- |
| `ReactCommon/**` (shared C++) | `react-native-core/ReactCommon/**` |
| `ReactCommon/**/platform/cxx/**` | `react-native-core/portable/**` (selected by name, never a fallback) |
| `ReactCommon/**/platform/ios/**` | `react-native-ios/hostplatform/**` |
| `ReactCommon/**/platform/android/**` | `react-native-android/hostplatform/**` |
| `ReactCommon/react/runtime/platform/ios/**` (`RCTHost`, `RCTInstance`) | `react-native-ios/ReactApple/Runtime/**` |
| `ReactCommon/react/nativemodule/core/platform/ios/**` | `react-native-ios/ReactApple/NativeModule/**` |
| `ReactCommon/react/nativemodule/core/platform/android/**` | `react-native-android/ReactAndroid/src/main/jni/**` |
| `ReactCxxPlatform/` | Stays put as the test host |
| Android-only code in `ReactCxxPlatform/` (JNI helpers, resource loading) | `ReactAndroid/` (in progress in [#60918](https://github.com/react/react-native/pull/60918)) |
| `React/`, `ReactApple/`, native code in `Libraries/*/` | `react-native-ios/` |
| `ReactAndroid/`, Gradle files | `react-native-android/` |

### The host platform interface

Core reaches a platform in three ways.

**Types.** Some platform types sit on hot paths like props parsing and shadow nodes, so they need to stay compile-time. Instead of shadowing ~20 headers through include order, each library declares the types it needs in a small header next to the code that uses them, includes the platform's bindings for just those types, and checks them with C++20 concepts:

```cpp
// react-native-core/.../react/renderer/components/view/HostView.h
#include <react/renderer/components/view/HostViewBindings.h> // provided by the platform

static_assert(std::derived_from<hostplatform::view::ViewProps, BaseViewProps>,
    "view.ViewProps: must derive from BaseViewProps");

// react-native-android/hostplatform/react/renderer/components/view/HostViewBindings.h
namespace facebook::react::hostplatform::view {
using ViewProps = HostPlatformViewProps; // today's Android view props, unchanged
using ViewEventEmitter = HostPlatformViewEventEmitter;
} // namespace facebook::react::hostplatform::view
```

If a platform's `ViewProps` doesn't derive from `BaseViewProps`, or a binding is missing, it fails to compile with a message that names the point. A platform that's happy with core's base types just aliases them, which is effectively what iOS does for view props today. Because each library only includes the bindings it uses, text doesn't pull in image, and a platform that doesn't ship a library doesn't have to bind its points. We'd rather not have one big header that declares everything up front: every library would end up including every other library's points.

**Functions.** Small utilities like `parsePlatformColor`, `LowPriorityExecutor`, and `RuntimeExecutorSyncUIThreadUtils` are declared in the library that uses them and defined by the platform. A missing one is a link error.

**Services.** Bigger subsystems like `TextLayoutManager`, `ImageManager`, and networking become abstract interfaces that the platform registers at startup through `ContextContainer`. These calls already cost far more than a virtual dispatch, so there's no meaningful overhead.

Shared code that checks for Android today (`RN_SERIALIZABLE_STATE`, `ANDROID`) gets a typed point in the library that needs it instead of a global flag. State serialization, for example, becomes something the platform's state type implements and the consuming library checks, so a platform that doesn't serialize state just doesn't implement it. Android keeps defining `RN_SERIALIZABLE_STATE` for the libraries that read it today until the compatibility policy says otherwise. A lint keeps new platform checks out of core. TextInput also needs a shared base. iOS and Android currently define two unrelated components (`iostextinput` and `androidtextinput`), so core gains a `TextInputProps`/`TextInputState` pair that both extend.

Platforms can build on each other, but they have to say so, like react-native-macos does in the [basic example](#basic-example): it includes the Apple bindings, overrides the handful of points that differ, and registers the Apple services wherever they work as-is. A platform like Windows that doesn't build on anyone binds everything itself.

Every point has one entry in the index, `CONTRACT.md` and `contract.json`, generated from records that live with each library: its name, the owning library (and so its CODEOWNERS team), the interface version it was added in, units and threading, what happens when it's missing, and which tests cover it. The index is how a new platform finds everything it has to provide. It isn't a header anyone includes.

Core defines `RN_HOST_PLATFORM_INTERFACE_VERSION` and platforms declare which versions they support. Points are additive by default. Changing or removing one means shipping the new version next to the old one behind an adapter, for an overlap window agreed in review that's long enough for platforms that trail upstream by a few releases. A supported version range describes source compatibility; it doesn't promise that a binary built against one release loads with another. Contract tests run on Fantom as a controlled bench in core's CI, and any platform can run the same tests against its own host in its own CI.

One thing worth calling out: because types are compile-time, core is always built against a platform. There's no platform-independent core binary, but that's true today too.

### Build integration

Each build system gets one hook in core, and every platform uses it the same way. In CMake, a platform exports a `ReactNative::HostPlatform` target that provides its bindings headers and implementation library, and core is configured against it. That replaces `react_native_android_selector`. Gradle passes Android's target into the same CMake, so the published `react-android` artifact doesn't change. CocoaPods and SwiftPM get the bindings folder from react-native-ios instead of per-component `platform/ios` search paths, and at Meta, BUCK targets depend on one `hostplatform` alias instead of a `select()` per platform.

CocoaPods and SwiftPM have one wrinkle: sources have to live under the pod or package root, so the 52 podspecs that build core's C++ can't just move to react-native-ios. They stay with core's sources during the migration, pulling only the bindings folder from iOS, and leave core once iOS builds it through the prebuilt path.

### Platform manifest

Each platform declares itself in its `package.json`. The CLI already finds out-of-tree platforms through `npmPackageName`, so this extends that idea until the CLI, Metro, codegen, and native builds all read the same thing instead of hardcoding `['android', 'ios']`:

```json
{
  "name": "react-native-ios",
  "reactNative": {
    "platform": {
      "name": "ios",
      "extends": null,
      "variant": "mobile",
      "hostInterface": ">=1 <2",
      "hostPlatform": "./hostplatform",
      "cmake": "./cmake/ReactNativeIOS.cmake",
      "js": "./js",
      "codegen": "./codegen/index.js"
    }
  }
}
```

`name` is the platform's `Platform.OS` value and `variant` is its `Platform.Variant` (more on both in [JS and codegen](#js-and-codegen-phase-2) below). react-native-macos would set `"extends": "react-native-ios"` and `"variant": "desktop"`, which lets it inherit iOS's JS modules and codegen while implementing the `Desktop` APIs.

### Keeping `react-native` the same

`react-native` bundles core, iOS, and Android when it's published, so they always ship at its exact version and release in lockstep from the monorepo. JS imports don't change. `react_native_pods.rb` becomes a shim that forwards to react-native-ios, the Gradle plugin keeps `reactNativeDir` working, and pod names and Maven coordinates stay the same.

The hard part is libraries. Plenty of them hardcode `node_modules/react-native/ReactCommon` or `node_modules/react-native/ReactAndroid` in their podspecs and CMake files. For a few releases, the `react-native` tarball will include those folders at their old paths, generated at publish time, while `react-native doctor` and codegen warn about the old paths and we publish helpers that resolve the new ones.

### JS and codegen (Phase 2)

This comes after the native split and follows the same idea. Shared JS imports platform behavior only from `react-native/hostplatform/<Module>`, and the CLI's Metro config resolves that to the platform package's `js/` folder (or the platform it extends). If nothing provides the module, the build fails and names it. This is a generalization of the existing `reactNativePlatformResolver`, which today redirects _all_ of `react-native` to the platform package. Out-of-tree platforms can then stop shipping a copy of our JS, and react-native-windows would ship `js/Image.js` and `js/Platform.js` instead of a fork of `Libraries/`.

Doug Lowder's [React Native OOT platform API](https://github.com/react-native-community/discussions-and-proposals/discussions/1009) discussion (#1009) lays out the JS side of this really well, and we'd like this phase to adopt it. Each platform owns its `Platform.OS` value, declared as `name` in its manifest, and that one value feeds the runtime `Platform` module, its native APIs, the bundle URL it sends to Metro, and the build step that embeds its bundle. That means `Platform.OS` stops being a closed list in core. `native` can go away, since it's really just Metro's way of saying "not web", and values like `tvos`, `androidtv`, `vega`, and `visionos` come from the platforms that ship them.

The discussion also proposes `Platform.Variant` (`mobile`, `desktop`, `tv`, `headset`, `web`), which describes the form factor instead of the OS. It sits nicely next to `extends` in the manifest: `extends` says whose code you build on, and `variant` says which family of APIs you implement. APIs that only make sense for one family move into a namespace for that variant, like `TV.FocusGuideView` and `TV.EventHandler`, so react-native-tvos and Vega implement the same `TV` API and react-native-macos and react-native-windows implement the same `Desktop` API. Core JS declares those namespaces and each platform provides them as JS host points. The resolver checks the platform first, then the platforms it extends, then code shared by its variant, so `androidtv` resolves through `androidtv`, `android`, and then `tv`, the same order #1009 suggests for file extensions. Checks in shared JS that are really about form factor, like the 18 uses of `Platform.isTV` and `Platform.isVision`, become `Platform.Variant` checks. And since Metro only pulls in the active platform's `js/` folder, a TV bundle never picks up desktop code, which covers the bundle size concern raised in the discussion.

The 25 `.ios.js` and `.android.js` files become those modules and move into the iOS and Android packages. APIs like `ToastAndroid` and `ActionSheetIOS` stay exported from `react-native`, with a shared "unavailable" stub for platforms that don't provide them. `Platform.OS` checks in shared JS turn into capability checks or move behind a module, every `Platform.select` gets a `default`, and a lint rule blocks new platform checks.

Codegen splits by output language. The schema, parsers, and the C++ and JS generators stay in `react-native-codegen`, while the Objective-C++ generators move to react-native-ios and the Java/JNI generators move to react-native-android. Platforms register their generators through the manifest, codegen discovers platforms from installed manifests instead of `supportedPlatforms`, and macOS reuses iOS's generators through `extends`.

## Ownership and review

React Native is now part of the [React Foundation](https://react.foundation/), and [react/react-native](https://github.com/react/react-native) is its home. This RFC doesn't change governance. It writes down how this particular work gets reviewed and who owns which part, using the processes we already have.

### Review happens on GitHub

Design discussion happens here, and code changes are pull requests against react/react-native, reviewed with GitHub reviews as the [contributing guide](https://reactnative.dev/contributing/managing-pull-requests) describes. Being imported isn't a prerequisite for review: a change is reproduced, discussed, and approved in the open, and then lands through the repository's documented process. A contributor shouldn't need anything beyond public sources to propose, reproduce, or review a change to the boundary.

On pull requests, [CODEOWNERS](https://github.com/react/react-native/blob/main/.github/CODEOWNERS) requests review from the experts it already names. Issues aren't routed that way: they're triaged by hand as the [triage guide](https://reactnative.dev/contributing/triaging-github-issues) describes. For this work, the pull request reviewers are mostly:

| Area | Reviewed by |
| --- | --- |
| Shared C++ in `ReactCommon/` | `@react/native-runtime`, `@react/native-apple`, `@react/native-android` |
| Renderer and Yoga (`ReactCommon/react/renderer/`, `ReactCommon/yoga/`) | `@react/native-renderer` |
| Native modules and bridging | `@react/native-modules-codegen` |
| `ReactCxxPlatform/` and Fantom | `@react/native-testing` |
| `ReactAndroid/` | `@react/native-android` |
| `React/`, `ReactApple/` | `@react/native-apple` |
| Build and release scripts, `sdks/` | `@react/native-build-release` |
| Everything else, including the index | `@react/native-maintainers` |

A host point is reviewed by the owners of the library that declares it. CODEOWNERS widens who gets asked for an expert review; it doesn't change who can merge, and core maintainers stay in the loop on every change to the shared contract. When files move into new packages, CODEOWNERS moves with them so the same people keep reviewing the same code. We aren't proposing new teams or new merge rights.

### Who owns what

**Core maintainers are accountable for the shared contract, compatibility, and releases.** They decide what goes into a point, how long an overlap window lasts, and when a change ships.

**Platform maintainers control their implementations.** An out-of-tree platform's bindings, native code, and release schedule are its own: it doesn't need core's sign-off to change its implementation, and core doesn't wait on every platform for unrelated work. The iOS and Android implementations live in react/react-native, so changes to them keep going through the review above. A platform maintainer also doesn't have to port anything to iOS or Android to report a problem: a minimal public C++ contract test or a failing build is enough (a contract test on the proposed Fantom bench, once it exists), and the fix can come from them or from the library's owners.

### Where to file what

| What you found | Example | Where | Who reviews |
| --- | --- | --- | --- |
| A portability bug in shared code | Shared code assumes a color fits in an integer | An issue or PR on react/react-native, with a failing test | The library's CODEOWNERS |
| An extension request (a new point, or a change to one) | A platform needs to supply its own scroll defaults | A discussion here if it changes the shape of the contract, then a PR that adds the point and its index entry | The library's CODEOWNERS, plus core maintainers for the contract |
| A family implementation (code several platforms share) | Apple helpers used by both iOS and macOS | The repo that owns the family: react/react-native for iOS and Android code, otherwise the out-of-tree repo that hosts it | That family's maintainers |
| A leaf issue (one platform's implementation) | A text measurement bug on Windows | That platform's own repo, like react-native-windows or react-native-macos | That platform's maintainers |

This table says where to file; it isn't automatic routing. Issues still go through manual triage, and only pull requests get reviewers from CODEOWNERS. When it isn't clear which one it is, react/react-native with a reproduction is a fine place to start.

### What a contribution looks like

Say a react-native-windows maintainer finds that shared props parsing assumes a color fits in an integer:

1. They open an issue on react/react-native with a minimal public C++ contract test or a failing build that shows it. Once the Fantom bench this RFC proposes exists, that can be a contract test run with a test binding whose color isn't an integer; that bench and its alternate bindings aren't supported today. Nobody has to build iOS or Android locally.
2. They send a PR with the test and the fix under `ReactCommon/react/renderer/graphics/`. CODEOWNERS requests review from `@react/native-renderer`, core maintainers see it like any other core change, and CI covers iOS and Android.
3. If the fix needs a new or changed point, the same PR adds its index entry, and core maintainers review the contract change.
4. The Windows binding lands in react-native-windows, on Windows' schedule.

[react/react-native#60918](https://github.com/react/react-native/pull/60918) is a small, real example of the boundary at work, and it's still in review as of writing. Android's resource loader and JNI helpers lived in `ReactCxxPlatform/` next to the shared interface and the desktop implementation. The PR moves the Android pieces to `ReactAndroid/`, leaves the interface and desktop implementation where they are, and keeps the helper headers private so the public C++ API doesn't change. CODEOWNERS sends it to the testing and Android owners, and the review happens on the PR.

Every change toward the boundary should carry the same four things, owned by the upstream owners who review it rather than left to whichever platform hit the problem:

- **Reproduction:** a failing test or build anyone can run from public sources. For #60918, that's a test-host build that shouldn't need anything from Android.
- **Regression:** that test or build stays in CI, so the problem can't quietly come back.
- **Migration:** what downstream has to change, ideally nothing. Private headers like the ones in #60918 need no migration; anything public gets a forwarding path for the overlap window.
- **Rollback:** how to revert just this change. A pure move like #60918 reverts on its own without touching apps.

### What this doesn't change

No new merge rights, no review SLAs, and no requirement that any out-of-tree platform adopts the interface. Platforms opt in one point at a time, when it helps them.

## Plan of action

The work is split into three phases, each with its own owners. None of the steps break apps, and each one can ship on its own.

### Phase 1: Modularize core

- **Owner:** Cedric van Putten (Expo)
- **Co-owner:** Peter Abbondanzo (Meta)
- **Members:** Expo, Callstack, Platform Expertise working group
- **Size:** M (1–4 person-quarters)
- **Depends on:** Lean Core 2.0 (Stable API), the event loop work (Runtime)

Phase 1 is done when out-of-tree platforms can integrate through published platform extension APIs and a written integration contract, instead of patching core. We get there in small milestones, and none of them move a file until the build already knows how to find it in both places.

1. **Declare the interface in place, one point at a time.** A patch an out-of-tree platform carries today is a useful place to find a point, but never a prerequisite. Declare the point next to the library that uses it, add its index entry and a contract test on the Fantom bench, and have iOS and Android bind exactly the code they use today. Repeat point by point, replacing `RN_SERIALIZABLE_STATE` and the `ANDROID` behavior checks with typed points library by library. Add the lint and CI job that keep new platform checks out of core. No files move. Each point is done when its invariant is documented, an alternate binding runs the same consumer code, a control that breaks the invariant fails, and iOS and Android stay compatible; the step is done when platform headers are only included through checked seams.
2. **One platform selector.** Replace `react_native_android_selector`, the hardcoded podspec search paths, and the per-platform `select()` arms with a single registry outside ReactCommon that drives every build system. Convert one library at a time and check that each conversion leaves compile commands unchanged. This is done when adding a platform doesn't touch anything in ReactCommon.
3. **Placeholder packages and CI.** Add `react-native-core`, `react-native-ios`, and `react-native-android` as private, unpublished workspace packages, plus a CI job that builds core against the test host and runs the contract tests on Fantom. Teach build files to accept either the old or the new location for a file, and start tracking moves in `MOVED_PATHS.json`. We're deliberately not bridging old and new paths with symlinks: they aren't reliable on Windows checkouts or in published npm tarballs, and dual-location build files get us the same result.
4. **First move.** Move a single file, modal's `platform/cxx/ModalHostViewUtils.cpp`, into `react-native-core/portable/` as a pure rename, and confirm that `git log --follow` and blame follow it. This proves the history-preserving path before anything bigger moves.
5. **Move the rest, one folder at a time.** Each remaining `platform/<os>/` folder moves in its own pure-rename commit: cxx first, then iOS, then Android. After that come `React/`, `ReactApple/`, and the native code in `Libraries/`, then `ReactAndroid/`. Content changes never ride along with a rename, so git's rename detection keeps history intact for everyone rebasing on top. There's no single cutover date for forks: each move is announced ahead of time and listed in `MOVED_PATHS.json`. This is done when core has no Objective-C, Java, or Kotlin and its CI is green against the test host.
6. **Compose.** Switch `react-native` over to the workspace packages, keep shipping them inside the `react-native` package, and ship the compatibility folders. Before this lands, popular libraries that build against core (Expo and Reanimated both read `RN_SERIALIZABLE_STATE` today) have to build unchanged. Publishing any of the packages on its own is a separate decision, made only once something outside `react-native` needs to consume it.
7. **Document interface v1.** Once at least one independent platform and one derived platform build against the documented points, freeze `CONTRACT.md` and `contract.json` at v1 and publish the integration contract and participation rules for out-of-tree platforms.

### Phase 2: Reconcile cross-platform APIs

- **Owner:** Andrew Datsenko (Meta)
- **Co-owner:** Anisha (Amazon)
- **Members:** TBD
- **Size:** M (1–4 person-quarters)

Phase 2 is done when a reference out-of-tree platform passes public keyboard, focus, library, and integration tests against the shared contract.

1. **Pick the reference platform** and assign owners for keyboard and focus.
2. **Publish the test plans** for keyboard, focus, and libraries, and extend `conformance/` to cover JS.
3. **JS host points.** Add the `react-native/hostplatform/<Module>` resolver, move the 25 platform-suffixed files into the platform packages, and add `Platform.select` defaults and the lint, as described in [JS and codegen](#js-and-codegen-phase-2).
4. **`Platform.OS` and `Platform.Variant`.** Let platforms own their `Platform.OS` value, add `Platform.Variant`, and move form-factor APIs into variant namespaces, following #1009.
5. **Codegen.** Move the Objective-C++ and Java/JNI generators into their platform packages and switch codegen and Metro to manifest discovery.

This is done when `Libraries/` has no platform-suffixed files or platform checks, codegen has no hardcoded platform list, and the reference platform ships no copy of our JS.

### Phase 3: Platform implementations

- **Owner:** Cedric van Putten (Expo)
- **Co-owner:** Peter Abbondanzo (Meta)
- **Members:** All companies and working groups
- **Size:** L (more than 4 person-quarters)

Phase 3 is where platforms actually adopt the interface and we refine it based on what they hit.

1. **Platforms move onto the interface.** macOS on top of iOS, plus Windows, tvOS, visionOS, Vega, HarmonyOS, and others. Each one stops overriding files in core and stops shipping a copy of our JS.
2. **Share what can be shared.** Where platforms in the same variant can share code (a `TV` implementation for both tvOS and Vega, for example), it moves somewhere they can both depend on it.
3. **Stabilize the interface.** Refine the host points, hooks, props, and components based on adoption until they're well defined, then mark them stable.
4. **Close the compatibility window.** Remove the compatibility folders and core's podspecs.

This is done when out-of-tree platforms no longer override anything in core's tree and the platform APIs are stable.

### How we'll know it's working

We'd rather measure what it's like to maintain a platform than count adoption or pull requests. Those depend on each platform's own priorities, so we track them separately. The ones we care about:

- **Owner routing:** PRs on the boundary get the right CODEOWNERS reviewers, and issues reach the right owners at triage, without being bounced around.
- **Reproduction effort:** a boundary bug can be reproduced from public sources with a minimal C++ contract test or a failing build (on the Fantom bench, once it exists), without building iOS or Android.
- **Self-service integration:** a new platform can find every point it needs from the index, and the number of core files it has to patch to build trends to zero.
- **Upgrade cost:** for a platform that has adopted points, the time an upgrade takes and the number of local patches it carries, as reported by that platform's maintainers.

## Drawbacks

The biggest cost is moving files. Out-of-tree forks and open PRs that touch moved files will need to rebase across those moves. We can soften that by moving one library at a time with announcements ahead of each move, keeping shared include paths the same, publishing a `MOVED_PATHS.json`, keeping the old paths working through the compatibility folders, and using `git mv` so history follows the files. There's no single date when every fork has to switch.

Dropping defaults means every platform, iOS and Android included, has to spell out every type in its bindings for the libraries it ships, even when it just aliases the base type. That's more boilerplate, but it's kind of the point: forgetting something should be an error. The interface also becomes API, so changing a type means a version bump and a deprecation window, which will slow down some internal refactors.

## Alternatives

The closest alternative is keeping defaults in core and letting platforms override them, which is basically today's model written down. It's less work, but platform code stays in core and a missed override silently falls back instead of failing. Templating core on a platform traits type would give us an even stronger boundary, but it's very invasive and would slow compile times considerably. Making everything a runtime interface is cleaner on paper but adds virtual calls and allocations on the props and shadow node hot paths. Moving iOS and Android into their own repos loses atomic cross-platform changes without making the layout any better than separate packages in one repo. One header that declares every point, or a set of global capability flags, would be quicker to write down, but every library would include every other library's points, and the flags would slowly turn back into a list of platform names. Library-local points keep each check next to the code that needs it.

We could also rename `ReactCommon/` while we're at it. We'd rather not combine a move and a rename since it makes rebasing harder for everyone, and renaming inside core later is cheap.

### Prior art

react-native-windows already keeps its Fabric platform files outside core under `Fabric/platform/react/renderer/...`, and this gives that pattern a real interface instead of a shadowed include path. `ReactCxxPlatform/` already separates interfaces (`IHttpClient`, `IImageLoader`) from implementations and powers Fantom. Extracting iOS and Android into their own packages was proposed back in 2019 (#496), and the out-of-tree platforms session at the 2024 Core Contributor Summit landed on reducing core's surface area. More recently, the [React Native OOT platform API](https://github.com/react-native-community/discussions-and-proposals/discussions/1009) discussion started working through `Platform.OS` values, a `Platform.Variant` API, and Metro resolution for out-of-tree platforms, and Phase 2 here builds directly on it.

## Adoption strategy

For app developers, nothing changes. `react-native` keeps its name, its JS API, its pod names, and its Maven coordinates, and it ships the new packages bundled inside it.

Library authors who reference `node_modules/react-native/ReactCommon` or `node_modules/react-native/ReactAndroid` keep working through the compatibility folders for a few releases. `react-native doctor` and codegen warn about the old paths, and we publish Ruby, Gradle, and CMake helpers that resolve the new ones.

Out-of-tree platforms migrate one host point at a time, if and when they want to. Each point is versioned in `contract.json`, and a point only changes or goes away after an overlap window where both versions are available.

## How we teach this

`CONTRACT.md` doubles as the porting guide, with the test host's bindings as a complete worked example, and macOS on the Apple implementation and Windows as examples of derived and independent bindings. On top of that, we'd add a "Build a platform" page on reactnative.dev, a short section in the contributing docs on where to file portability bugs, extension requests, family implementations, and leaf issues, a migration note for library authors on the new path helpers, and release notes for each move that link to `MOVED_PATHS.json`.

## Unresolved questions

1. Does any of these packages need to be published on its own, and if so, should it be unscoped (`react-native-ios`, a peer of `react-native-windows`) or scoped (`@react-native/ios`, like the rest of the monorepo)? Unscoped names also need an npm availability check.
2. Should shared JS stay in `react-native`, or move into core (or its own package) so `react-native` only composes the others?
3. How long do we keep the compatibility folders around: two releases, or until the next major?
4. How long should the overlap window for a changed point be, given that some out-of-tree platforms trail upstream by several releases?
5. Where do Hermes's Apple and Android build pieces in `sdks/` end up?
6. Should tvOS and visionOS build on react-native-ios the same way macOS does, so react-native-tvos no longer needs a full fork?
7. Where does JS shared by a whole variant live, for example a `TV` implementation that works for both tvOS and Vega: in `react-native`, or in a variant package like `react-native-tv`?
8. When a portable implementation in `react-native-core/portable/` picks up more than one production user, does it stay there or move somewhere with its own owners?

_File counts are approximate and were taken from `packages/react-native` in November 2026._
