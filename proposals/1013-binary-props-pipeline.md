---
title: Binary Props — phasing folly::dynamic out of Fabric's Android update pipeline
author:
- Bartłomiej Błoniarz
date: 2026-07-07
---

# RFC1013: Binary Props — phasing folly::dynamic out of Fabric's Android update pipeline

## Summary

**Target: less allocations and JNI calls when moving prop updates between c++ and JVM**

On Android, each prop update is stored in the `folly::dynamic` `rawProps` member of the C++ `Props` struct. The pipeline passes this dynamic object straight to the platform through JNI. Thus the values in the other fields of `Props` are mostly ignored.

Props 2.0, now in development, changes this approach. Codegen makes diff functions that compare the C++ structs when mounting occurs. Only the diff goes to the mounting layer. This gives a useful property: to apply many revisions, diff only the first revision and the last revision (the Pull Model).

In the current implementation, each diff is a `folly::dynamic` object. Each diff object must go to the mounting layer. Java represents it as a `ReadableNativeMap`. This is an fbjni hybrid object that keeps the `folly::dynamic` on the C++ side. The representation is lazy.

To materialize the map, Java makes two bulk JNI calls: `importKeys()` and `importValues()`. A third call, `importTypes()`, occurs when types are queried. The result puts all keys in a `String[]` and all values in a boxed `Object[]`, in a Java `HashMap`. This causes many separate memory allocations. It also causes multiple JNI calls — O(number of updates).

This RFC proposes a different design. Allocate one buffer up front. Use codegen to make diff functions that write into this buffer. Pass the buffer memory to the JVM once. Generated readers then forward the updates to the view managers.

The same records also carry animation updates. The Animation Backend writes them with its typed `AnimatedPropsBuilder` setters. It sends them straight to Java on the synchronous route, and replays them onto the C++ props on the commit route.

A reference implementation of the whole design exists for Android. On an entry-level phone (OPPO A16), with 200 animated views, it gives these results against current main with the modern flags on:

| Route | main | binary props |
|---|---|---|
| animation, synchronous route | 44.2 ms per frame | **17.6 ms** (−59%) |
| animation, native commit route | 88.3 ms per frame | **34.9 ms** (−60%) |
| React re-render on every frame | 70.2 ms per update | **60.0 ms** (−13%) |

Java allocations drop by 78% to 94% on these routes. Initial mount of a text-heavy screen is slower on the same phone (see *Measured performance*). iOS is out of scope.

## Basic example

Currently a custom component is defined like that, a js spec:

```js
type NativeProps = Readonly<{
  ...ViewProps,
  speed?: WithDefault<Float, 1.0>,
  glowColor?: ColorValue,
}>;
export default codegenNativeComponent<NativeProps>('RNTFancyGlowView');
```
and the ViewManager, which implements the generated `RNTFancyGlowViewManagerInterface<T>` (codegen derives the name from the component name and also emits the matching `RNTFancyGlowViewManagerDelegate`):

```kotlin
// author-written — identical before and after this RFC
class FancyGlowViewManager : SimpleViewManager<FancyGlowView>(),
    RNTFancyGlowViewManagerInterface<FancyGlowView> {
  override fun setSpeed(view: FancyGlowView, value: Float) { view.speed = value }
  override fun setGlowColor(view: FancyGlowView, value: Int?) { view.glowColor = value }
}
```

**Today, with Props 2.0**, codegen creates the `getDiffProps` function that returns a `folly::dynamic` that is then wrapped in a `ReadableNativeMap` in `FabricMountingManager.cpp` (`getProps()`) and written into the mount transaction. The delegate's `setProperty` method is generated to unwrap these values in JVM and forward them to the user-defined ViewManager.

```cpp
// generated C++ (today)
folly::dynamic RNTFancyGlowViewProps::getDiffProps(const Props* prevProps) const {
  const auto* oldProps = static_cast<const RNTFancyGlowViewProps*>(prevProps);
  folly::dynamic result = HostPlatformViewProps::getDiffProps(prevProps);
  if (speed != oldProps->speed) { result["speed"] = speed; }              // heap alloc, string key
  if (glowColor != oldProps->glowColor) { result["glowColor"] = *glowColor; }
  return result;  // → one ReadableNativeMap per view, bulk-imported over JNI with every value boxed
}
```

The diff reaches the delegate through three hops:

```cpp
// FabricMountingManager.cpp — getProps(): the only place the diff crosses to Java
auto diff = newProps->getDiffProps(oldProps);
return ReadableNativeMap::newObjectCxxArgs(std::move(diff));  // one Java-visible map per view
```

```kotlin
// IntBufferBatchMountItem.kt → SurfaceMountingManager.kt
INSTRUCTION_UPDATE_PROPS ->
    surfaceMountingManager.updateProps(intBuffer[i++], objBuffer[j++] as ReadableMap)
// SurfaceMountingManager.updateProps():
viewState.currentProps = ReactStylesDiffMap(props)
checkNotNull(viewState.viewManager).updateProperties(view, viewState.currentProps)
```

```java
// ViewManager.java — updateProperties(): the JNI import happens here, per view, per update
Iterator<Map.Entry<String, Object>> iterator = props.internal_backingMap().getEntryIterator();
while (iterator.hasNext()) {
  Map.Entry<String, Object> entry = iterator.next();
  delegate.setProperty(viewToUpdate, entry.getKey(), entry.getValue());
}
```

```java
// generated Java delegate (today)
public void setProperty(T view, String propName, Object value) {
  switch (propName) {                                       // string match
    case "speed":
      mViewManager.setSpeed(view, value == null ? 1f : ((Double) value).floatValue());  // boxed
      break;
    ...
  }
}
```

**Instead**, codegen generates `getBinaryDiffProps`. It uses a `BinaryPropsWriter` to append the changed props to a shared int buffer. It returns `true` when it wrote the view's props as records.

