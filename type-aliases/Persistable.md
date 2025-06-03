[**strict-store v4.0.0**](../README.md)

***

[strict-store](../globals.md) / Persistable

# Type Alias: Persistable

> **Persistable** = [`BasicPersistable`](BasicPersistable.md) \| [`ExtendedPersistable`](ExtendedPersistable.md)

Defined in: [types.ts:10](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/types.ts#L10)

Represents all value types that can be safely stored in StrictStore.
This includes both primitive JavaScript values and a set of supported complex types.
Any value passed to the store must conform to this type.
