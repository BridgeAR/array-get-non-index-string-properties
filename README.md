# Array.getNonIndexStringProperties()

## Champions / Authors

* **Ruben Bridgewater** – Datadog, Node.js TSC
* **Jordan Harband** - HeroDevs, TC39 delegate

## Motivation

JavaScript Arrays can store *own* enumerable string‑named properties that are **not** numeric indices. Extracting those property names today typically falls back to verbose index‑detection filters on **`Object.keys`**:

```js
Object.keys(arr) // Enumerable properties only
  .filter(key => !(/^0|([1-9]\d*)$/.test(key) && +key < 2 ** 32 - 1));
```

`Array.getNonIndexStringProperties` standardizes this common task, returning an array of enumerable, non‑index string keys in the same order as `Object.keys` while removing hand‑rolled index checks.

This should be much much faster overall and easier to follow in code. It is needed in all cases where correctness is important.

## Prior Art & Alternatives

* Python’s `list.__dict__` exposes non‑index attributes but only those that are publicly accessible.
* A draft that returned both enumerable and non‑enumerable keys was considered, while this should keep it simple and allow to add an option as future addition, if needed.

## Proposed API

```ts
declare namespace Array {
  /**
   * Return an array of the target’s **enumerable** own property names that are
   * strings and **not array indices**.
   */
  function getNonIndexStringProperties(target: any): string[];
}
```

* **`target`** – Converted to an object via `ToObject`.
* **Result** – An array containing the target’s own keys that:
  * are of type **string**;
  * are **enumerable** (`[[Enumerable]]` is *true*);
  * are **not** array indices (`IsArrayIndex` is *false*);

## Illustrative Examples

```js
const a = [1, 2, 3];
a.description = "coords";
Object.defineProperty(a, "secret", {
  value: true,
  enumerable: false,
});
a[5] = 42;

Array.getNonIndexStringProperties(a);
// ["description"] ("secret" is non‑enumerable)

Array.getNonIndexStringProperties({ foo: 1, bar: 2 });
// ["foo", "bar"] (works on any object)
```

## Polyfill (Spec‑Compliant)

```js
Array.getNonIndexStringProperties = function getNonIndexStringProperties (target) {
  function isArrayIndex(key) {
    return /^0|([1-9]\d*)$/.test(key) && +key < 2 ** 32 - 1;
  }
  const o = Object(target);
  const keys = [];
  for (const key of Object.keys(o)) { // enumerable names only
    if (isArrayIndex(key)) continue;
    keys.push(key);
  }
  return keys;
};
```

## Draft Specification Text

### New abstract operation

**`EnumerableNonIndexStringKeys ( O )`**

1. Assert: *O* is an Object.
2. Let *keys* be an empty list.
3. For each element *key* of ? `O.[[OwnPropertyKeys]]()` in list order, do
   1. If *key* is a Symbol, *continue*.
   2. If **IsArrayIndex(*****key*****)** is *true*, *continue*.
   3. Let *desc* be ? `O.[[GetOwnProperty]](k)`.
   4. If *desc*.\[\[Enumerable]] is *false*, *continue*.
   5. Append *key* to *keys*.
4. Return CreateArrayFromList(*keys*).

### New built‑in function

> **Array.getNonIndexStringProperties ( target )**
>
> 1. Let *O* be ? `ToObject(target)`.
> 2. Let *result* be **EnumerableNonIndexStringKeys**(*O*).
> 3. Return *result*.

## Placement Rationale

Locating the function on **`Array`** rather than `Object` avoids ambiguity around what constitutes an *array index*. For background, see the discussion in [tc39/proposal‑object‑property‑count#5](https://github.com/tc39/proposal-object-property-count/issues/5).

## Naming

The name is quite long, while it clearly reflects the intention. It should not matter to find an alternative, if that is deemed better, as long as the semantics stay the same.

## Future Work

A follow‑up proposal could introduce an **options object** to relax the current enumerable‑only default:

```ts
Array.getNonIndexStringProperties(target, {
  enumerable: false | true | 'all', // default false (only enumerable)
});
```

* **`enumerable`**
  * `false` (default) – include *enumerable* own string keys only.
  * `true` – include *non‑enumerable* own string keys only.
  * `'all'` – include *both* enumerable and non‑enumerable own string keys.

Another addition could special handle the `length` property. This might be important for array-like objects with an enumerable length property.