```cpp
// generated C++ (this RFC)
bool RNTFancyGlowViewProps::getBinaryDiffProps(
    BinaryPropsWriter& writer, const Props* prevProps) const {
  static const auto defaultProps = RNTFancyGlowViewProps();
  const auto* oldProps = prevProps == nullptr
      ? &defaultProps
      : static_cast<const RNTFancyGlowViewProps*>(prevProps);
  ViewProps::writeViewBinaryDiffProps(writer, prevProps);  // base View props, ids 1–511
  if (speed != oldProps->speed) {
    writer.set(RNTFancyGlowViewPropId::speed, speed);            // id 512
  }
  if (glowColor != oldProps->glowColor) {
    writer.set(RNTFancyGlowViewPropId::glowColor, *glowColor);   // id 513
  }
  return true;
}
```

On the Java side codegen generates a `setPropertyBinary` method. It switches on the prop id and forwards the value to the same author-written setter.

```java
// generated Java delegate (this RFC)
public static final class PropId {
  public static final int SPEED = 512;
  public static final int GLOW_COLOR = 513;
}

@Override
public void setPropertyBinary(T view, int propId, BinaryPropReader reader) {
  switch (propId) {
    case PropId.SPEED:
      mViewManager.setSpeed(view, reader.readFloat(1f));   // the default when the record is null
      break;
    case PropId.GLOW_COLOR:
      mViewManager.setGlowColor(view, reader.isNull() ? null : reader.readInt());
      break;
    default:
      super.setPropertyBinary(view, propId, reader);       // base View props
  }
}
```

Records from all views land in one buffer per mount transaction and cross JNI once.

## Motivation

### The current solution doesn't scale well

For every updated view, the current pipeline:

1. builds a `folly::dynamic` diff object in C++ — a heap allocation per prop, keyed by strings;
2. wraps it into one `ReadableNativeMap` **per view** (`getProps()` in `FabricMountingManager.cpp`) — a JNI hybrid object allocation; the map is lazy, and the contents are pulled into Java by **bulk JNI calls** (`importKeys()` + `importValues()` in `ReadableNativeMap.kt`);
3. walks the map in Java — string-matching each prop name in a generated switch, receiving every value as a boxed `Object` (`Double`, `Integer`).

The two structural problems are **many small allocations** and **per-view JNI crossings to materialize the maps** — both scale per prop × per view × per frame (this is especially a problem for animations).

### Before and after

| per view per frame | map path (today) | binary path (this RFC) |
|---|---|---|
| serialize the diff (C++) | build `folly::dynamic` — allocations, string keys | append records to one shared int buffer |
| cross the boundary | 1 JNI map object + bulk import calls (every value boxed), per view | one buffer crossing **per transaction** |
| dispatch (Java) | string-match names, unbox `Object`s | id switch, unboxed reads |
| **Java allocation, synchronous animation route** (200 views) | **579 KB per frame** | **34 KB per frame** |

Full results are in *Measured performance*.

## Detailed design

### Prerequisite: Props 2.0

Binary emission starts from field-level diffs. Props 2.0 already provides them. Codegen generates `getDiffProps` / `getDiffPropsImplementationTarget` for every component. The ~8 hand-written core Props classes implement the same pair. With the flags active, `Props::rawProps` stays empty for conforming components.

The Props 2.0 flag set contains three flags:

- `enablePropsUpdateReconciliationAndroid` — the mount computes the update with `getDiffProps`. It compares the last mounted shadow node with the newly committed shadow node.
- `enableAccumulatedUpdatesInRawPropsAndroid` (Props 1.5) — merges the previous `rawProps` into the new ones. A dynamic diff against the last mounted tree is then complete. This is the fallback for non-conforming components.
- `enableExclusivePropsUpdateAndroid` — skips the Props 1.5 `rawProps` accumulation fully when Props 2.0 covers the component. This is what leaves `Props::rawProps` empty.

The gate operates per component. `getDiffPropsImplementationTarget()` must match the registered component name (`ConcreteComponentDescriptor.h`). Hand-written props classes that have not implemented the pair keep the fallback.

Binary props add one flag, `enableBinaryPropsAndroid`. It requires `enablePropsUpdateReconciliationAndroid`.

### The record format

The buffer is a sequence of 32-bit ints. Java receives it as an `int[]`. We read the batch by iteration only. Random access is not necessary.

Each prop update is one record. The first int of a record is its header:

```text
header = propId << 8 | tag
```

The tag says how the value is stored. The ints after the header depend on the tag:

| Tag | Name | Ints after the header |
|---|---|---|
| 0 | Null | nothing |
| 1 | Bool | the value |
| 2 | Int | the value; for an enum, the index of its string |
| 3 | Float | the float bits |
| 4 | Double | the high and the low half of the double bits |
| 5 | Percent | the float bits |
| 6 | String | the number of code points, then one int per code point |
| 7 | Array | the number of elements, the number of ints they take, then the elements |
| 8 | Map | the number of entries, the number of ints they take, then per entry a String key and the value |
| 9 | (unused) | reserved; an earlier struct encoding with a tag per field was removed |
| 10 | Raw | the number of ints, then ints that only the component reads |
| 11 | Compact struct | see *Nested objects* |
| 12 | Compact struct array | see *Arrays and arrays of structs* |

Inside arrays and maps, the first int of a value is the tag alone. There is no prop id.

Every container carries the number of ints it takes. Scalars have fixed sizes. So a reader can skip any record it does not understand, without knowing the component. The Java reader, the debug decoder and the animation record store all use this.

For example, `speed = 2` and `glowColor = red` from the basic example are five ints:

```text
[512 << 8 | 3, 0x40000000,   // speed: Float 2.0
 513 << 8 | 2, 0xFFFF0000]   // glowColor: Int, ARGB
```

The first version of this RFC argued that the schema alone gives the layout, so records need no type tag. That is still true inside a compact struct: its fields have no tags, and the reader needs the generated descriptor. The outer tag is still useful. It lets readers skip records. It lets self-describing Mixed values and private Raw sections sit next to typed records. It lets the debug check and the C++ animation replay read records of any component.

The protocol lives inside one process. C++ and Java are built from the same sources. It is not a persisted format or a stable ABI between versions.

### Prop ids

The id space needs attention. Custom components can derive only from the base view. The codegen schema's `ExtendsPropsShape` admits exactly one value, `ReactNativeCoreViewProps` (`CodegenSchema.js`). Thus we can divide the id space into two segments:

