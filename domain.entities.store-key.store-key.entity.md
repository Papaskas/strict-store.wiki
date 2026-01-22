[strict-store](../wiki/modules) / domain/entities/store-key/store-key.entity

# domain/entities/store-key/store-key.entity

## Type Aliases

### StoreKey

> **StoreKey**\<`T`\> = `object` & `TypeMarker`\<`T`\>

Defined in: [domain/entities/store-key/store-key.entity.ts:34](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/domain/entities/store-key/store-key.entity.ts#L34)

Represents a typed identifier for a value stored in `StrictStore`.

`StoreKey` defines **what** is stored and **under which logical name**,
while also binding the key to the exact value type at compile time.
This prevents using the same key with incompatible value shapes.

The key itself contains only naming and persistence metadata.
Type information is carried purely by the type system.

#### Type declaration

##### name

> `readonly` **name**: `string`

##### ns

> `readonly` **ns**: `string`

##### persistenceType

> `readonly` **persistenceType**: [`PersistenceType`](../wiki/domain.entities.core.persistence-type.entity#persistencetype)

#### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` *extends* [`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable) | Value type associated with this key |

#### Example

```ts
const settingsKey: StoreKey<Settings> = {
  ns: 'user',
  name: 'settings',
  persistenceType: 'local',
};

// ✅ correct: value matches key type
StrictStore.save(settingsKey, { theme: 'dark' });

// ❌ compile-time error: incompatible value type
StrictStore.save(settingsKey, 'dark');
```
