[strict-store](../wiki/modules) / domain/entities/core/persistence-type.entity

# domain/entities/core/persistence-type.entity

## Type Aliases

### PersistenceType

> **PersistenceType** = `"local"` \| `"session"`

Defined in: [domain/entities/core/persistence-type.entity.ts:23](https://github.com/Papaskas/strict-store/blob/911db4d890e55b7a14929da511549ce559529a15/src/domain/entities/core/persistence-type.entity.ts#L23)

Specifies the type of web storage to use for persistence.

#### Param

Uses `localStorage` for persistent storage:
  - Data persists across browser sessions
  - Available until explicitly cleared
  - Storage limit typically ~5-10MB per domain

#### Param

Uses `sessionStorage` for temporary storage:
  - Data cleared when tab/browser closes
  - Scoped to current browsing session
  - Useful for sensitive/short-lived data

#### Remarks

- Defaults to 'local' when not specified
- Consider security implications when choosing storage type
- Session storage prevents "ghost logins" when tabs are closed

#### See

 - [MDN Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)
 - createKey for usage with store keys