```text
id      0   the component's own Raw section (see *Custom writers and readers*)
ids 1…511   base ViewProps — core-owned
ids 512…    component-local, dense from 512
```

Different native components can reuse the ids from 512 on. The mounting layer forwards the records of each view to the generated `ViewManagerDelegate` for that view's component. The delegate lookup goes through the view's `ViewManager`, exactly as the string path does. Thus a component-range id never reaches the switch of a different component.

Component ids are dense. The fallback (see *Compatibility fallback*) loads the names of a component's props by asking for ids 512, 513, … and stops at the first id without a name.

### Covering every prop type

Every prop type has a binary encoding. Below is the shape of the generated code for each kind of prop, using this spec:

```js
type GlowStop = Readonly<{ offset: Float, color: ColorValue }>;
type NativeProps = Readonly<{
  ...ViewProps,                                       // transform, backgroundColor … (base range)
  speed?: WithDefault<Float, 1.0>,                    // scalar, id 512
  glowColor?: ColorValue,                             // optional without default, id 513
  halo?: Readonly<{ radius: Float, tint?: ColorValue }>,  // nested object, id 514
  stops?: ReadonlyArray<GlowStop>,                    // array of structs, id 515
  meta?: UnsafeMixed,                                 // Mixed, id 516
}>;
```

**1. Scalars and optionals.** A changed scalar is one record. A cleared optional is a Null record.

```cpp
// differ
if (speed != oldProps->speed) {
  writer.set(RNTFancyGlowViewPropId::speed, speed);
}
```
```java
// reader
case PropId.SPEED:
  mViewManager.setSpeed(view, reader.readFloat(1f));
  break;
case PropId.GLOW_COLOR:
  mViewManager.setGlowColor(view, reader.isNull() ? null : reader.readInt());
  break;
```

Enums travel as the index of the value in the enum's list of strings. Both sides generate the same list.

**2. Transforms.** Today the transform crosses the boundary as the ops array (`[{translateX: 5}, {rotateZ: 0.785}, …]`). `getDiffProps` re-serializes the typed `TransformOperation`s back into dynamics. Java stores the ops in a view tag. Java resolves the ops into a 4×4 matrix with `TransformHelper.processTransform`. This step resolves `%` translates against the current view size.

Java then decomposes the matrix (`MatrixMathHelper.decomposeMatrix`). It applies translate, rotate, and scale to the view. When the layout size of the view changes, Java runs all these steps again from the stored ops (`onLayoutChange` in `BaseViewManager`).

We considered three encodings:

1. *Serialize the ops* as `(opType, value)` records. C++ already holds the transform normalized as `TransformOperation{type, ValueUnit×3}`, with angles pre-parsed to radians, so no side parses strings.
2. *Resolve to a 4×4 matrix in C++ and ship 16 floats.* A baked matrix cannot be resolved again when only the layout changes, so `%` translates and `transformOrigin` would go stale.
3. *Decompose in C++ and ship translate, rotate and scale directly.* This needs no Java matrix math, but it covers only canonical shapes and only Android could use it.

The design uses option 1. The transform is an Array record. Its elements are pairs: an Int with the operation type, then the value as a Float or a Percent.

```text
transform: [{translateX: 10}, {rotateZ: 0.5}, {scale: 2}]

[Transform << 8 | 7, 6, 12,           // Array: 6 elements, 12 ints
 2, TranslateX,  3, bits(10.0),
 2, RotateZ,     3, bits(0.5),
 2, Scale,       3, bits(2.0)]
```

Java keeps the operations, as it does today. It stores the owned record in the same `R.id.transform` view tag. Layout changes and `transformOrigin`-only updates replay it, as they replay the map today.

On top of this, Java has a fast path for the most common animated transforms. It applies when:

- every operation is `translateX`, `translateY`, `rotateX`, `rotateY`, `rotateZ`, `scale`, `scaleX` or `scaleY`;
- every value is a finite number, not a percentage;
- `transformOrigin` is absent or `[null, null, 0]`.

The fast path multiplies 3×4 affine matrices in place, in the same term order as the full path. It then uses the same scale, shear, flip and rotation extraction as `decomposeMatrix`. It writes the same View fields. Anything else - skew, perspective, `matrix`, percentages, a custom origin, or a singular or non-finite result - takes the full path.

Tests compare the two paths bit for bit over generated operation sequences, rounding and signed-zero boundaries. They also compare against outputs frozen from the original decomposition.

The July prototype used option 3 for the canonical shape. Its measurements are therefore not measurements of this path.

**3. Nested objects.** In the spec they have a fixed, declared shape (`halo` above). Unlike Mixed, codegen generates a typed C++ struct for them, and that is the member type:

```cpp
// generated Props (today)
struct RNTFancyGlowViewHaloStruct {
  Float radius{0.0};
  SharedColor tint{};
  bool operator==(const RNTFancyGlowViewHaloStruct&) const = default;
};
RNTFancyGlowViewHaloStruct halo{};
```

With Props 2.0 the diff is at prop granularity: the compare is field-wise, but on any change the whole object is serialized back into a dynamic:

```cpp
// generated getDiffProps (today)
if (halo != oldProps->halo) { result["halo"] = toDynamic(halo); }
```

and the setter receives the complete value as a `ReadableMap`:

```java
// generated Java delegate (today)
case "halo":
  mViewManager.setHalo(view, (ReadableMap) value);
  break;
```

We must keep this contract: a record always carries the whole new value of the prop, never a partial value. The setter replaces the previous value. Managers rely on this contract. They keep the received object and use it after the setter returns. `BaseViewManager` stores `transform` and `filter` in view tags; it re-reads the `transform` tag on layout changes and the `filter` tag in `onAfterUpdateTransaction`. `ReactScrollView` keeps the last `contentOffset` map and compares the next map against it.

Codegen now also generates a descriptor of the struct, and one `writeFields` function. The same `writeFields` builds the binary record and the dynamic for `getDiffProps`; the dynamic takes its field names from the descriptor. With `generateOptionalObjectProperties`, `tint` is a `std::optional` member, and the generated code is:

```cpp
// generated header (this RFC)
inline constexpr std::array<BinaryStructField, 2> RNTFancyGlowViewHaloLayoutFields{{
    {0, "radius", binaryFloat32, false},
    {1, "tint", binaryInt32, true},           // optional: it has a presence bit
}};
inline constexpr auto RNTFancyGlowViewHaloLayout =
    makeBinaryStructDescriptor<RNTFancyGlowViewHaloLayoutFields>();
constexpr const BinaryStructDescriptor& binaryStructDescriptor(
    std::type_identity<RNTFancyGlowViewHaloStruct>) {
  return RNTFancyGlowViewHaloLayout;
}

template <typename Sink>
void writeFields(Sink& sink, const RNTFancyGlowViewHaloStruct& value) {
  sink.set(RNTFancyGlowViewHaloField::radius, value.radius);
  if (value.tint.has_value()) {
    sink.set(RNTFancyGlowViewHaloField::tint, static_cast<int32_t>(**value.tint));
  }
}
```

The differ writes the whole struct as one record:

```cpp
// differ
if (halo != oldProps->halo) {
  writer.set(RNTFancyGlowViewPropId::halo, halo);
}
```

The record is a compact struct (tag 11). Its fields are in spec order and carry no headers:

```text
[header, payload ints, presence masks…, bodies of the present fields…]
```

There is one 32-bit presence mask per 32 fields. Bit *i* is field *i* in spec order. A required field is always present. An absent optional field and a field set to null are different: the first has no bit, the second has a bit and a null body. A nested struct has the same body without the header: `[body ints, masks…, fields…]`.

For `halo = {radius: 8}`, and then for `halo = {radius: 8, tint: red}`:

```text
[514 << 8 | 11, 2, 0b01, bits(8.0)]
[514 << 8 | 11, 3, 0b11, bits(8.0), 0xFFFF0000]
```

On the Java side the generated delegate holds the same descriptor:

```java
// generated Java delegate (this RFC)
private static final BinaryStructDescriptor HALO_LAYOUT = new BinaryStructDescriptor(
    new BinaryStructDescriptor.Field(0, "radius", BinaryValueDescriptor.FLOAT32, false),
    new BinaryStructDescriptor.Field(1, "tint", BinaryValueDescriptor.INT32, true));

case PropId.HALO:
  mViewManager.setHalo(view, reader.isNull() ? null : reader.readMap(HALO_LAYOUT));
  break;
```

`reader.readMap(layout)` checks the record and copies exactly its ints into a new `int[]`. It returns a `BinaryReadableMap` over that copy. The map reads a field only when the setter asks for it. Nested maps and arrays share the same copy. Nothing else is allocated up front: no index and no `HashMap`.

To find field *k*, the reader needs the position of its body. Fixed-width fields come first in most structs. The descriptor groups them by width. The reader counts the present fields before *k* in each group with one `popcount` per mask word. Past the first variable-width field (a string, a nested struct), it walks the bodies forward.

The setter keeps its `setHalo(view, ReadableMap)` signature, so nothing changes for component authors. `toHashMap()` still returns an ordinary, fresh Java map for code that needs one. Typed Java classes could be generated later as a per-component opt-in; that changes the author API, so not during the migration.

**4. Arrays and arrays of structs.** A typed array is a count, the ints its elements take, then the elements. An array of structs at the top of a prop is its own record (tag 12):

```text
[header, count, element ints, element bodies…]
```

Each element body is a nested struct body. For `stops = [{offset: 0, color: red}, {offset: 1, color: blue}]`:

```text
[515 << 8 | 12, 2, 8,
 3, 0b11, bits(0.0), 0xFFFF0000,
 3, 0b11, bits(1.0), 0xFF0000FF]
```

```cpp
// differ
if (stops != oldProps->stops) {
  writer.set(RNTFancyGlowViewPropId::stops, stops);
}
```
```java
// reader
private static final BinaryValueDescriptor STOPS_ELEMENT =
    BinaryValueDescriptor.structure(GLOW_STOP_LAYOUT);

case PropId.STOPS:
  mViewManager.setStops(view, reader.isNull() ? null : reader.readArray(STOPS_ELEMENT));
  break;
```

`readArray` returns a lazy `BinaryReadableArray` over an owned copy, like `readMap`. Arrays of scalars and arrays of arrays use the tagged Array encoding (tag 7) inside, so each element keeps its own tag.

**5. Nullable values and unions.** Some fields can hold one of several kinds of value. A dimension, for example, can be a number, a percentage or `auto`. The descriptor lists the possible kinds as numbered arms. The body is the arm number, then the value:

```text
[armIndex, arm body…]
```

A nullable struct is a union of Null and the struct, with one rule everywhere: null is `[0]`, an empty struct is `[1, 0]`, a struct with fields is `[1, ints, masks…, fields…]`.

Two arms can store the same C++ type. A point value and a percentage are both a `float`. Writers therefore never pick an arm from the value's type. They name it, with `binaryUnionArm(index, value)`, or use a typed overload such as the `ValueUnit` one.

**6. Mixed / `UnsafeMixed`** — the one type with no static schema. In the spec it is the escape hatch for "any JSON value" - the shape is not declared and can change between renders:

```js
<FancyGlowView meta={{glow: 'outer', levels: [1, 2, 3]}} />
<FancyGlowView meta={42} />   // also legal
```

Libraries use it to keep props loosely typed - react-native-svg wraps `fill`, `stroke` and `font` in `UnsafeMixed`, and those are commonly animated.

At parse time the whole JS value is walked and materialized into a `folly::dynamic` (`jsi::dynamicFromValue`), and that is also the type of the generated member - there is no static type that could hold it:

```cpp
// generated Props (today)
folly::dynamic meta{};
```

With Props 2.0 there is no typed field to diff, so the generated diff deep-compares the two dynamics and on change copies the whole value into the diff object:

```cpp
// generated getDiffProps (today)
if (meta != oldProps->meta) { result["meta"] = meta; }   // deep compare + deep copy
```

which then crosses as part of the view's `ReadableNativeMap`, and the setter receives a `Dynamic` (Mixed can be a scalar, not just a map):

```java
// generated Java delegate (today)
case "meta":
  mViewManager.setMeta(view, new DynamicFromObject(value));
  break;
```

On the binary path the writer serializes the dynamic as an ordinary tagged value. It needs no new tag. A map is a Map record with String keys, an array is an Array record, and a scalar is a scalar record. Each value carries its own tag, so arrays can mix types.

