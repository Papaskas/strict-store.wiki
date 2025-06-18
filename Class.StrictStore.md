[strict-store](../wiki/globals) / StrictStore

# Class: StrictStore

Defined in: [strict-store.ts:18](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L18)

A type-safe wrapper around localStorage and sessionStorage

## Example

```typescript
const themeKey = createKey<'light', 'dark'>('app', 'theme');

StrictStore.save(themeKey, 'dark'); // Only the literal type is allowed
const theme: 'light' | 'dark' | null = StrictStore.get(themeKey); // Return the literal type
```

## Methods

### clear()

> `static` **clear**(`ns?`): `void`

Defined in: [strict-store.ts:509](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L509)

Clears all **strict-store managed** items from localStorage and sessionStorage.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ns?` | `string`[] | Namespace prefix to clear (e.g., 'user' will remove 'user:settings', 'user:data' etc.) |

#### Returns

`void`

#### Example

```ts
StrictStore.clear(); // Remove only strict-store keys
StrictStore.clear(['auth']); // Removes all strict-store 'auth:*' keys
```

#### Remarks

it only works in StrictStore

***

### entries()

> `static` **entries**(`ns?`): `object`[]

Defined in: [strict-store.ts:108](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L108)

Retrieves all stored key-value pairs from both localStorage and sessionStorage that belong to strictStore.
If a namespace is provided, only keys with the 'strict-store/[ns]:' prefix are included.
Otherwise, all keys with the 'strict-store/' prefix are returned.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ns?` | `string`[] | (optional) Namespace to filter keys (e.g., 'user' will return all 'user:*' keys) |

#### Returns

`object`[]

An array of objects, each containing the storage key and its parsed value.

#### Example

```ts
// Get all items stored by strictStore
const allItems = strictStore.entries();

// Get only items for the 'user' namespace
const userItems = strictStore.entries('user');

userItems.forEach(({ key, value }) => {
  console.log(key, value);
});
```

#### Remarks

- Scans both localStorage and sessionStorage.
- Only includes keys managed by strictStore (those starting with 'strict-store/').

***

### forEach()

> `static` **forEach**(`callback`, `ns?`): `void`

Defined in: [strict-store.ts:268](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L268)

Iterates over all strictStore-managed key-value pairs and executes a callback for each.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `callback` | (`key`, `value`) => `void` | Function to execute for each key-value pair. Receives (key: Key<Persistable>, value: Persistable, storageType: 'local' | 'session') |
| `ns?` | `string`[] | Optional namespace to filter keys. |

#### Returns

`void`

#### Example

```ts
strictStore.forEach((key, value, storageType) => {
  console.log(key, value, storageType);
}, ["namespace1", "namespace2"]);
```

***

### get()

> `static` **get**\<`T`\>(`key`): `null` \| `T`

Defined in: [strict-store.ts:49](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L49)

Retrieves a value from storage.

#### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` *extends* [`Persistable`](../wiki/TypeAlias.Persistable) | Type of the stored value (inferred from StoreKey) |

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | [`StoreKey`](../wiki/TypeAlias.StoreKey)\<`T`\> | StoreKey object containing ns, name and default value |

#### Returns

`null` \| `T`

The stored value that provides:
- Automatic JSON serialization/deserialization
- Namespace support to prevent name collisions
- Strict typing for all operations

#### Example

```ts
const themeKey = createKey<'light', 'dark'>(
 'app',
 'theme',
);

const theme: 'light' | 'dark' | null = strictStore.get(themeKey);
```

#### Remarks

- Automatically handles JSON parsing

***

### has()

#### Call Signature

> `static` **has**(`key`): `boolean`

Defined in: [strict-store.ts:426](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L426)

Checks if a name exists in storage.

##### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | [`StoreKey`](../wiki/TypeAlias.StoreKey)\<[`Persistable`](../wiki/TypeAlias.Persistable)\> | StoreKey object containing ns and name identifier |

##### Returns

`boolean`

`true` if the name exists, `false` otherwise

##### Example

```ts
const themeKey = createKey<'light', 'dark'>(
 'app',
 'theme',
);

const exists: boolean = strictStore.has(themeKey);
const exists: boolean[] = strictStore.has([themeKey, anotherKey]);
```

##### Remarks

