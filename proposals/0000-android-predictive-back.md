---
title: Predictive back gesture support on Android
author:
- Grzegorz Kruk
- Kacper Kafara
- Martin Glova
date: 2026-11-17
---

# RFC0000: Predictive back gesture support on Android

## Summary

Let Android show its predictive back animation on React Native screens by default.

On Android 16+, for apps that target SDK 36, `ReactActivity` registers a back callback that is always enabled. An enabled callback tells Android "this app handles back itself", so Android never plays its predictive back animation on a React Native screen, and a callback added before it, such as the activity's `FragmentManager`, never receives back. This affects every app that targets SDK 36, including apps that never use `BackHandler`.

This RFC proposes that `ReactActivity` registers this callback **disabled**, and that JavaScript asks for back only when it has something to go back to. Each `BackHandler` listener can say whether it needs back with a new `intercept` option. React Native intercepts back while at least one listener asks for it. Native libraries get access to the callback through a new `ReactActivity.getBackPressedCallback()` method. `BackHandler` keeps its API, but on Android 16+ its guarantees are smaller: it receives back events only while interception is on, and native code can still take back from it. The behavior is behind the `enablePredictiveBackAndroid` feature flag, off by default; turning it on is a breaking change for apps that block back with `BackHandler` without passing `intercept: true`. Below Android 16 nothing changes.

Even while interception is on, a listener is not guaranteed to run. A native callback can take back first, and React Native never learns that back happened. Code that blocks back, such as an unsaved-changes dialog, has to keep working when back is handled somewhere else.

Gesture progress and predictive back animations stay out of React Native core. They belong in community libraries such as `react-native-screens`.

## Basic example

A screen with its own JavaScript back stack asks for back only while it can go back:

```tsx
import {useEffect} from 'react';
import {BackHandler} from 'react-native';

function useAndroidBack(canGoBack: boolean, goBack: () => void) {
  useEffect(() => {
    const subscription = BackHandler.addEventListener(
      'hardwareBackPress',
      () => {
        goBack();
        return true;
      },
      {intercept: canGoBack},
    );
    return () => subscription.remove();
  }, [canGoBack, goBack]);
}
```

While `canGoBack` is `true`, back goes to JavaScript and the listener pops the JavaScript stack, as it does today. When `canGoBack` is `false`, and no other listener asks for back, Android handles back and plays its animation, for example back to the home screen. Removing the listener removes only its own request, so one part of the app can't turn interception off for another.

A native navigation library, or a brownfield host app, that needs to own back:

```kotlin
reactActivity.backPressedCallback.isEnabled = false
```

## Motivation

### What predictive back is

On Android, users go back by swiping from the left or right edge of the screen, or by pressing the back button. With predictive back, Android shows a preview of where back leads _while the finger is still on the screen_. The current screen shrinks and slides away, and the previous screen, or the home screen, appears behind it. If the user lifts the finger, back happens. If the user moves the finger back to the edge, back is cancelled.

Android can only show this preview if it knows ahead of time what back will do. So apps no longer decide _after_ the back press. They declare _before_ the gesture whether they want to handle back.

Apps declare this with back callbacks (`OnBackPressedCallback` in AndroidX). Each activity has a list of callbacks, and each callback is enabled or disabled:

- If any callback is enabled, Android gives back to the app and plays no system animation.
- If all callbacks are disabled, Android handles back itself and plays its animation.
- If several callbacks are enabled, the one added last wins.

