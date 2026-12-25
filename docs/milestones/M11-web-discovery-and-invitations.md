# M11: Web Discovery and Invitations

| | |
|---|---|
| Phase | E. User web app |
| Previous milestone here | M10 |
| Read | In `docs/requirements/`: `MATCHMAKING_REQUIREMENTS`, `AI_REQUIREMENTS`, `INVITATION_AND_CONNECTIONS`, `PRIVACY_AND_VISIBILITY` |

**Goal:** a user can find people and manage invitations in the browser.

## Slices in build order

> These are features, not slices. Before starting, the owner splits them into slices in `DELIVERY_PLAN.md`.

**1. Discovery**
- F11.1 Search, daily recommendations with explanations, Not interested.
- F11.2 Invitations: send, respond, withdraw, history; block, hide, Found my match.

## Main rules

- Photos stay blurred on the web until the candidate allows clear photos there (FR-PRV-014).
- Never show a score, or the reason an invitation is not allowed.
- Rejection, blocking and the rest show the same generic message as on mobile.

## Acceptance criteria

Same as mobile M4 and M5.

## Open points

- **Clear photos on the web** depend on the photo choice in F13.2. Until then, every photo here stays blurred.