```cpp
// differ
if (meta != oldProps->meta) {
  writer.set(RNTFancyGlowViewPropId::meta, meta);
}
```

For `meta = {a: [1, null]}` the record is:

```text
[516 << 8 | 8, 1, 9,        // Map: 1 entry, 9 ints
 6, 1, 97,                  // key String "a"
 7, 2, 3,                   // Array: 2 elements, 3 ints
 2, 1,                      // Int 1
 0]                         // Null
```

Integers that fit in 32 bits are Int records. Other numbers are Double records.

Java copies the value's ints and wraps them in the same lazy map or array:

```java
// generated Java delegate (this RFC)
case PropId.META:
  mViewManager.setMeta(view, new DynamicFromObject(reader.readValue()));
  break;
```

The C++ member stays a `folly::dynamic`, because the parser produces one. Mixed props no longer force the whole component onto the map path.

### Equality of retained values

Managers compare retained maps against the next value. `ReactScrollView` does this with `contentOffset`. The same view can receive a `ReadableNativeMap` on creation and a `BinaryReadableMap` on an update. So equality must work across implementations.

The readable classes now compare by content:

- maps compare their key sets and values, independent of key order;
- arrays compare their elements in order;
- numbers compare as `Double`, so `1` and `1.0` are equal;
- NaN equals NaN, and `0.0` and `-0.0` differ;
- `hashCode` follows the same rules in every implementation.

This covers `ReadableNativeMap`, `ReadableNativeArray`, `JavaOnlyMap`, `JavaOnlyArray`, `BinaryReadableMap` and `BinaryReadableArray`. Two native maps compare in C++, in one JNI call. Other pairs stream through one Kotlin helper, without first building a Java collection.

This changes existing behavior. Before, these classes only compared equal to their own class. A `JavaOnlyMap` holding `1` and one holding `1.0` were different. Native arrays hashed by identity. Third-party readable classes keep their own `equals`.

### Dispatch and base-prop overrides

The string path dispatches as follows today. The `setProperty` switch of the generated delegate covers the component's own props. An unmatched prop falls through `super.setProperty` to `BaseViewManagerDelegate`. There, a `when` over the `ViewProps` names ends in a **virtual call on the concrete ViewManager** (`mViewManager.setBackgroundColor(…)`).

A component spec can redeclare a base prop name. Then codegen emits a case for it in the derived switch. This case **shadows** the base case. Exactly one setter runs per prop.

The binary path reproduces both behaviors. Base-range ids fall through to `setPropertyBinary` on the base delegate. A redeclared base prop gets a component-range id. The generated writer first writes the View records, then removes the records of the redeclared props:

```cpp
// generated C++ (this RFC) — spec redeclares base `opacity`
auto start = writer.ints().size();
ViewProps::writeViewBinaryDiffProps(writer, prevProps);
writer.removeProps(start, RNTFancyGlowViewPropsRedeclaredViewProps.span());
if (opacity != oldProps->opacity) {
  writer.set(RNTFancyGlowViewPropId::opacity, opacity);   // a component id
}
```

```kotlin
// BaseViewManagerDelegate — the base range, the same virtual calls as the string switch
override fun setPropertyBinary(view: T, propId: Int, reader: BinaryPropReader) {
  mViewManager.setBaseViewPropFromBinary(view, propId, reader.buffer, reader.index, true)
}

// BaseViewManagerBinaryProps.kt
internal fun <T : View> BaseViewManager<T, *>.setBaseViewPropFromBinary(...) {
  when (id) {
    Id.OPACITY -> setOpacity(view, readFloat(buffer, i, 1f))
    Id.ELEVATION -> setElevation(view, readFloat(buffer, i))
    ...
  }
}
```

```java
// generated Java delegate (this RFC) — spec redeclares base `opacity`
public void setPropertyBinary(T view, int propId, BinaryPropReader reader) {
  switch (propId) {
    case PropId.SPEED: mViewManager.setSpeed(view, reader.readFloat(1f)); break;
    case PropId.OPACITY: mViewManager.setOpacity(view, reader.readFloat(1f)); break;  // shadows the base case
    default: super.setPropertyBinary(view, propId, reader);   // base range 1–511 → BaseViewManagerDelegate
  }
}
```

One behavior differs. Setters now run in the order the props are diffed. The map path runs them in `HashMap` order. Both paths call the same setters with the same values.

### View creation

`getDiffProps(nullptr)` diffs against static defaults, so creation and preallocation reuse the same protocol. Layout props never travel this pipeline — they ship as layout metrics.

Preallocation also uses records. The views of one drain are created in one call, with their initial records in one buffer.

### Compatibility fallback

The map path stays as a fallback, per view. There are two cases.

**The C++ props cannot write records.** `Props::getBinaryDiffProps` returns `false` by default. Then the view's props go as a map in that transaction, as today.

- View, Text (Paragraph), Image and ScrollView write records.
- Generated components write records once they are regenerated.
- TextInput, other hand-written core props and unported hand-written library props stay on the map path.

**The Java manager cannot read records.** A manager reads records when its delegate supports them. It must also not override a hook that needs the props map: `updateProperties`, `updateState`, `createView`, or the four-argument `createViewInstance`. A manager can return `true` from `experimental_supportsBinaryProps()` itself when it handles these hooks (see *Custom writers and readers*).

For any other manager, Java decodes the records back into a map. It then calls `updateProperties` as today. To decode, it needs the names and layouts of the component's props:

- a generated delegate provides them;
- a manager without a generated delegate gets them from C++. Java asks once per component and caches the answer.

This covers managers that use only `@ReactProp` setters, and libraries that check in generated Java from an older codegen.

A component's Raw section has no map form. If the manager cannot read records, the Raw content is dropped. React Native reports one soft exception per component.

The first version of this RFC promised to remove the map path at the end. This design keeps it, for the cases above. *Open questions* lists the options for its end state.

### Debug check

In debug builds, each mount writes both encodings. The records are decoded back to a `folly::dynamic` and compared with the `getDiffProps` output. A difference logs both values and asserts. Every debug session is a parity test. Props 2.0 shipped with the same cross-validation pattern.

