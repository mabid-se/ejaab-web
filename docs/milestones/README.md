# Milestones: ejaab-web

One file per milestone. Read only the one you are working on, plus the files it lists.
Every slice starts with a spec in `docs/specs/` that the owner approves.

| Phase | Milestone | File | Items | Outcome |
|---|---|---|---|---|
| A. Foundation | M1 | `M1-foundation-and-access.md` | 1 | Site skeleton with translations |
| B. Trusted profiles | M2 | `M2-profiles-and-representatives.md` | 1 | Store-download page for consent links |
| D. Safe and live | M8 | `M8-launch-readiness.md` | 7 | Marketing website is live |
| E. User web app | M9 | `M9-web-foundation-and-access.md` | 3 | Users can log in on the web |
| E. User web app | M10 | `M10-web-profiles-and-verification.md` | 3 | Profiles, representatives and verification on the web |
| E. User web app | M11 | `M11-web-discovery-and-invitations.md` | 2 | Search, recommendations and invitations on the web |
| E. User web app | M12 | `M12-web-chat.md` | 2 | Live chat in the browser |
| E. User web app | M13 | `M13-web-launch.md` | 3 | Full web app is live |

M3 to M7 have no web work. M8 starts right after M1, because most marketing pages need no API. M9 to M13 (P2) wait for the owner's go-ahead.
Milestone numbers and slice IDs are the same in all four projects.

## How these files fit with the others

- These files are this project's plan: which slices exist, their build order, the main rules and the acceptance criteria. They are written by hand.
- The owner's `DELIVERY_PLAN.md` in `ejaab-requirements` stays the master list for all four projects. When a slice changes there, update it here too. `sync-docs.mjs` warns when a slice is missing on either side, but not when only the wording changed.
- The text in square brackets after a slice is its feature number and that feature's decisions.
- `docs/PROGRESS.md` records what is done and what is next.
- "Open points" are gaps for the owner to decide. They are not approved work.

## Which repository goes first

`ejaab-api` leads, one slice at a time. A slice marked "needs `ejaab-api`" can start once its endpoints are in `../ejaab-api/openapi.yaml`.
