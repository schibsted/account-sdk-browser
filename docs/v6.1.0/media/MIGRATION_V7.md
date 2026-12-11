# Migrating to v7

This guide lists what v7 removes. Everything below is deprecated in v6 and keeps working there, so
you can prepare before upgrading.

## Removed APIs

### `clearCachedUserSession()`

Removed from `Account` and from the legacy `schIdentity` compatibility object.

The SDK now clears the cached session (and the Varnish cookie) on its own after a logout, including
a logout made through a link or redirect to `account.logoutUrl()`. Delete your calls to
`clearCachedUserSession()`:

```diff
- account.clearCachedUserSession();
```