- If the value is null, it returns false

#### Call Signature

> `static` **has**(`key`): `boolean`[]

Defined in: [strict-store.ts:427](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L427)

Checks if a name exists in storage.

##### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | [`StoreKey`](../wiki/TypeAlias.StoreKey)\<[`Persistable`](../wiki/TypeAlias.Persistable)\>[] | StoreKey object containing ns and name identifier |

##### Returns

`boolean`[]

`true` if the name exists, `false` otherwise

##### Example

```ts
const themeKey = createKey<'light', 'dark'>(
 'app',
 'theme',
);

const exists: boolean = strictStore.has(themeKey);
const exists: boolean[] = strictStore.has([themeKey, anotherKey]);
```

##### Remarks

- If the value is null, it returns false

***

### keys()

> `static` **keys**(`ns?`): [`StoreKey`](../wiki/TypeAlias.StoreKey)\<[`Persistable`](../wiki/TypeAlias.Persistable)\>[]

Defined in: [strict-store.ts:488](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L488)

Returns all StoreKey objects managed by strictStore, optionally filtered by namespaces.
Scans both localStorage and sessionStorage for keys with the 'strict-store/' prefix.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ns?` | `string`[] | (optional) Array of namespaces to filter keys (e.g., ['user', 'settings']). If omitted, returns keys from all namespaces. |

#### Returns

[`StoreKey`](../wiki/TypeAlias.StoreKey)\<[`Persistable`](../wiki/TypeAlias.Persistable)\>[]

Array of StoreKey objects for all stored items matching the filter.

#### Example

```ts
// Get all keys managed by strictStore:
const allKeys = StrictStore.keys();

// Get only keys for the 'user' namespace:
const userKeys = StrictStore.keys(['user']);

userKeys.forEach(key => {
  console.log(key.ns, key.name, key.storeType);
});
```

#### Remarks

- Only includes keys managed by strictStore (those starting with 'strict-store/').
- The returned StoreKey objects include ns, name, storeType, and __type.

***

### merge()

> `static` **merge**\<`T`\>(`key`, `partial`): `void`

Defined in: [strict-store.ts:228](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L228)

Merges a partial value into an existing object stored under the specified key.

**Lodash is used under the hood. For all the features of merge, see the Lodash documentation.**

#### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` *extends* `Record`\<`string`, [`Persistable`](../wiki/TypeAlias.Persistable)\> | Type of the stored value (must be an object) |

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | [`StoreKey`](../wiki/TypeAlias.StoreKey)\<`T`\> | StoreKey object identifying the item to merge into |
| `partial` | `DeepPartial`\<`T`\> | Partial object to merge |

#### Returns

`void`

#### Example

```ts
type User = {
 name: string;
 age: number;
}
const userKey = createKey<User>('app', 'user');

strictStore.merge(userKey, { name: 'Alex' });
```

***

### onChange()

> `static` **onChange**(`callback`, `target?`): () => `void`

Defined in: [strict-store.ts:310](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L310)

Subscribes to changes of strictStore-managed keys in localStorage/sessionStorage.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `callback` | (`key`, `newValue`, `oldValue`) => `void` | Function to call when a value changes. Receives (key: StoreKey<Persistable>, newValue: Persistable, oldValue: Persistable, storageType: 'local' | 'session') |
| `target?` | `string`[] \| [`StoreKey`](../wiki/TypeAlias.StoreKey)\<[`Persistable`](../wiki/TypeAlias.Persistable)\>[] | (optional) Array of StoreKeys или array of namespaces (string[]) to filter the observed changes. If omitted, all strict-store keys are obeyed. |

#### Returns

Unsubscribe function.

> (): `void`

##### Returns

`void`

#### Example

```ts
// Listen to all changes in the 'user' namespace:
const unsubscribe = StrictStore.onChange((key, newValue, oldValue) => {
  console.log(key, newValue, oldValue);
}, ['user']);

// Listen only to specific keys:
const userKey = createKey<{name: string}>('user', 'profile');
const settingsKey = createKey<{theme: string}>('user', 'settings');

StrictStore.onChange(
  (key, newValue, oldValue) => { ... },
  [userKey, settingsKey]
);

// Later, to stop listening:
unsubscribe();
```

#### See

