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

## Mandatory skills

Load the matching skill **before** starting that work, every time. Skipping one is not allowed. If a skill disagrees with this file or the owner, they win over the skill.

| Skill | Load it before |
|---|---|
| `write-spec` | Starting a slice, or changing agreed behaviour |
| `tdd` | Writing or changing any behaviour |
| `call-api` | Getting or sending data |
| `build-screen` | Building or changing any page or screen, form or component |
| `diagnosing-bugs` | Fixing anything broken, failing, flaky or slow |
| `finish-slice` | Saying anything is done |

## Workflow

1. Take the next slice from `docs/PROGRESS.md`; its milestone file in `docs/milestones/` has the full text, build order and main rules.
2. Write its spec (`write-spec`), then stop until the owner approves it.
3. Build it test-first (`tdd`).
4. Check it and hand it over (`finish-slice`). Then mark the slice done in its milestone file: put ✅ right after its ID (`- M1-04 ✅ Translation files`).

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
| `docs/milestones/` | The plan: phases and milestones in `README.md`, slices in one file per milestone. Read only the current one |
| `docs/prompts/README.md` | The owner's prompts: A writes a spec, B builds it, C fixes errors and findings |
| `docs/STANDARDS.md` | Full engineering rules |
| `docs/requirements/` | What the product must do. Read only the files a slice needs |
| `docs/requirements/OPEN_QUESTIONS_AND_DECISIONS.md` | The meaning of every DEC-xxx. Search it for the number; don't read it all |
| `docs/SETUP.md` | One-time project setup |

`docs/STANDARDS.md`, `docs/requirements/`, `docs/prompts/`, the spec template and `.claude/skills/` are **generated copies: do not edit them**. The masters are in the owner's `ejaab-requirements` folder; propose changes to the owner. Some documents mention files that exist only there.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
