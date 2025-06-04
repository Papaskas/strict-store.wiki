[strict-store](../wiki/globals) / ExtendedPersistable

# Type Alias: ExtendedPersistable

> **ExtendedPersistable** = `Set`\<[`Persistable`](../wiki/TypeAlias.Persistable)\> \| `Map`\<[`Persistable`](../wiki/TypeAlias.Persistable), [`Persistable`](../wiki/TypeAlias.Persistable)\> \| `bigint` \| `TypedArray`

Defined in: [types.ts:27](https://github.com/Papaskas/strict-store/blob/c14fb4551ac46b3a225ef0813445f924f4808a91/src/types.ts#L27)

Extends the set of storable values to include certain advanced JavaScript types.

- `Set<Persistable>`: A Set containing only serializable values.
- `Map<Persistable, Persistable>`: A Map with serializable keys and values.
- `bigint`: Arbitrary-precision integers.
- `TypedArray`: Any of the standard JavaScript typed arrays (e.g., Int8Array, Float32Array, etc.).

## Remarks

These types are internally serialized and deserialized by StrictStore to ensure compatibility with web storage.
