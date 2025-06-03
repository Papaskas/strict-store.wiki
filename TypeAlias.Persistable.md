[strict-store](../wiki/globals) / Persistable

# Type Alias: Persistable

> **Persistable** = [`BasicPersistable`](../wiki/TypeAlias.BasicPersistable) \| [`ExtendedPersistable`](../wiki/TypeAlias.ExtendedPersistable)

Defined in: [types.ts:10](https://github.com/Papaskas/strict-store/blob/fb27eb46b13307a9512249d446c55a9481b989c0/src/types.ts#L10)

Represents all value types that can be safely stored in StrictStore.
This includes both primitive JavaScript values and a set of supported complex types.
Any value passed to the store must conform to this type.
