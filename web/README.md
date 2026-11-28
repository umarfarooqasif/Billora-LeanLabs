# Billora — Web dashboard

The Next.js and TypeScript interface for managing customers, billing, collections and administration.

Browser requests pass through a same-origin backend proxy. Authentication and token refresh are handled by the proxy.

## Development

```bash
npm install
npm run typecheck
npm test
npm run build
```

Set `API_URL` to the backend address reachable from the web service (default: `http://api:8000`).

## Source layout

- `src/app/(app)/`: dashboard screens
- `src/app/bff/[...path]/`: API proxy
- `src/app/auth/`: login and logout
- `src/lib/bff-core.ts`: proxy and token refresh logic

See [dashboard implementation notes](../docs/phase6.md) for details.
