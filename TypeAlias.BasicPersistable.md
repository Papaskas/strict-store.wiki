[strict-store](../wiki/globals) / BasicPersistable

# Type Alias: BasicPersistable

> **BasicPersistable** = `string` \| `null` \| \{[`key`: `string`]: [`Persistable`](../wiki/TypeAlias.Persistable); \} \| [`Persistable`](../wiki/TypeAlias.Persistable)[] \| `number` \| `boolean`

Defined in: [types.ts:48](https://github.com/Papaskas/strict-store/blob/c14fb4551ac46b3a225ef0813445f924f4808a91/src/types.ts#L48)

Covers all standard JavaScript primitive types and their serializable containers.

- `string`: Any string value.
- `number`: Any finite number.
- `boolean`: `true` or `false`.
- `null`: The `null` value.
- `Persistable[]`: Arrays containing serializable values.
- `{ [key: string]: Persistable }`: Plain objects with string keys and serializable values.

## Remarks

Functions, `undefined`, and symbols are **not** allowed.
