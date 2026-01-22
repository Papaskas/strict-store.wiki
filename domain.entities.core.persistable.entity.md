[strict-store](../wiki/modules) / domain/entities/core/persistable.entity

# domain/entities/core/persistable.entity

## Type Aliases

### Persistable

> **Persistable** = `string` \| `number` \| `boolean` \| `null` \| `undefined` \| \{\[`key`: `string`\]: [`Persistable`](../wiki/#persistable); \} \| [`Persistable`](../wiki/#persistable)[] \| `Date` \| `RegExp` \| `Set`\<[`Persistable`](../wiki/#persistable)\> \| `Map`\<[`Persistable`](../wiki/#persistable), [`Persistable`](../wiki/#persistable)\> \| `bigint` \| `Error` \| `URL`

Defined in: [domain/entities/core/persistable.entity.ts:11](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/domain/entities/core/persistable.entity.ts#L11)

Represents the set of values that are allowed to be stored in `StrictStore`.

`Persistable` defines the **serialization boundary** of the library.
Any value accepted by `StrictStore` must conform to this type so that it can be
safely and deterministically serialized, persisted, and restored across
application reloads and execution contexts.
