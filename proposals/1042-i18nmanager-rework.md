---
title: Rework `I18nManager`
author:
  - Mathieu Acthernoene
date: 2026-12-01
---

# RFC1042: Rework `I18nManager`

## Summary

Make `I18nManager` simpler and easier to understand:

- `forceRTL` applies at runtime and is no longer saved to disk. It was made as a debug tool to test RTL layout without changing the device language, never to enable RTL in production apps.
- `left` / `right` styles are no longer swapped in RTL. As on the web, they are always physical, and `start` / `end` follow the layout direction.
- RTL support comes from app configuration: `RCTSupportsRTL` in `Info.plist` (new) and `android:supportsRtl` in `AndroidManifest.xml` (unchanged).
- `allowRTL`, `swapLeftAndRightInRTL` and `doLeftAndRightSwapInRTL` are deprecated and have no effect.

Implementation: [react-native#59404](https://github.com/react/react-native/pull/59404).

## Basic example

```js
I18nManager.forceRTL(true);
I18nManager.isRTL; // Before: false until a restart. After: true.

// In RTL, before: on the right. After: on the left, as on the web.
const a = { marginLeft: 16 };

// Follows the layout direction, before and after.
const b = { marginStart: 16 };
```

## Motivation

- **Two switches on Android, one on iOS.** Android needs `android:supportsRtl` and `allowRTL`. iOS only has `allowRTL`.
- **Configuration written from JS.** `allowRTL`, `forceRTL` and `swapLeftAndRightInRTL` are saved to disk and only apply after a restart.
- **The left / right swap is on by default and has no web equivalent.** On the web, `margin-left` stays on the left in RTL.

The swap is also costly to maintain:

- It mutates props during layout, through a `const_cast`, although props are meant to be immutable. The change cannot be undone.
- It needs its own code path in layout and painting on both platforms.
- It makes the result depend on the direction. Yoga ranks `marginStart` above `marginLeft`, but in RTL, the swap copies `marginLeft` into `marginStart` and drops its value. So `{ marginLeft: 4, marginStart: 12 }` gives a start margin of 12 in LTR, but 4 in RTL. The same happens with padding, position, border widths, colors and radii.

## Detailed design

### `forceRTL`

The native `forceRTL` keeps the value in memory and returns the new `isRTL`, which JS reads at once. Surfaces then lay out again with the new direction. Apps that want RTL on every launch call `forceRTL` at startup.

### No left / right swap

`left` / `right` and all their variants (`marginLeft`, `borderTopRightRadius`, `borderLeftColor`, …) are always physical. `start` / `end` and `inline` / `block` follow the layout direction, as today. The swap code is removed.

### RTL support

Without `RCTSupportsRTL` (iOS) or `android:supportsRtl` (Android), `isRTL` is always `false`. Both should probably be `false` in the app template: an app without RTL translations should not flip its layout on an RTL device.

### Deprecations

| API                       | New behavior                                                         |
| ------------------------- | -------------------------------------------------------------------- |
| `allowRTL()`              | No effect, warns once. Use `RCTSupportsRTL` / `android:supportsRtl`. |
| `swapLeftAndRightInRTL()` | No effect, warns once. Use `start` / `end` styles.                   |
| `doLeftAndRightSwapInRTL` | Always `false`, warns once.                                          |

The matching native methods are removed from `RCTI18nUtil` and `I18nUtil`. On Android, `I18nUtil.forceRTL` no longer takes a `Context`.

## Drawbacks

- **Visual breaking change.** RTL apps that expect `marginLeft` to flip must use `marginStart`.
- **Apps must opt in to RTL** with `RCTSupportsRTL` / `android:supportsRtl`.
- **`forceRTL` is no longer saved**, so apps must call it on every launch.
- **Native breaking change** for libraries that call the removed `I18nUtil` / `RCTI18nUtil` methods, or `I18nUtil.forceRTL(context, value)` on Android.

## Alternatives

- **Keep the swap, but off by default.** This keeps most of the code and two behaviors to test, for an option with no web equivalent.
- **Keep `forceRTL` persistence.** Apps can save the value themselves if they need it.

## Adoption strategy

- The deprecated APIs warn for 2 or 3 releases, then are removed.
- Apps replace `left` / `right` with `start` / `end` where the style should follow the direction. A codemod can find them, but only the app knows which ones should flip. AI agents can help with this: they can read each use in context and suggest the right prop.
- The app template sets `RCTSupportsRTL` and `android:supportsRtl` to `false` (Android is `true` today). Existing iOS apps that support RTL add `RCTSupportsRTL` during the upgrade.

## How we teach this

- Update the `I18nManager` docs.
- Add a short RTL guide with the CSS terms: **logical** props (`start`, `end`, `inline`, `block`) follow the direction, **physical** props (`left`, `right`, `top`, `bottom`) do not.
- Call out the swap removal in the release blog post.

## Unresolved questions

- Should the swap removal ship behind a feature flag for one release first?
- Should logical props win over physical props when both are set, for example `marginLeft` and `marginInlineStart`? This could be a follow-up RFC.
