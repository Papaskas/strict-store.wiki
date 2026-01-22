[strict-store](../wiki/modules) / domain/entities/store-key/store-key.factory

# domain/entities/store-key/store-key.factory

## Functions

### storeKeyFactory()

> **storeKeyFactory**\<`T`\>(`ns`, `name`, `persistenceType`): [`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<`T`\>

Defined in: [domain/entities/store-key/store-key.factory.ts:23](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/domain/entities/store-key/store-key.factory.ts#L23)

Creates a type-safe store name object for use with StrictStore.

#### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` *extends* [`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable) | Type of the stored value, must extend `Persistable` |

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `ns` | `string` | `undefined` | Namespace to prevent name collisions (e.g., 'app', 'user') |
| `name` | `string` | `undefined` | Unique identifier within the ns |
| `persistenceType` | [`PersistenceType`](../wiki/domain.entities.core.persistence-type.entity#persistencetype) | `'local'` | Determines which Web Storage API to use: - 'local': Uses `localStorage` - 'session': Uses `sessionStorage` |

#### Returns

[`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<`T`\>

#### Example

```ts
const countKey = createKey<number>('stats', 'count');
```

#### See

StrictStore for usage examples with storage methods
