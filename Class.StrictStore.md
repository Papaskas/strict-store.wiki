[strict-store](../wiki/globals) / StrictStore

# Class: StrictStore

Defined in: [strict-store.ts:26](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L26)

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

Defined in: [strict-store.ts:482](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L482)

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

Defined in: [strict-store.ts:117](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L117)

Retrieves all stored key-value pairs from both localStorage and sessionStorage that belong to StrictStore.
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
// Get all items stored by StrictStore
const allItems = StrictStore.entries();

// Get only items for the 'user' namespace
const userItems = StrictStore.entries('user');

userItems.forEach(({ key, value }) => {
  console.log(key, value);
});
```

#### Remarks

- Scans both localStorage and sessionStorage.
- Only includes keys managed by StrictStore (those starting with 'strict-store/').

***

### forEach()

> `static` **forEach**(`callback`, `ns?`): `void`

Defined in: [strict-store.ts:275](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L275)

Iterates over all StrictStore-managed key-value pairs and executes a callback for each.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `callback` | (`key`, `value`) => `void` | Function to execute for each key-value pair. Receives (key, value) |
| `ns?` | `string`[] | Optional namespace to filter keys. |

#### Returns

`void`

#### Example

```ts
StrictStore.forEach((key, value) => {
  console.log(key, value, storageType);
}, ['namespace1', 'namespace2']);
```

***

### get()

> `static` **get**\<`T`\>(`key`): `null` \| `T`

Defined in: [strict-store.ts:56](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L56)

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

const theme: 'light' | 'dark' | null = StrictStore.get(themeKey);
```

#### Remarks

- Automatically handles JSON parsing

***

### has()

#### Call Signature

> `static` **has**(`key`): `boolean`

Defined in: [strict-store.ts:399](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L399)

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

const exists: boolean = StrictStore.has(themeKey);
const exists: boolean[] = StrictStore.has([themeKey, anotherKey]);
```

##### Remarks

- If the value is null, it returns false

#### Call Signature

> `static` **has**(`key`): `boolean`[]

Defined in: [strict-store.ts:400](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L400)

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

const exists: boolean = StrictStore.has(themeKey);
const exists: boolean[] = StrictStore.has([themeKey, anotherKey]);
```

##### Remarks

- If the value is null, it returns false

***

### keys()

> `static` **keys**(`ns?`): [`StoreKey`](../wiki/TypeAlias.StoreKey)\<[`Persistable`](../wiki/TypeAlias.Persistable)\>[]

Defined in: [strict-store.ts:461](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L461)

Returns all StoreKey objects managed by StrictStore, optionally filtered by namespaces.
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
// Get all keys managed by StrictStore:
const allKeys = StrictStore.keys();

// Get only keys for the 'user' namespace:
const userKeys = StrictStore.keys(['user']);

userKeys.forEach(key => {
  console.log(key.ns, key.name, key.storeType);
});
```

#### Remarks

- Only includes keys managed by StrictStore (those starting with 'strict-store/').
- The returned StoreKey objects include ns, name, storeType, and __type.

***

### merge()

> `static` **merge**\<`T`\>(`key`, `partial`): `void`

Defined in: [strict-store.ts:235](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L235)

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

StrictStore.merge(userKey, { name: 'Alex' });
```

#### Throws

Error if no value exists for the key.

***

### onChange()

> `static` **onChange**(`callback`, `target?`): () => `void`

Defined in: [strict-store.ts:320](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L320)

Subscribes to changes of StrictStore-managed keys in localStorage/sessionStorage.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `callback` | (`key`, `newValue`, `oldValue`) => `void` | Function to call when a value changes. Receives (key, newValue, oldValue) |
| `target?` | `string`[] \| [`StoreKey`](../wiki/TypeAlias.StoreKey)\<[`Persistable`](../wiki/TypeAlias.Persistable)\>[] | (optional) Array of StoreKey or array of namespaces (string[]) to filter the observed changes. If omitted, all strict-store keys are obeyed. |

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

Defined in: [strict-store.ts:81](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L81)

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

const [theme, lang] = StrictStore.pick([themeKey, langKey]);
```

***

### remove()

> `static` **remove**(`keys`): `void`

Defined in: [strict-store.ts:371](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L371)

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

StrictStore.remove([themeKey]);
```

#### Remarks

- Silent if name doesn't exist
- Namespace-aware operation

***

### save()

> `static` **save**\<`T`\>(`key`, `value`): `void`

Defined in: [strict-store.ts:176](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L176)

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
StrictStore.save(themeKey, 'dark');
```

***

### saveBatch()

> `static` **saveBatch**\<`Pairs`\>(`entries`): `void`

Defined in: [strict-store.ts:196](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L196)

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

Defined in: [strict-store.ts:433](https://github.com/Papaskas/strict-store/blob/0f4102fa90f82fd510fb1cbc44036cf81c273d33/src/strict-store.ts#L433)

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
