# ejaab-web

The Next.js site for Ejaab at ejaab.app, in two stages:
1. **Now (P1):** the public marketing website, needed for the app stores.
2. **Weeks 9–13 (P2):** the full user web app, with the same features as mobile. Don't start it before the owner says so.

## Hard rules

- **Never read, print, search or edit a real `.env` file.** Use only `.env.example`, and tell the owner what to add. The owner runs commands that load secrets.
- **Never commit or push** unless the owner explicitly asks. When a slice is done, give a ready-to-use Conventional Commits message.
- **Change files only in `ejaab-web`.** Other sessions may be working in the other repositories at the same time.
- Ask before adding a dependency.
- No personal data, tokens or message content in logs. Use fake data only.

## Workflow

1. Take the next slice from `docs/PROGRESS.md`; the full list is in `docs/PLAN.md`.
2. Write `docs/specs/<slice-id>-<slug>.spec.md` from `docs/specs/_TEMPLATE.spec.md`, then stop until the owner approves it. Ask open questions one at a time.
3. Write a failing test, see it fail, write the minimum code, then tidy up.
4. Run every check, update `docs/PROGRESS.md`, summarise in about 5 lines, and give the commit message.

## The API contract

- The contract is `../ejaab-api/openapi.yaml`. Read it, but never edit it from here.
- Slices marked "needs `ejaab-api`" can start once their endpoints are in that file, even if the Go code isn't finished: build and test against mocked responses that match the contract, then check against the real API before marking the slice done.
- If an endpoint is missing, stop and tell the owner exactly what is needed (method, path, request, response, errors). Don't invent one.
- `bun run generate:api` turns the contract into TypeScript types. Never write API types by hand.

## Code rules

- Absolute `@/` imports only; no `./` or `../`.
- Call the Go API only through tRPC: component → tRPC hook → `src/server/api/routers/<feature>.ts` → Go API. No `fetch` in components and no business rules in routers.
- Components: 200 lines at most, display only; logic goes in `src/hooks`.
- No inline styles, no ternaries in `className`, no nested ternaries.
- All visible text comes from translation files; layouts work right-to-left.
- Bun only, never npm. This Next.js version may differ from what you remember: read the guides in `node_modules/next/dist/docs/` if present, or the current official docs.
- Marketing pages are server components with SEO metadata, and need no API except the contact form.
- Tell the truth on marketing pages: no invented user numbers, testimonials or success stories. Privacy policy and terms are drafts until the lawyer approves them.
- Runs on port 3000.

## Where things are

| File | Use |
|---|---|
| `docs/PROGRESS.md` | What is done and what is next. Read this first |
| `docs/PLAN.md` | This project's slices |
| `docs/STANDARDS.md` | Full engineering rules |
| `docs/requirements/` | What the product must do. Read only the files a slice needs |
| `docs/requirements/OPEN_QUESTIONS_AND_DECISIONS.md` | The meaning of every DEC-xxx. Search it for the number; don't read it all |
| `docs/SETUP.md` | One-time project setup |

`docs/PLAN.md`, `docs/STANDARDS.md`, `docs/requirements/` and the spec template are **generated copies: do not edit them**. The masters are in the owner's `ejaab-requirements` folder; propose changes to the owner. Some documents mention files that exist only there.