### Custom writers and readers

Some libraries do not use the generated code. Expo views are the main example. Their wrapper managers override `updateProperties`, iterate the map keys, and call Kotlin `Prop("name")` closures. They also read props during state updates. Hand-written C++ Props classes are the other group.

These APIs are marked unstable (`@UnstableReactNativeAPI` in Java). A component's C++ and Java halves must ship together. A descriptor is part of the component's implementation, not a schema shared across versions.

**C++: typed records.** A hand-written Props class writes the View records first. It then writes its own records with the same writer:

```cpp
bool GlowChartProps::getBinaryDiffProps(
    BinaryPropsWriter& writer, const Props* prevProps) const {
  const auto& oldProps = prevProps == nullptr
      ? defaultProps
      : static_cast<const GlowChartProps&>(*prevProps);
  ViewProps::writeViewBinaryDiffProps(writer, prevProps);
  if (lineWidth != oldProps.lineWidth) {
    writer.set(GlowChartPropId::lineWidth, lineWidth);   // 512
  }
  if (gradient != oldProps.gradient) {
    writer.set(GlowChartPropId::gradient, gradient);     // a compact struct
  }
  return true;
}
```

A struct type needs two overloads: `binaryStructDescriptor`, which gives its descriptor, and `writeFields`, which writes each set field. The binary writer uses both to write a compact struct. The map payload uses the same `writeFields` and takes the field names from the descriptor:

```cpp
inline constexpr std::array<BinaryStructField, 2> pointFields{
    {{0, "x", binaryInt32}, {1, "unit", binaryYogaValueDescriptor, true}}};
inline constexpr auto pointLayout = makeBinaryStructDescriptor<pointFields>();

constexpr const BinaryStructDescriptor& binaryStructDescriptor(std::type_identity<Point>) {
  return pointLayout;
}
template <typename Sink>
void writeFields(Sink& sink, const Point& value) {
  sink.set(0, value.x);
  sink.set(1, value.unit);
}
```

`getBinaryPropNames()` returns the name, enum strings and descriptor of each prop id. The fallback and the debug check use it. Struct fields are named only in their descriptor.

**C++: Raw sections.** A component can also write its own format. A Raw record holds ints that only the component reads:

```cpp
if (path != oldProps.path) {
  auto section = writer.beginRaw(GlowChartPropId::path);
  appendPathCommands(section.ints(), path);   // the component's own encoding
  writer.end(section);
}
```

The Raw record with id 0 is the component's section. A writer can put records inside it with a second writer. Expo-style props, which have names only at runtime, fit there as one Mixed map:

```cpp
auto section = writer.beginRaw(0);
BinaryPropsWriter nested(section.ints());
nested.set(1, runtimeProps);   // folly::dynamic object: {"contentFit": "cover", …}
writer.end(section);
```

The writer leaves out base View props from that map. `viewPropId(name)` tells which names are View props.

**Java: reading records.** A manager with a generated delegate can override `setPropertyBinary` for some ids and pass the rest on:

```kotlin
override fun setPropertyBinary(view: GlowChartView, propId: Int, reader: BinaryPropReader) {
  if (propId == GlowChartManagerDelegate.PropId.PATH) {
    view.setPathCommands(reader.buffer, reader.rawStart, reader.rawSize)
  } else {
    super.setPropertyBinary(view, propId, reader)
  }
}
```

A manager without a generated delegate opts in explicitly. A wrapper that must run its steps in a fixed order overrides the outer hook. There are two overloads; the second also carries map overrides.

```kotlin
override fun experimental_supportsBinaryProps(): Boolean = true

override fun experimental_updatePropertiesFromBinary(
    view: View, buffer: IntArray, start: Int, end: Int) {
  // 1. the wrapper's own props, through the same closures as the map path
  BinaryPropReader.forEach(buffer, start, end) { id, reader ->
    if (id == BinaryPropIds.COMPONENT_SECTION) {
      val records = reader.records()
      while (records.next()) {
        if (records.id == 1) applyNamedProps(view, checkNotNull(records.readMap()))
      }
    }
  }
  // 2. props derived from state
  refreshStateProps(view)
  // 3. base View props it does not own
  BinaryPropReader.forEach(buffer, start, end) { id, reader ->
    if (id in 1..511) reader.applyBaseProp(this, view)
  }
  onAfterUpdateTransaction(view)
}
```

**Lifetimes.** The `BinaryPropReader`, its `buffer` and the Raw offsets are borrowed. They are valid only during the call. A setter that keeps Raw content must copy it. Values from `readMap`, `readArray` and `readValue` are owned copies. Setters can keep them after the update, after the buffer is reused, and after unmount.

**State updates.** On the map path, `updateState(view, props, stateWrapper)` receives the props map. On the binary path it receives a sentinel `ReactStylesDiffMap`, not a decoded copy of the records. A manager keeps the state-derived values that its setters maintain, and combines them with the new `StateWrapper`. Updates with props only still refresh the state-derived props. Updates with state only still combine with the retained custom props.

A test fixture shaped like the Expo wrappers covers this contract. It runs on the JVM, and through the real `SurfaceMountingManager` on an Android emulator.

### Animation Backend

The first version of this RFC left the Animation Backend as an open question. It is now part of the design.

The backend applies updates through two paths:

```c++
  for (auto& [surfaceId, updates] : surfaceUpdates) {
    if (updates.hasLayoutUpdates) {
      commitUpdates(surfaceId, updates);
    } else {
      synchronouslyUpdateProps(updates.propsMap);
    }
  }
```

The first path applies updates through a commit to the ShadowTree. The second path applies them to the platform directly. Both now use the same records.

**Writing records.** `AnimatedPropsBuilder` already had a typed setter for each animatable prop. With binary props on, each setter appends a record instead of a typed prop object:

```cpp
void AnimatedPropsBuilder::setOpacity(Float value) {
  if (useBinaryAnimatedProps()) {
    BinaryPropsWriter writer{records};
    writer.set(ViewPropId::Opacity, value);
    return;
  }
  set<Float>(OPACITY, value);
}
```

The builder uses the same View writers as mounting. Transforms, colors, dimensions, filters and shadows produce the same records as a mount. Layout props mark the update as a layout update.

