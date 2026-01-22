[strict-store](../wiki/modules) / services/strict-store.service

# services/strict-store.service

## Classes

### StrictStoreService

Defined in: [services/strict-store.service.ts:31](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L31)

A typed persistence layer built on top of Web Storage.

StrictStore treats storage keys as explicit contracts:
each key defines its namespace, persistence scope, and value type.

The service provides structured access, controlled mutation,
and observable change events, while hiding raw storage APIs
and serialization details from application code.

#### Constructors

##### Constructor

> **new StrictStoreService**(`storagePort`, `serializerPort`, `mergePort`, `eventPort`): [`StrictStoreService`](../wiki/#strictstoreservice)

Defined in: [services/strict-store.service.ts:32](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L32)

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `storagePort` | `StorageResolverPort` |
| `serializerPort` | `SerializerPort` |
| `mergePort` | `MergePort` |
| `eventPort` | `EventPort` |

###### Returns

[`StrictStoreService`](../wiki/#strictstoreservice)

#### Methods

##### clear()

> **clear**(`ns?`): [`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<[`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable)\>[]

Defined in: [services/strict-store.service.ts:342](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L342)

Remove all entries managed by StrictStore.

Optionally restrict removal to specific namespaces.
Returns the list of removed keys.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ns?` | `string`[] |

###### Returns

[`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<[`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable)\>[]

##### delete()

###### Call Signature

> **delete**(`key`): `boolean`

Defined in: [services/strict-store.service.ts:239](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L239)

Remove an entry by key.

Returns `true` if the entry existed, otherwise `false`.
Supports a single key or a list of keys.

Publishes a change event (`newValue: null`) when an entry existed.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `key` | [`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<[`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable)\> |

###### Returns

`boolean`

###### Call Signature

> **delete**(`keys`): `boolean`[]

Defined in: [services/strict-store.service.ts:240](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L240)

Remove an entry by key.

Returns `true` if the entry existed, otherwise `false`.
Supports a single key or a list of keys.

Publishes a change event (`newValue: null`) when an entry existed.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `keys` | [`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<[`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable)\>[] |

###### Returns

`boolean`[]

##### entries()

> **entries**(`ns?`): `object`[]

Defined in: [services/strict-store.service.ts:275](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L275)

List all entries managed by StrictStore.

Entries are discovered by scanning storage at runtime.
Returned keys are not associated with their original value types.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ns?` | `string`[] |

###### Returns

`object`[]

##### forEach()

> **forEach**(`callback`, `ns?`): `void`

Defined in: [services/strict-store.service.ts:160](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L160)

Iterate over entries managed by StrictStore.

Executes `callback` for each `{ key, value }` pair returned by [entries](../wiki/#entries).
Optionally restrict iteration to specific namespaces.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `callback` | (`key`, `value`, `index`, `array`) => `void` |
| `ns?` | `string`[] |

###### Returns

`void`

##### get()

> **get**\<`T`\>(`key`): `null` \| `T`

Defined in: [services/strict-store.service.ts:47](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L47)

Read a value by key.

The return type is inferred from the provided StoreKey.
Returns `null` if the entry does not exist.

###### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* [`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable) |

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `key` | [`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<`T`\> |

###### Returns

`null` \| `T`

##### has()

###### Call Signature

> **has**(`key`): `boolean`

Defined in: [services/strict-store.service.ts:221](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L221)

Check whether an entry exists for a key.

Returns `false` when the entry is missing or stored value is `null`.
Supports a single key or a list of keys.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `key` | [`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<[`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable)\> |

###### Returns

`boolean`

###### Call Signature

> **has**(`keys`): `boolean`[]

Defined in: [services/strict-store.service.ts:222](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L222)

Check whether an entry exists for a key.

Returns `false` when the entry is missing or stored value is `null`.
Supports a single key or a list of keys.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `keys` | [`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<[`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable)\>[] |

###### Returns

`boolean`[]

##### keys()

> **keys**(`ns?`): [`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<[`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable)\>[]

Defined in: [services/strict-store.service.ts:330](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L330)

List all StoreKeys managed by StrictStore.

Keys are discovered dynamically, so their original
generic value types are not known at compile time.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ns?` | `string`[] |

###### Returns

[`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<[`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable)\>[]

##### merge()

> **merge**\<`T`\>(`key`, `partial`): `null` \| `T`

Defined in: [services/strict-store.service.ts:137](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L137)

Merge a partial value into an existing stored object.

Throws if the entry does not exist or if the current value
is not a plain object.

###### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* [`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable) |

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `key` | [`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<`T`\> |
| `partial` | `PartialDeep`\<`T`\> |

###### Returns

`null` \| `T`

###### Example

```ts
StrictStore.save(userKey, { name: 'Tom', age: 42 });
StrictStore.merge(userKey, { name: 'Alex' });
```

###### Remarks

- Merge behavior is based on [lodash.merge](https://lodash.com/docs/#merge).
- Arrays are replaced entirely, not merged by index.

##### onChange()

> **onChange**(`callback`, `target`, `options`): `Unsubscribe`

Defined in: [services/strict-store.service.ts:194](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L194)

Subscribe to changes of a specific StoreKey.

Emits deserialized values along with a timestamp.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `callback` | (`msg`) => `void` |
| `target` | [`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<[`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable)\> |
| `options` | `AddEventListenerOptions` |

###### Returns

`Unsubscribe`

###### Example

```ts
const unsubscribe = StrictStore.onChange(
  ({ newValue, oldValue }) => { ... },
  themeKey
);
```

###### Remarks

Events are transported via [BroadcastChannel](https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel)
and mirrored locally via localEmitter.

##### pick()

> **pick**\<`K`\>(`keys`): `PickResult`\<`K`\>

Defined in: [services/strict-store.service.ts:68](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L68)

Read multiple values for a tuple of keys.

Preserves positional typing: each returned value
corresponds to the value type of its key.

###### Type Parameters

| Type Parameter |
| ------ |
| `K` *extends* [`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<[`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable)\>[] |

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `keys` | `K` |

###### Returns

`PickResult`\<`K`\>

###### Example

```ts
const [count, lang] = StrictStore.pick([countKey, langKey]);
// count: number | null
// lang: 'en' | 'ru' | null

@public
```

##### save()

> **save**\<`T`\>(`key`, `value`): `void`

Defined in: [services/strict-store.service.ts:85](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L85)

Write a value by key.

The value type is enforced by the key definition.
Passing `null` removes the entry.

A change event is published if the serialized value changes.

###### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* [`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<[`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable)\> |

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `key` | `T` |
| `value` | `T`\[*typeof* `typeMarkerSymbol`\] |

###### Returns

`void`

##### saveBatch()

> **saveBatch**\<`Pairs`\>(`entries`): `void`

Defined in: [services/strict-store.service.ts:115](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L115)

Write multiple key/value pairs in a single operation.

Each value is type-checked against its corresponding key.

###### Type Parameters

| Type Parameter |
| ------ |
| `Pairs` *extends* \[[`StoreKey`](../wiki/domain.entities.store-key.store-key.entity#storekey)\<[`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable)\>, [`Persistable`](../wiki/domain.entities.core.persistable.entity#persistable)\][] |

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `entries` | `BatchEntries`\<`Pairs`\> |

###### Returns

`void`

##### size()

> **size**(`ns?`): `number`

Defined in: [services/strict-store.service.ts:318](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/services/strict-store.service.ts#L318)

Count entries managed by StrictStore.

Counts only StrictStore-managed keys in both `localStorage` and `sessionStorage`.
Optionally restrict the count to specific namespaces.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ns?` | `string`[] |

###### Returns

`number`
