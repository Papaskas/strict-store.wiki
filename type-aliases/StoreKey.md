[**strict-store v4.0.0**](../README.md)

***

[strict-store](../globals.md) / StoreKey

# Type Alias: StoreKey\<T\>

> **StoreKey**\<`T`\> = `object`

Defined in: [types.ts:67](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/types.ts#L67)

Defines a type-safe storage name structure for `StrictStore` operations.

## Param

Namespace prefix to prevent name collisions between modules

## Param

Name of the storage entry

## Param

Unique identifier within the ns

## Param

Acceptable types for key

## Type Parameters

### T

`T` *extends* [`Persistable`](Persistable.md)

Concrete serializable type for this storage entry

## Properties

### \_\_type

> `readonly` **\_\_type**: `T`

Defined in: [types.ts:71](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/types.ts#L71)

***

### name

> `readonly` **name**: `string`

Defined in: [types.ts:69](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/types.ts#L69)

***

### ns

> `readonly` **ns**: `string`

Defined in: [types.ts:68](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/types.ts#L68)

***

### storeType

> `readonly` **storeType**: [`StoreType`](StoreType.md)

Defined in: [types.ts:70](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/types.ts#L70)
