[**strict-store v4.0.0**](../README.md)

***

[strict-store](../globals.md) / createKey

# Function: createKey()

> **createKey**\<`T`\>(`ns`, `name`, `storeType`): [`StoreKey`](../type-aliases/StoreKey.md)\<`T`\>

Defined in: [strict-store.ts:509](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L509)

Creates a type-safe store name object for use with strictStore.

## Type Parameters

### T

`T` *extends* [`Persistable`](../type-aliases/Persistable.md)

Type of the stored value, must extend `Persistable`

## Parameters

### ns

`string`

Namespace to prevent name collisions (e.g., 'app', 'user')

### name

`string`

Unique identifier within the ns

### storeType

[`StoreType`](../type-aliases/StoreType.md) = `'local'`

Determines which Web Storage API to use:
                 - 'local': Uses `localStorage`
                 - 'session': Uses `sessionStorage`

## Returns

[`StoreKey`](../type-aliases/StoreKey.md)\<`T`\>

A frozen `StoreKey<T>` object with strict type information

## Remarks

- The returned object is frozen with `as const` for type safety
- Namespace and name are combined to form the final storage name (e.g., 'app:counter')

## See

[StrictStore](../classes/StrictStore.md) for usage examples with storage methods
