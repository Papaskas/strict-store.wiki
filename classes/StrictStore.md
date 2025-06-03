[**strict-store v4.0.0**](../README.md)

***

[strict-store](../globals.md) / StrictStore

# Class: StrictStore

Defined in: [strict-store.ts:15](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L15)

A type-safe wrapper around localStorage and sessionStorage

```
StrictStore.save(name, 'dark'); // Only the literal type is allowed
const theme: 'light' | 'dark' | null = StrictStore.get(name); // Return the literal type
```

## Methods

### clear()

> `static` **clear**(`ns?`): `void`

Defined in: [strict-store.ts:479](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L479)

Clears all **strict-store managed** items from localStorage and sessionStorage.

#### Parameters

##### ns?

`string`[]

Namespace prefix to clear (e.g., 'user' will remove 'user:settings', 'user:data' etc.)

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

### forEach()

> `static` **forEach**(`callback`, `ns?`): `void`

Defined in: [strict-store.ts:267](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L267)

Iterates over all strictStore-managed key-value pairs and executes a callback for each.

#### Parameters

##### callback

(`key`, `value`, `storageType`) => `void`

Function to execute for each key-value pair.
  Receives (key: Key<Persistable>, value: Persistable, storageType: 'local' | 'session')

##### ns?

`string`[]

Optional namespace to filter keys.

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

Defined in: [strict-store.ts:46](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L46)

Retrieves a value from storage.

#### Type Parameters

##### T

`T` *extends* [`Persistable`](../type-aliases/Persistable.md)

Type of the stored value (inferred from StoreKey)

#### Parameters

##### key

[`StoreKey`](../type-aliases/StoreKey.md)\<`T`\>

StoreKey object containing ns, name and default value

#### Returns

`null` \| `T`

The stored value that provides:
- Automatic JSON serialization/deserialization
- Namespace support to prevent name collisions
- Strict typing for all operations

#### Example

```ts
const name = createKey<'light', 'dark'>(
 'app',
 'theme',
);

const theme: 'light' | 'dark' | null = strictStore.get(themeKey);
```

#### Remarks

- Automatically handles JSON parsing

***

### getAll()

> `static` **getAll**(`ns?`): `object`[]

Defined in: [strict-store.ts:105](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L105)

Retrieves all stored key-value pairs from both localStorage and sessionStorage that belong to strictStore.
If a namespace is provided, only keys with the 'strict-store/[ns]:' prefix are included.
Otherwise, all keys with the 'strict-store/' prefix are returned.

#### Parameters

##### ns?

`string`[]

(optional) Namespace to filter keys (e.g., 'user' will return all 'user:*' keys)

#### Returns

`object`[]

An array of objects, each containing the storage key and its parsed value.

#### Example

```ts
// Get all items stored by strictStore
const allItems = strictStore.getAll();

// Get only items for the 'user' namespace
const userItems = strictStore.getAll('user');

userItems.forEach(({ key, value }) => {
  console.log(key, value);
});
```

#### Remarks

- Scans both localStorage and sessionStorage.
- Only includes keys managed by strictStore (those starting with 'strict-store/').

***

### has()

#### Call Signature

> `static` **has**(`key`): `boolean`

Defined in: [strict-store.ts:426](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L426)

Checks if a name exists in storage.

##### Parameters

###### key

[`StoreKey`](../type-aliases/StoreKey.md)\<[`Persistable`](../type-aliases/Persistable.md)\>

StoreKey object containing ns and name identifier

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

Defined in: [strict-store.ts:427](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L427)

Checks if a name exists in storage.

##### Parameters

###### key

[`StoreKey`](../type-aliases/StoreKey.md)\<[`Persistable`](../type-aliases/Persistable.md)\>[]

StoreKey object containing ns and name identifier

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

### merge()

> `static` **merge**\<`T`\>(`key`, `partial`): `void`

Defined in: [strict-store.ts:227](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L227)

Merges a partial value into an existing object stored under the specified key.

**Lodash is used under the hood. For all the features of merge, see the Lodash documentation.**

#### Type Parameters

##### T