**Synchronous route.** The records of all animated views go to Java in one buffer per frame. Java applies them with the same setters as a mount. There is no `ReadableNativeMap` per view.

**Commit route.** The backend replays the records onto the C++ props of each view (`applyBinaryAnimatedProps`). The ShadowTree stays the source of truth. Props that are not View props, such as text, still use the map replay.

**Native Animated.** The C++ Native Animated nodes write records directly, through the same writers. Its values no longer go through `folly::dynamic` on the way to the backend.

**Flat record store.** Between frames, the backend keeps the latest records of each view in one flat `int` array per surface. Each view has a slot. A new record of a prop replaces the old one whole. The store finds record boundaries from the outer lengths, so it does not need the component's descriptors. It compacts the array when too much of it is unused.

**Frame slots.** Producers can write into a frame instead of returning a list of mutations:

```cpp
backend->startAnimationFrame(
    [](AnimationTimestamp timestamp, AnimationFrame& frame) {
      std::vector<int32_t> records;
      BinaryPropsWriter writer{records};
      writer.set(ViewPropId::Opacity, opacityAt(timestamp));
      frame.write(tag, family, records);
    });
```

The frame keeps its slots, its records and the JNI transfer buffers from one frame to the next. Only the records written in the current frame are sent. The buffers are released when animations pause. Producers that still return `AnimationMutations` can add them with `frame.add(mutations)`.

The `AnimationFrame` API is unstable. It is meant for animation libraries, and its shape can change.

## Measured performance

### Setup

All final numbers come from one campaign on one phone:

- **Phone:** OPPO A16 (CPH2269, Helio G35), Android 11, arm64.
- **Build:** release, arm64 only, Hermes built from source with the same bytecode version in every APK.
- **Workload:** 200 accessibility-heavy views. Each view animates opacity, a rotation and a scale. A run requests 600 updates. The JS is byte-identical in every APK.
- **Routes:** the synchronous route and the native commit route of the shared Animation Backend, and a React route that calls `setState` from `requestAnimationFrame`.
- **Base:** current main with the Pull Model, the Props 2.0 flags, the optimized shared animation backend and preallocated diffs on insert. Every arm has these flags on.
- **Rounds:** six rounds per route. Each round runs every arm once, in a rotated order. Each comparison pairs runs of the same round.
- **Statistics:** medians of the six run means. Percentages are means of the six paired percentage differences, with 95% paired-t intervals.

Native cadence is the time per frame over 600 frame intervals. React cadence is the time between producer callbacks over 599 intervals. It is not the time per displayed update.

### Animation and React updates

| Route | main | binary props | Change [95% interval] | Java allocation |
|---|---|---|---|---|
| Synchronous | 44.2 ms/frame | 17.6 ms/frame | −59.2% [−61.9, −56.5] | 579 → 34 KB/frame (−94%) |
| Native commit | 88.3 ms/frame | 34.9 ms/frame | −60.5% [−61.2, −59.8] | 832 → 77 KB/frame (−91%) |
| React | 70.2 ms/update | 60.0 ms/update | −12.9% [−17.9, −7.8] | 184 → 40 KB/update (−78%) |

Every round was faster with binary props on every route.

The C++ props iterator setter (`enableCppPropsIteratorSetter`) is a separate flag. With it on in both arms:

| Route | main + iterator | binary props + iterator | Change [95% interval] |
|---|---|---|---|
| Native commit | 81.8 ms/frame | 29.0 ms/frame | −64.6% [−65.6, −63.6] |
| React | 49.7 ms/update | 47.8 ms/update | −4.5% [−8.9, −0.0] |

Where the time goes, per frame, against main:

| Stage | Synchronous route | Native commit route |
|---|---|---|
| Animation Backend callback | −64.1% | −62.9% |
| Direct platform write | 37.7 → 11.8 ms (−67.5%) | 42.5 → 11.9 ms (−71.9%) |
| Commit | – | 35.9 → 16.9 ms (−52.9%) |
| Mount: encode the transaction | – | 3.74 → 1.93 ms (−48.1%) |
| Mount: apply in Java | – | 18.2 → 1.7 ms (−90.6%) |

On the native commit route, current main already writes the props directly to the platform before each commit. The direct write row measures that write.

The direct write on the synchronous route is 37.7 → 11.8 ms per frame for 200 views. That is about 189 → 59 µs per view.

On the React route the mount encode time drops by 44% and the Java mount time by 49%.

### Binary props off

The new code must not slow down apps that keep the flag off. The same APK was measured with the flag off, against main. A comparison fails when the whole 95% interval is slower than main by more than a threshold. The threshold is the larger of 5% of main's time and 0.5 ms per frame.

| Route | Flag off − main, cadence [95% interval] | Result |
|---|---|---|
| Synchronous | +0.2 ms [−1.5, +2.0] | no regression |
| Native commit | −2.0 ms [−3.5, −0.6] | no regression |
| React | +0.5 ms [−5.5, +6.6] | unresolved |

On the React route the interval is too wide to show either a regression or equivalence. React cadence varies between rounds. On the same route, Java mount time with the flag off is 3% slower than main (+0.71 ms [+0.29, +1.13]).

### Initial mount

The final campaign does not measure initial mount well. It times the props setters during mount, and that time depends on scheduling. So the numbers below come from earlier measurements of the stack, before the compact struct encoding. They have not been repeated on the final revision.

The screen is a benchmark list with 128 items of text, images and a horizontal scroll (604 native views). It ran on the OPPO A16 and a Samsung Galaxy A16, twelve paired rounds each.

| Mount, binary props vs main | OPPO A16 | Samsung Galaxy A16 |
|---|---|---|
| Text-heavy labels | **+54.5 ms** [+22.3, +89.0], slower | −10.5 ms [−30.3, +9.9], unresolved |
| Identical short labels (cheap layout) | −59.5 ms [−108.1, −23.2], faster | −27.9 ms [−56.3, −6.9], faster |

Earlier rounds on the OPPO gave +47 to +63 ms for the text-heavy case.

Traces of the text-heavy case compared two builds of the stack: one where only View props use records, and one where Text, Image and ScrollView props also do. The second build is the slower one.