`OnBackPressedDispatcher` keeps its callbacks in the order they were added and gives back to the last enabled one (in 1.10.1, `inProgressCallback ?: onBackPressedCallbacks.lastOrNull { it.isEnabled }` in `onBackPressed()`, [line 257](https://android.googlesource.com/platform/frameworks/support/+/261165aaaecdddde7e136be4f706bb9f5e1b8b34/activity/activity/src/main/java/androidx/activity/OnBackPressedDispatcher.kt#257)). Enabling a callback does not move it: with `a`, `b`, `c` added in that order, enabling `c` and then `b` still gives back to `c`. During a predictive gesture, the callback picked when the gesture started also gets the commit, even if it was disabled since (`inProgressCallback`, set at [line 225](https://android.googlesource.com/platform/frameworks/support/+/261165aaaecdddde7e136be4f706bb9f5e1b8b34/activity/activity/src/main/java/androidx/activity/OnBackPressedDispatcher.kt#225)).

The order can still change. Up to androidx.activity 1.11, a callback added with a lifecycle owner is removed on `ON_STOP` and added again on `ON_START`, which moves it to the end (1.10.1, lines [309](https://android.googlesource.com/platform/frameworks/support/+/261165aaaecdddde7e136be4f706bb9f5e1b8b34/activity/activity/src/main/java/androidx/activity/OnBackPressedDispatcher.kt#309) and [312](https://android.googlesource.com/platform/frameworks/support/+/261165aaaecdddde7e136be4f706bb9f5e1b8b34/activity/activity/src/main/java/androidx/activity/OnBackPressedDispatcher.kt#312)). From 1.12.0 it keeps its place, behind `ActivityFlags.isOnBackPressedLifecycleOrderMaintained`, which is on by default ([`ActivityFlags.kt` line 67](https://android.googlesource.com/platform/frameworks/support/+/693a1dc9ba291b1c951cb7f2930fe3009e85e49e/activity/activity/src/main/java/androidx/activity/ActivityFlags.kt#67)). React Native pins 1.10.1.

### How Android rolled it out

| Android version     | Change                                                                                                                                                                                                                                                                                                                                                         |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Android 13 (API 33) | Predictive back added as an opt-in (`android:enableOnBackInvokedCallback="true"`). The back-to-home animation is behind a developer option.                                                                                                                                                                                                                    |
| Android 14 (API 34) | Apps can animate their own screens during the gesture (`OnBackAnimationCallback`). System animations are still behind the developer option.                                                                                                                                                                                                                    |
| Android 15 (API 35) | System animations (back to home, cross-activity, cross-task) are shown to opted-in apps without the developer option.                                                                                                                                                                                                                                          |
| Android 16 (API 36) | On by default for apps that target SDK 36. `Activity.onBackPressed()` is no longer called and `KEYCODE_BACK` is no longer dispatched. Apps can still opt out with `android:enableOnBackInvokedCallback="false"`, which [Android calls temporary](https://developer.android.com/about/versions/16/behavior-changes-16#predictive-back). Adds `PRIORITY_SYSTEM_NAVIGATION_OBSERVER`. |
| Android 17 (API 37) | No change to predictive back. No date has been announced for removing the opt-out.                                                                                                                                                                                                                                                                             |

Google Play raises the minimum target SDK every year, so every React Native app will target SDK 36 and later.

References: [Add support for the predictive back gesture](https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture), [`OnBackInvokedDispatcher`](https://developer.android.com/reference/android/window/OnBackInvokedDispatcher).

### Current state in React Native

React Native's back API is `BackHandler`. Each listener gets the back event and returns `true` to say "I handled it" or `false` to let the default happen ([`BackHandler.android.js`](https://github.com/react/react-native/blob/61448351cc2d31d444354e46ef2fb338981aa109/packages/react-native/Libraries/Utilities/BackHandler.android.js#L23-L37)). This model needs React Native to receive _every_ back event first and decide afterwards.

On Android 16 with target SDK 36, `onBackPressed()` is no longer called, so React Native would stop receiving back. To keep `BackHandler` working, [react-native#51096](https://github.com/react/react-native/pull/51096) added an `OnBackPressedCallback` to `ReactActivity` that is [always enabled](https://github.com/react/react-native/blob/61448351cc2d31d444354e46ef2fb338981aa109/packages/react-native/ReactAndroid/src/main/java/com/facebook/react/ReactActivity.java#L29-L39) and [registered in `onCreate`](https://github.com/react/react-native/blob/61448351cc2d31d444354e46ef2fb338981aa109/packages/react-native/ReactAndroid/src/main/java/com/facebook/react/ReactActivity.java#L63-L65). [react-native#54958](https://github.com/react/react-native/pull/54958) made [`invokeDefaultOnBackPressed`](https://github.com/react/react-native/blob/61448351cc2d31d444354e46ef2fb338981aa109/packages/react-native/ReactAndroid/src/main/java/com/facebook/react/ReactActivity.java#L122-L131) enable it again after each default back action.

This keeps `BackHandler` working, but it has a cost: Android never shows the predictive back animation on a React Native screen. React Native apps are quietly opted out of predictive back, while native apps get it. This affects apps that never use `BackHandler` too.

### Native navigation libraries

`react-native-screens` uses Android fragments for native stacks. Android can animate a fragment pop during the gesture only when the fragment system receives the gesture. The always-enabled `ReactActivity` callback takes the gesture first. `ReactActivity` gives no access to the callback, so the screens example app disables it with reflection ([react-native-screens#3630](https://github.com/software-mansion/react-native-screens/pull/3630)). [react-native#55211](https://github.com/react/react-native/pull/55211) proposes a getter, and has had no review since January 2026.

### Brownfield apps

In a brownfield app, React Native is one part of a larger native app. Native screens and libraries register their own callbacks on the same activity, and the enabled callback added last wins. React Native cannot know when another callback takes back from it. Also, all React Native surfaces on one JavaScript runtime share the same `BackHandler` listeners, so a back event meant for one surface reaches the others.

[`ReactFragment`](https://github.com/react/react-native/blob/61448351cc2d31d444354e46ef2fb338981aa109/packages/react-native/ReactAndroid/src/main/java/com/facebook/react/ReactFragment.kt#L115) registers no callback. The host activity must call `ReactFragment.onBackPressed()` itself. Libraries that host React Native in a fragment may register their own always-enabled callback, which blocks the system animation on that screen too.

### Demo apps

Two demo apps show this behavior on an Android 17 emulator, with target SDK 36 and gesture navigation:

- [**rn-predictive-back**](https://github.com/grzegorzkruk/rn-predictive-back): a React Native app with react-navigation, react-native-screens and Reanimated.
- [**rn-predictive-back-brownfield**](https://github.com/grzegorzkruk/rn-predictive-back-brownfield): a native Android app that embeds React Native with react-native-brownfield. The path is native screen → React Native screen (`ReactActivity`) → native screen with an embedded React Native fragment. The [research reports](https://github.com/grzegorzkruk/rn-predictive-back-brownfield/tree/main/research) contain the full results.

In both apps, Android shows the predictive back animation only while the React Native callback is disabled.

### Expected outcome

- Every React Native app gets the system predictive back animation by default.
- Native navigation libraries and brownfield hosts can own back without reflection.
- React Native's back handling follows Android's model, so Android documentation and patterns apply to React Native apps.

## Detailed design

A draft implementation is in [react-native#59292](https://github.com/react/react-native/pull/59292).

### Feature flag

The new behavior is behind a new feature flag, `enablePredictiveBackAndroid`, off by default:

- Flag off: `ReactActivity` behaves as today. Its callback is always on, every `hardwareBackPress` listener receives back, and the `intercept` option has no effect.
- Flag on: the callback is off by default, and back reaches JavaScript only while a listener asks for it.

Libraries and apps can add `intercept` before the flag is turned on, because it is ignored while the flag is off.

### `ReactActivity`

On Android 16+ with target SDK 36+ ([`AndroidVersion.isAtLeastTargetSdk36`](https://github.com/react/react-native/blob/61448351cc2d31d444354e46ef2fb338981aa109/packages/react-native/ReactAndroid/src/main/java/com/facebook/react/util/AndroidVersion.kt#L58-L60) checks both), `ReactActivity` keeps registering `mBackPressedCallback` on the activity's `OnBackPressedDispatcher`. With the flag on, the callback is off by default, so Android handles back and plays its animation until JavaScript or native code turns it on:

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
  super.onCreate(savedInstanceState);
  mDelegate.onCreate(savedInstanceState);
  if (AndroidVersion.isAtLeastTargetSdk36(this)) {
    if (ReactNativeFeatureFlags.enablePredictiveBackAndroid()) {
      mBackPressedCallback.setEnabled(false);
    }
    getOnBackPressedDispatcher().addCallback(this, mBackPressedCallback);
  }
}
```

When the callback is on and back happens, the existing path runs: `ReactActivityDelegate.onBackPressed()` emits `hardwareBackPress` to JavaScript. If no listener returns `true`, JavaScript calls `invokeDefaultOnBackPressed()`.

With the feature flag on, `invokeDefaultOnBackPressed()` changes in two ways. It does nothing if the activity is already finishing, so the activity isn't closed twice. And it restores the callback's previous state instead of always turning it on:

```java
@Override
public void invokeDefaultOnBackPressed() {
  boolean predictiveBack = ReactNativeFeatureFlags.enablePredictiveBackAndroid();
  if (predictiveBack && isFinishing()) {
    return;
  }
  boolean enabled = mBackPressedCallback.isEnabled();
  mBackPressedCallback.setEnabled(false);
  super.onBackPressed();
  mBackPressedCallback.setEnabled(!predictiveBack || enabled);
}
```

Without the restore, `BackHandler.exitApp()` would turn interception on, and would turn on again a callback that a navigation library turned off.

Two new public methods:

```java
/** The callback React Native registers on Android 16+ (target SDK 36+).
 *  Starts disabled while the feature flag is on. */
public OnBackPressedCallback getBackPressedCallback();

/** Called from JavaScript whenever its listeners change, true while any asks for back.
 *  Has no effect while the feature flag is off. */
public void setInterceptEnabled(boolean enabled);
```

On Android below 16, or with a target SDK below 36, the callback is never registered. `Activity.onBackPressed()` is called as before, and `BackHandler` works exactly as today. Calling `setInterceptEnabled` or changing the callback there has no effect.

### JavaScript API

```ts
type BackHandlerOptions = {
  // Ask Android to send back to JavaScript while this listener exists. Default: false.
  intercept?: boolean;
};

type BackHandlerSubscription = {
  remove(): void;
  // Change the request without removing the listener, for example when canGoBack changes.
  setInterceptEnabled(enabled: boolean): void;
};

type BackHandler = {
  exitApp(): void;
  addEventListener(
    eventName: 'hardwareBackPress',
    handler: (event: HardwareBackPressEvent) => boolean | null | undefined,
    options?: BackHandlerOptions,
  ): BackHandlerSubscription;
};
```

- `BackHandler` counts the listeners whose `intercept` is `true`. Interception is on while the count is above zero. A listener stops counting when it is removed or calls `setInterceptEnabled(false)`.
- On every listener change, `BackHandler` calls a new `setInterceptEnabled(enabled: boolean)` method on the existing `NativeDeviceEventManager` TurboModule spec. `DeviceEventManagerModule` then calls `ReactActivity.setInterceptEnabled(enabled)` on the UI thread.
- When back reaches JavaScript, every listener runs as today, last added first, until one returns `true`. Listeners without `intercept` still run, so they keep seeing back events while another listener intercepts.
- On iOS, the option and `setInterceptEnabled` do nothing.
- On Android 16+ with target SDK 36+ and the feature flag on, listeners run only while interception is on.

The decision has to be made ahead of time. Android reads the callback's enabled state when the finger touches the edge, before any JavaScript runs, so a listener's return value can't decide whether React Native takes the gesture. It only decides what happens after React Native has it.

Interception is a **preference, not a guarantee**. Android gives back to the enabled callback added last, so a native callback added after React Native's still receives back first. JavaScript cannot ask Android whether it still owns back.

### Nested native stacks

React Native adds its callback in `ReactActivity.onCreate()`, so a nested native stack, which always mounts after the activity has started, registers its own `FragmentManager`'s callback above React Native's. Whether that callback takes back depends on whether it is enabled: `FragmentManager` enables it when it has a back stack and every parent fragment up to the activity is the primary navigation fragment (fragment 1.8.9, `FragmentManager` lines [801](https://android.googlesource.com/platform/frameworks/support/+/f39ca3510efb2347ebfef231e25a3e804922450d/fragment/fragment/src/main/java/androidx/fragment/app/FragmentManager.java#801) and [817](https://android.googlesource.com/platform/frameworks/support/+/f39ca3510efb2347ebfef231e25a3e804922450d/fragment/fragment/src/main/java/androidx/fragment/app/FragmentManager.java#817)), and briefly while a transaction is pending (lines [788 to 796](https://android.googlesource.com/platform/frameworks/support/+/f39ca3510efb2347ebfef231e25a3e804922450d/fragment/fragment/src/main/java/androidx/fragment/app/FragmentManager.java#788)).

- react-native-screens v4, which react-navigation's native stack uses today, never calls `addToBackStack` or `setPrimaryNavigationFragment`, so its managers stay disabled and `intercept` works, nested or not.
- react-native-screens v5 calls both, so a nested v5 stack's manager is enabled and takes back from `intercept`. On androidx.activity 1.10.1 a background cycle moves React Native's callback in front again: the stack's callback is added back during `FragmentActivity.onStart()`, React Native's after it, at the activity's `ON_START`. From 1.12.0 nothing moves, and the stack keeps taking back.

### Plan for the cases where a native callback wins

`intercept` is one boolean for React Native's own callback, so it cannot reach a callback a library registered. This RFC does not solve that in core; the cases split by what each side needs:

| Case | Who gets back | What it needs |
| --- | --- | --- |
| Library wants Android's animation (fragment pop, activity transition) | library | Nothing: React Native's callback stays disabled, or the library disables it. |
| Library drives its own gesture (screens v5 seekable pop) | library | `getBackPressedCallback()`, so it stops reflecting on a private field. In this RFC. |
| Library has the gesture and JavaScript has something to go back to (a nested v5 stack, a search bar, a JS modal over a native screen) | library | A way for the library to hand one back press to `BackHandler`. A separate proposal. |
| Native stack whose callback stays disabled (screens v4) | JavaScript | Nothing: `intercept` works. |

For the third row, the library would ask whether JavaScript wants back and, if so, hand the press to `BackHandler` instead of running its own action. A prototype does this by calling `handleOnBackPressed()` on `getBackPressedCallback()` when that callback is enabled ([`PredictiveBackProgress.passOn`](https://github.com/martinglova/rn-predictive-back-progress/blob/4d1d8cce60f78def12257ff4dac7185b59db8e01/android/src/main/java/io/github/martinglova/predictivebackprogress/PredictiveBackProgress.kt#L205-L217)).

react-native-screens v5 already has the blocking half of this on Android. A screen with `preventNativeDismiss` adds its own callback to the activity's dispatcher when its fragment is created ([`StackScreenFragment`](https://github.com/software-mansion/react-native-screens/blob/56c3832181df3d5209ddcc2223ba0bc0e515a0ca/android/src/main/java/com/swmansion/rnscreens/core/containers/stack/screen/StackScreenFragment.kt#L48-L51), [lines 154 to 160](https://github.com/software-mansion/react-native-screens/blob/56c3832181df3d5209ddcc2223ba0bc0e515a0ca/android/src/main/java/com/swmansion/rnscreens/core/containers/stack/screen/StackScreenFragment.kt#L154-L160)), after the stack's `FragmentManager` added its own, so it runs first and tells JavaScript with `onNativeDismissPrevented` ([`PreventNativeDismissCallback`](https://github.com/software-mansion/react-native-screens/blob/56c3832181df3d5209ddcc2223ba0bc0e515a0ca/android/src/main/java/com/swmansion/rnscreens/core/containers/stack/screen/PreventNativeDismissCallback.kt#L33-L36)). The hand-off would change what that callback does: ask whether JavaScript wants back and forward the press, instead of only blocking it. It is added without a lifecycle owner, so on androidx.activity 1.10.1 a background cycle moves the `FragmentManager`'s callback above it again, the same reordering as for React Native's callback. In v4, `preventNativeDismiss` does nothing on Android ([`ScreenViewManager`](https://github.com/software-mansion/react-native-screens/blob/56c3832181df3d5209ddcc2223ba0bc0e515a0ca/android/src/main/java/com/swmansion/rnscreens/legacy/ScreenViewManager.kt#L296-L299)).

A library that forwards a press without checking `isEnabled` first, and a gesture that started before React Native's callback was disabled, both run `handleOnBackPressed()` while the callback is disabled. With the feature flag on, it therefore restores the previous enabled state instead of ending with `setEnabled(true)`, which would hand the next back to React Native; `handleOnBackPressedOnDisabledCallbackLeavesItDisabled` and `handleOnBackPressedReachedByAStartedGestureLeavesItDisabled` in `ReactActivityTest` cover it.

### Which activity receives the call

In the draft implementation, `DeviceEventManagerModule` calls `setInterceptEnabled` on `currentActivity`, if it is a `ReactActivity`. This works in apps with one `ReactActivity`. In brownfield apps, the activity in front is often a native activity. Then the call is dropped, and the `ReactActivity` behind it keeps its previous state. In the brownfield demo, a React Native screen kept blocking the system animation after JavaScript had turned interception off.

Possible solutions:

1. Store the requested value per React Native surface or per `ReactHost`, and apply it when a `ReactActivity` resumes.
2. Pass the root tag of the calling surface, so native code can find the correct activity.
3. Keep `currentActivity`, and document that the call targets the React Native activity in front and must be repeated when a screen gets focus.

The first two are preferred. The third is the minimum for a first version.

### Fragments and brownfield apps

React Native core keeps no callback in `ReactFragment`. The host app owns back. It decides when to take the gesture and forwards the final back press to the fragment with `ReactFragment.onBackPressed()`.

Libraries that host React Native in a fragment, such as react-native-brownfield, need to expose or disable their own callback. That is a change in those libraries, not in core.

### Out of scope: gesture progress and animations

Gesture progress (0 to 1), components that animate with the finger, and in-app predictive back animations stay out of core. A prototype added a `PredictiveBackAnimatedView` component and native progress listener APIs to `ReactActivity`. It worked in a plain `ReactActivity`, but:

- it did not work inside a `ReactFragment`, because the host is not a `ReactActivity`;
- it used its own "far enough to go back" rule, which can differ from Android's;
- it added a large public API.

`react-native-screens` gets progress from the fragment system. Other libraries can register their own `OnBackPressedCallback` and use the AndroidX `handleOnBackStarted`, `handleOnBackProgressed` and `handleOnBackCancelled` methods.

## Drawbacks

- **Breaking change once the feature flag is on** (Android 16+, target SDK 36+). Code that blocks back with `BackHandler` stops receiving back until its listener passes `intercept: true`. Examples: JavaScript-only navigators, modals drawn in JavaScript, forms with unsaved changes, "press back twice to exit". React Native's `Modal` is not affected: it is a separate window with its own back callback.
- **Navigation libraries must update.** React Navigation's JavaScript stack, modals and drawers need to pass `intercept: canGoBack` (or the drawer's open state). Until they do, back in those apps closes the activity instead of going back inside JavaScript.
- **No ownership guarantee.** A native callback added later wins. JavaScript cannot find out that it lost back, so a screen may believe it blocks back when it does not. And while a listener asks for back, any listener change turns React Native's callback on again, even after a native library turned it off.
- **Different behavior across Android versions.** Below Android 16, `BackHandler` receives every back event without opting in. Developers who test only on older devices may miss the opt-in.
- **More API surface.** One `addEventListener` option, one subscription method, one native module method and two public `ReactActivity` methods.

## Alternatives

### Keep the always-enabled callback

`BackHandler` keeps working without changes, but React Native apps never get the system animation, and native navigation libraries keep using reflection. When Google removes the manifest opt-out, React Native will still block the animation.

### Observer only, never block

React Native would never enable a callback. It would only register a `PRIORITY_SYSTEM_NAVIGATION_OBSERVER` and report back events to JavaScript.

- JavaScript loses the ability to prevent the default action, which is the main use of `BackHandler` today.
- The observer runs after Android has acted, often after the activity is closing.
- It works only on Android 16+, allows one observer per window on Android 16, and gets no gesture progress.

It cannot replace `BackHandler`. Apps that need to block back must still declare it ahead of time.

### An observe-only "back happened" event

Android 16 adds [`PRIORITY_SYSTEM_NAVIGATION_OBSERVER`](https://developer.android.com/reference/android/window/OnBackInvokedDispatcher#PRIORITY_SYSTEM_NAVIGATION_OBSERVER). React Native could register one observer next to the blocking callback and emit a new JavaScript event, for example `backCommitted`, for logging or cleanup.

An observer is called only when no other callback took back, which means Android is leaving the activity or going to the home screen. React Native already reports this with host pause and resume events (`onHostPause`, `onHostResume`, `onHostDestroy`, and `AppState` in JavaScript). Apps and libraries that only need to know that the user left can use those.

The event would also have to be separate from `hardwareBackPress`, because Android has already acted when it runs. And Android 16 allows only one observer per window, so a React Native observer would stop the host app from registering its own.

### A single global switch: `BackHandler.setInterceptEnabled(enabled)`

An earlier draft added one global switch. Any code could turn interception off, including a cleanup function that runs while another part of the app still needs back. Then back would go to Android instead, without the other part knowing. Counting requests per listener avoids this: removing a listener removes only its own request. One case remains: `BackHandler` treats the same handler function registered twice as one listener, so both registrations share one request. Code that needs back should register a function of its own, as React Navigation does.

### Enable the callback automatically while `hardwareBackPress` listeners exist

Listeners can't decide this when back happens. Android needs the answer before the gesture starts, so a listener's return value comes too late. Counting every listener as a request doesn't work either: React Navigation always registers a listener and drives navigation through it (it calls `goBack()` when it can), and other libraries register listeners only to observe back. Back would stay blocked in almost every app, the same as today. This RFC keeps the idea but makes it opt-in: only listeners with `intercept: true` count.

### Recommend the manifest opt-out

Android calls the opt-out temporary, and it disables all predictive back animations.

### Full predictive back support in core

A prototype added gesture progress events, `PredictiveBackAnimatedView` and an in-app back animation to core. See "Out of scope" above for why it is better placed in community libraries.

### Always win the gesture

React Native could try to always take back first, for example with `PRIORITY_OVERLAY` or a proxy callback. This works against Android's model, breaks native navigation libraries and brownfield hosts, and was rejected.

### Prior art

- **Android:** `OnBackPressedCallback.isEnabled` means "I will handle back" and is set ahead of time. The `intercept` option maps directly to it.
- **Jetpack Compose:** `BackHandler(enabled = ...)` is the same switch, set per handler like the `intercept` option.
- **Flutter:** for Android predictive back, Flutter deprecated `WillPopScope`, which decided after the back press, in favor of `PopScope(canPop: ...)`, which declares ahead of time. Flutter keeps "who handles back" and "who receives progress" as separate mechanisms, and with nested navigators they can pick different owners ([flutter#152578](https://github.com/flutter/flutter/issues/152578)). This is one more reason to keep progress out of core for now.
- **Capacitor:** adding a `backButton` listener blocks Android's default back, and [`App.toggleBackButtonHandler()`](https://capacitorjs.com/docs/next/apis/app#togglebackbuttonhandler) is one global switch, the approach this RFC rejects in "A single global switch". Capacitor 9 (in development) adds gesture progress as `edgeGesture` events in its App plugin.

## Adoption strategy

- Ship the new behavior behind the `enablePredictiveBackAndroid` feature flag (see "Feature flag"). The React Native team decides when to turn it on and when to remove it.
- When the flag is removed:
  - Delete it from `ReactNativeFeatureFlags.config.js` and regenerate the feature flag files.
  - Create the callback off: `new OnBackPressedCallback(false)`.
  - Remove the flag checks in `ReactActivity.onCreate()`, `ReactActivity.setInterceptEnabled()` and `BackHandler`.
- Changelog: `[ANDROID] [BREAKING]`.
- Coordinate with:
  - **React Navigation and Expo Router:** pass `intercept: canGoBack` on their back listener, and `intercept: true` while a drawer or search bar is open.
  - **react-native-screens:** use `getBackPressedCallback()` instead of reflection when native navigation owns back.
  - **react-native-brownfield:** expose or disable its fragment callback, and document that the host owns back.
- App migration:
  - Apps that never block back: no change. They get the system animation.
  - Apps that block back: pass `intercept: true` on the listener only while needed, or update it with `subscription.setInterceptEnabled()`.

A codemod is not practical, because the correct value of `intercept` depends on app state.

## How we teach this

- **Terminology:** "intercept". Interception on means React Native takes back from Android. Interception off means Android handles back and plays its animation.
- **Key message:** on Android 16+, Android animates back by default. Pass `intercept: true` only while your screen has something to go back to. It is a request, not a guarantee.
- **Documentation:**
  - Update the [`BackHandler`](https://reactnative.dev/docs/backhandler) page with the `intercept` option, the Android 16 behavior and the example above.
  - Add a brownfield section: the host app owns back and forwards it to React Native.
  - Add a migration note to the release blog post.
- **For existing developers:** present it as a continuation of `BackHandler` with one new rule: say ahead of time when you need back.

## Unresolved questions

- How should the native module find the correct activity when interception changes: the React Native activity in front (current draft; a change is lost while a non-React Native activity is on top), a value remembered per `ReactHost` and applied on resume, or a root tag sent from JS?
- Naming: `intercept` describes the mechanism. Alternatives: `enabled` (as in Jetpack Compose), `handlesBack`.
- A native-to-JavaScript hand-off, where a library that owns the gesture passes one back press to `BackHandler` (see "Plan for the cases where a native callback wins"). Its own RFC?
- `BackHandler` listeners are shared by all React Native surfaces on one runtime. Is this in scope, or a separate RFC?