https://developer.mozilla.org/en-US/docs/Web/API/Window/storage_event

***

### pick()

> `static` **pick**\<`K`\>(`keys`): \{ \[I in string \| number \| symbol\]: K\[I\<I\>\] extends StoreKey\<T\> ? null \| T : never \}

Defined in: [strict-store.ts:74](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L74)

Retrieves values from storage for a tuple of keys, preserving the type for each key.

#### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `K` *extends* readonly [`StoreKey`](../wiki/TypeAlias.StoreKey)\<[`Persistable`](../wiki/TypeAlias.Persistable)\>[] | A tuple of StoreKey objects with different value types |

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `keys` | `K` | A tuple of StoreKey objects |

#### Returns

\{ \[I in string \| number \| symbol\]: K\[I\<I\>\] extends StoreKey\<T\> ? null \| T : never \}

A tuple of values (or null), corresponding to each key

#### Example

```ts
const themeKey = createKey<'light' | 'dark'>('app', 'theme');
const langKey = createKey<'en' | 'ru'>('app', 'lang');

const [theme, lang] = strictStore.pick([themeKey, langKey]);
```

***

### remove()

> `static` **remove**(`keys`): `void`

Defined in: [strict-store.ts:398](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L398)

Removes a name-value pair from storage.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `keys` | [`StoreKey`](../wiki/TypeAlias.StoreKey)\<[`Persistable`](../wiki/TypeAlias.Persistable)\>[] | StoreKey object identifying item to remove |

#### Returns

`void`

#### Example

```ts
const themeKey = createKey<'light', 'dark'>(
 'app',
 'theme',
);

strictStore.remove(themeKey);
strictStore.remove([themeKey, ...]);
```

#### Remarks

- Silent if name doesn't exist
- Namespace-aware operation

***

### save()

> `static` **save**\<`T`\>(`key`, `value`): `void`

Defined in: [strict-store.ts:171](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L171)

Saves a value to storage with automatic serialization.

#### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` *extends* [`StoreKey`](../wiki/TypeAlias.StoreKey)\<[`Persistable`](../wiki/TypeAlias.Persistable)\> | Type of the stored value (inferred from StoreKey) |

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `T` | StoreKey object containing ns and name |
| `value` | `T`\[`"__type"`\] | Value to store (will be JSON.stringified) |

#### Returns

`void`

#### Example

```ts
const themeKey = createKey<'light', 'dark'>(
 'app',
 'theme',
);

// Only the literal type is allowed
strictStore.save(themeKey, 'dark');
```

***

### saveBatch()

> `static` **saveBatch**\<`Pairs`\>(`entries`): `void`

Defined in: [strict-store.ts:191](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L191)

Saves multiple key-value pairs to storage with automatic serialization.

#### Type Parameters

| Type Parameter |
| ------ |
| `Pairs` *extends* readonly \[[`StoreKey`](../wiki/TypeAlias.StoreKey)\<[`Persistable`](../wiki/TypeAlias.Persistable)\>, [`Persistable`](../wiki/TypeAlias.Persistable)\][] |

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `entries` | `Pairs` & \{ \[K in string \| number \| symbol\]: Pairs\[K\<K\>\] extends \[Key, unknown\] ? Key extends StoreKey\<T\> ? \[Key\<Key\>, T\] : never : never \} | Array of [StoreKey, value] tuples |

#### Returns

`void`

#### Example

```ts
StrictStore.saveBatch([
  [themeKey, 'dark'],
  [langKey, 'en'],
]);
```

***

### size()

> `static` **size**(`ns?`): `number`

Defined in: [strict-store.ts:460](https://github.com/Papaskas/strict-store/blob/fdf86d197f950daec63bde328bc677e33167389e/src/strict-store.ts#L460)

Gets the total number of items in localStorage + sessionStorage, but **only from strict-store**.
If ns is provided, counts only items from the specified namespaces.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ns?` | `string`[] | (optional) Array of namespaces to filter by |

#### Returns

`number`

Count of all items from strict-store or from the specified namespaces

#### Example

```ts
if (StrictStore.size() > 100) {
  StrictStore.clear();
}

if (StrictStore.size(['user', 'settings']) > 10) {
  StrictStore.clear(['user', 'settings']);
}
```
