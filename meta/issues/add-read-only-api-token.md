# Add a read-only API token

## Summary

Other programs on the network (the kallisti-tv playout bot) need to read the archive: channels, videos, search, and a video's detail with its signed media and subtitle URLs. Today the only auth is the browser session cookie, so such a program works only while `KAPSEL_AUTH_MODE=disabled`.

## Requirements

- New setting `KAPSEL_API_TOKEN` (empty: no token access).
- A request with `Authorization: Bearer <token>` is authenticated for `GET` and `HEAD` on the `/api` routes behind `requireAuth`; other methods with only the token get 401.
- Constant-time comparison; the token is never logged or shown in diagnostics (only whether it is set).
- The session cookie works as before; with auth disabled nothing changes.

## Acceptance Criteria

- Tests: a valid token reads `/api/channels` and `/api/videos/{id}`; a wrong or missing token gets 401; the token with `POST`/`PUT`/`DELETE` gets 401; no token configured means a bearer header gives no access.
- Config test for the new variable; the settings diagnostics show only whether a token is set.
- `deploy/kapsel.env.example` and the README document it.

## Notes

- Read-only by design: the bot only reads, and a read-only token does not need the CSRF defense of the open CSRF issue.
- Relevant code: `internal/auth/auth.go` (`AuthenticatedUser`), `internal/server/server.go` (`requireAuth`), `internal/config/config.go`.
