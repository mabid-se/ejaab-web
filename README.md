# ejaab-web

The website for Ejaab at ejaab.app, built with Next.js and tRPC.

1. Install [Bun](https://bun.sh), then run `bun install`.
2. Copy `.env.example` to `.env`.
3. Run `bun run dev` and open http://localhost:3000.

Checks: `bun run format:check`, `bun run lint`, `bun run typecheck`, `bun run test`, `bun run build`.

After `../ejaab-api/openapi.yaml` changes, run `bun run generate:api`.
