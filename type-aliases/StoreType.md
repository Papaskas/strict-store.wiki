[**strict-store v4.0.0**](../README.md)

***

[strict-store](../globals.md) / StoreType

# Type Alias: StoreType

> **StoreType** = `"local"` \| `"session"`

Defined in: [types.ts:96](https://github.com/Papaskas/strict-store/blob/500c6b5a1b794f9f3a9c3805e57cc852ac2327db/src/types.ts#L96)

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
 - [createKey](../functions/createKey.md) for usage with store keys