`T` *extends* `Record`\<`string`, [`Persistable`](../type-aliases/Persistable.md)\>

Type of the stored value (must be an object)

#### Parameters

##### key

[`StoreKey`](../type-aliases/StoreKey.md)\<`T`\>

StoreKey object identifying the item to merge into

##### partial

`DeepPartial`\<`T`\>

Partial object to merge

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

Defined in: [strict-store.ts:309](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L309)

Subscribes to changes of strictStore-managed keys in localStorage/sessionStorage.

#### Parameters

##### callback

(`key`, `newValue`, `oldValue`, `storeType`) => `void`

Function to call when a value changes.
  Receives (key: StoreKey<Persistable>, newValue: Persistable, oldValue: Persistable, storageType: 'local' | 'session')

##### target?

(optional) Array of StoreKeys или array of namespaces (string[]) to filter the observed changes.
  If omitted, all strict-store keys are obeyed.

`string`[] | [`StoreKey`](../type-aliases/StoreKey.md)\<[`Persistable`](../type-aliases/Persistable.md)\>[]

#### Returns

Unsubscribe function.

> (): `void`

##### Returns

`void`

#### Example

```ts
// Listen to all changes in the 'user' namespace:
const unsubscribe = StrictStore.onChange((key, newValue, oldValue, storageType) => {
  console.log(key, newValue, oldValue, storageType);
}, ['user']);

// Listen only to specific keys:
const userKey = createKey<{name: string}>('user', 'profile');
const settingsKey = createKey<{theme: string}>('user', 'settings');

StrictStore.onChange(
  (key, newValue, oldValue, storageType) => { ... },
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

Defined in: [strict-store.ts:71](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L71)

Retrieves values from storage for a tuple of keys, preserving the type for each key.

#### Type Parameters

##### K

`K` *extends* readonly [`StoreKey`](../type-aliases/StoreKey.md)\<[`Persistable`](../type-aliases/Persistable.md)\>[]

A tuple of StoreKey objects with different value types

#### Parameters

##### keys

`K`

A tuple of StoreKey objects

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

Defined in: [strict-store.ts:398](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L398)

Removes a name-value pair from storage.

#### Parameters

##### keys

[`StoreKey`](../type-aliases/StoreKey.md)\<[`Persistable`](../type-aliases/Persistable.md)\>[]

StoreKey object identifying item to remove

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

Defined in: [strict-store.ts:170](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L170)

Saves a value to storage with automatic serialization.

#### Type Parameters

##### T

`T` *extends* [`StoreKey`](../type-aliases/StoreKey.md)\<[`Persistable`](../type-aliases/Persistable.md)\>

Type of the stored value (inferred from StoreKey)

#### Parameters

##### key

`T`

StoreKey object containing ns and name

##### value

`T`\[`"__type"`\]

Value to store (will be JSON.stringified)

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

### saveMany()

> `static` **saveMany**\<`Pairs`\>(`entries`): `void`

Defined in: [strict-store.ts:190](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L190)

Saves multiple key-value pairs to storage with automatic serialization.

#### Type Parameters

##### Pairs

`Pairs` *extends* readonly \[[`StoreKey`](../type-aliases/StoreKey.md)\<[`Persistable`](../type-aliases/Persistable.md)\>, [`Persistable`](../type-aliases/Persistable.md)\][]

#### Parameters

##### entries

`Pairs` & \{ \[K in string \| number \| symbol\]: Pairs\[K\<K\>\] extends \[Key, unknown\] ? Key extends StoreKey\<T\> ? \[Key\<Key\>, T\] : never : never \}

Array of [StoreKey, value] tuples

#### Returns

`void`

#### Example

```ts
StrictStore.saveMany([
  [themeKey, 'dark'],
  [langKey, 'en'],
]);
```

***

### size()

> `static` **size**(`ns?`): `number`

Defined in: [strict-store.ts:460](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/strict-store.ts#L460)

Gets the total number of items in localStorage + sessionStorage, but **only from strict-store**.
If ns is provided, counts only items from the specified namespaces.

#### Parameters

##### ns?

`string`[]

(optional) Array of namespaces to filter by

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