- In the second build, preallocating the views on the UI thread takes about 95 ms less. Text views account for most of it.
- The UI thread then waits for the JS thread, which is still running layout for the same commit.
- The final mount then runs on the slow CPU cluster, at a lower clock. In the first build it ran on the fast cluster.
- The final mount transaction has the same operations in both builds.

So the regression comes from where and when the scheduler runs the final mount, not from more work. We did not measure the effect of CPU placement alone.

### Earlier prototype numbers

The first version of this RFC reported numbers from a July prototype. They are kept here for history. The prototype used option 3 for transforms. Its synchronous-route starting point used Props 1.5.

| scenario (200 animated views, per frame) | map path | binary path |
|---|---|---|
| animation, synchronous route | 64.3 ms | 17.1 ms |
| animation, commit route | 51.7 ms | 27.8 ms |
| React-driven re-render, same screen | 82.9 ms | 59.1 ms |

That version also said the boundary cost per view drops from about 257 µs to about 36 µs. The two numbers came from different routes. Compared on the same route, the prototype gave:

- synchronous route, direct platform write: 256.6 → 39.7 µs per view;
- commit route, Java mount: 143.7 → 36.3 µs per view.

### Struct encoding

The compact struct encoding was chosen from a codec benchmark on the same OPPO phone. It compared four designs for six struct shapes, from `shadowOffset` to four box shadows. Against tagged field-id records with eagerly built maps, spec-order structs with lazy maps:

- read every field 5–40% faster;
- read the first and last field 10–81% faster;
- hand a value to a setter that only keeps it 40–88% faster;
- use 29–44% fewer bytes;
- allocate 63–81% less Java memory.

This was an isolated benchmark, not a whole-app measurement. The workload in the final campaign animates opacity and transforms. It does not exercise compact structs much.

### Not measured

- iOS. The design is Android-only, and no iOS code changed.
- Other phones in the final campaign. The earlier mount rounds also used a Samsung Galaxy A16.
- Initial mount on the final revision.
- Real Expo modules and third-party libraries. The custom writer and reader contract is covered by test fixtures.
- Apps that animate compact structs heavily, such as box shadows.

## Adoption strategy

**Flag.** `enableBinaryPropsAndroid` turns the binary path on. It is off by default. It needs `enablePropsUpdateReconciliationAndroid`.

**Safety mechanism.** The debug check runs both encodings on every mount (see *Debug check*).

**Fallback.** Components and managers that cannot use records keep the map path, per view (see *Compatibility fallback*). Apps do not need to update every library first.

**Landing.** The reference implementation lands as a stack of pull requests:

1. the record format and the C++ writer;
2. structural equality of the readable classes;
3. View props, the lazy readers and the custom writer contract;
4. the transform fast path;
5. Text, Image and ScrollView props;
6. codegen;
7. animation records and commit replay;
8. Native Animated records;
9. the flat record store;
10. frame slots and reused JNI buffers.

## Drawbacks

- **Two encodings stay.** The map path remains for the fallback and the debug check. Generated code has both `getDiffProps` and `getBinaryDiffProps`.
- **Descriptors on both sides.** C++ and Java hold the same struct layouts. Codegen generates both. Hand-written components must keep theirs in sync.
- **Setter order changes.** Setters run in diff order instead of `HashMap` order. A manager that depends on the old order could behave differently.
- **Equality changes.** The readable classes now compare by content across implementations.
- **Unstable APIs.** The custom reader and writer APIs and `AnimationFrame` are marked unstable.
- **Public API changes** - `updateState` gets a sentinel props map on the binary path, not the decoded props.

## Alternatives

- **Reuse MapBuffer as the props protocol.** MapBuffer keys are `uint16_t` constants agreed at build time, and it keeps them sorted for random access. Our records are consumed once, in order. MapBuffer also cannot hold string keys, null values or mixed-type arrays, which Mixed props need. `MapBufferBuilder::build()` also crosses JNI as one object per map.
- **Mixed through the existing map, per prop.** The transaction carries an object array next to the int buffer. A Mixed value could still go there as a `ReadableNativeMap`, with a record pointing to it. This keeps one JNI object per Mixed value, and it keeps folly on the Java boundary.
- **Transform as a C++ matrix or C++ decomposition.** See *Transforms*. A matrix goes stale on layout changes. A decomposition covers only canonical shapes and only Android.
- **Tagged field-id structs with eager maps.** This was the first implementation. It keeps a tag per field and builds a `JavaOnlyMap` per struct. The codec benchmark favors compact structs with lazy maps. It is removed, and tag 9 stays unused.
- **Optimize the map path** (pooling, lazier maps): doesn't really address the core problem of many small allocations and many JNI calls, and is a lot of work for a small gain
- **Introduce a fast path for animated props**: this is something that reanimated already has for non-layout props, but it is not a general solution, and increases the scope of RN update flows
- **Do nothing**: every animation library keeps reimplementing an unsupported fast path against internal APIs.

## How we teach this

Component authors who use codegen: nothing changes. Regenerating picks up the binary path. One rule is new: props read during state updates belong in view fields that the setters maintain.

Library authors with their own managers or C++ Props get a contract document next to the code. It covers opting in, the reader API, Raw sections, lifetimes and state updates.

Core contributors get the protocol description: record layouts, the id space and the fallback rules.

## Open questions

### The end state of the map path

The map path now stays as a fallback. Options:

1. **Keep it indefinitely.** Unported components and managers keep working. Two encodings stay in the codebase.
2. **Deprecate it for generated components.** Once codegen output is widespread, warn when a generated component falls back. Keep it for hand-written props.
3. **Remove it.** Every core component, Expo and the libraries with checked-in generated Java must move first.

### Remaining core components

TextInput and the other hand-written core props still use the map path. Each needs its own writer and Java reader.

### Mount scheduling on text-heavy screens

The OPPO mount regression comes from scheduling, not from extra work. Options:

1. Hold part of the preallocation until just before the final mount. An earlier experiment did this. It sped up the final mount but not the time to content.
2. Ask the scheduler to keep the UI thread on the fast cluster during the final mount.
3. Accept it, since cheap-layout screens mount faster.

### Other platforms

The protocol is plain ints and could serve other platforms. This RFC covers only Android.
