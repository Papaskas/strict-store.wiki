[**strict-store v4.0.0**](../README.md)

***

[strict-store](../globals.md) / ExtendedPersistable

# Type Alias: ExtendedPersistable

> **ExtendedPersistable** = `Set`\<[`Persistable`](Persistable.md)\> \| `Map`\<[`Persistable`](Persistable.md), [`Persistable`](Persistable.md)\> \| `bigint` \| `TypedArray`

Defined in: [types.ts:27](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/types.ts#L27)

Extends the set of storable values to include certain advanced JavaScript types.

- `Set<Persistable>`: A Set containing only serializable values.
- `Map<Persistable, Persistable>`: A Map with serializable keys and values.
- `bigint`: Arbitrary-precision integers.
- `TypedArray`: Any of the standard JavaScript typed arrays (e.g., Int8Array, Float32Array, etc.).

## Remarks

These types are internally serialized and deserialized by StrictStore to ensure compatibility with web storage.
