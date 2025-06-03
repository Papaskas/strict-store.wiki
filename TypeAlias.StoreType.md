[strict-store](../wiki/globals) / StoreType

# Type Alias: StoreType

> **StoreType** = `"local"` \| `"session"`

Defined in: [types.ts:96](https://github.com/Papaskas/strict-store/blob/dd56db97870b7157558ceb43a3361637760cee01/src/types.ts#L96)

Specifies the type of web storage to use for persistence.

## Param

Uses `localStorage` for persistent storage:
  - Data persists across browser sessions
  - Available until explicitly cleared
  - Storage limit typically ~5-10MB per domain

## Param

Uses `sessionStorage` for temporary storage:
  - Data cleared when tab/browser closes
  - Scoped to current browsing session
  - Useful for sensitive/short-lived data

## Remarks

- Defaults to 'local' when not specified
- Consider security implications when choosing storage type
- Session storage prevents "ghost logins" when tabs are closed

## See

 - [MDN Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)
 - [createKey](../wiki/Function.createKey) for usage with store keys
