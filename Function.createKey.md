[strict-store](../wiki/globals) / createKey

# Function: createKey()

> **createKey**\<`T`\>(`ns`, `name`, `storeType`): [`StoreKey`](../wiki/TypeAlias.StoreKey)\<`T`\>

Defined in: [strict-store.ts:539](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L539)

Creates a type-safe store name object for use with strictStore.

## Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` *extends* [`Persistable`](../wiki/TypeAlias.Persistable) | Type of the stored value, must extend `Persistable` |

## Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `ns` | `string` | `undefined` | Namespace to prevent name collisions (e.g., 'app', 'user') |
| `name` | `string` | `undefined` | Unique identifier within the ns |
| `storeType` | [`StoreType`](../wiki/TypeAlias.StoreType) | `'local'` | Determines which Web Storage API to use: - 'local': Uses `localStorage` - 'session': Uses `sessionStorage` |

## Returns

[`StoreKey`](../wiki/TypeAlias.StoreKey)\<`T`\>

A frozen `StoreKey<T>` object with strict type information

## Remarks

- The returned object is frozen with `as const` for type safety
- Namespace and name are combined to form the final storage name (e.g., 'app:counter')

## See

[StrictStore](../wiki/Class.StrictStore) for usage examples with storage methods
