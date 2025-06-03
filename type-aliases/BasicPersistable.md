[**strict-store v4.0.0**](../README.md)

***

[strict-store](../globals.md) / BasicPersistable

# Type Alias: BasicPersistable

> **BasicPersistable** = `string` \| `null` \| \{[`key`: `string`]: [`Persistable`](Persistable.md); \} \| [`Persistable`](Persistable.md)[] \| `number` \| `boolean`

Defined in: [types.ts:48](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/types.ts#L48)

Covers all standard JavaScript primitive types and their serializable containers.

- `string`: Any string value.
- `number`: Any finite number.
- `boolean`: `true` or `false`.
- `null`: The `null` value.
- `Persistable[]`: Arrays containing serializable values.
- `{ [key: string]: Persistable }`: Plain objects with string keys and serializable values.

## Remarks

Functions, `undefined`, and symbols are **not** allowed.
