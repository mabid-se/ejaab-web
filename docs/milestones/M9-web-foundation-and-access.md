# M9: Web Foundation and Access

| | |
|---|---|
| Phase | E. User web app |
| Previous milestone here | M8 |
| Read | In `docs/requirements/`: `SECURITY_AND_COMPLIANCE` §1a; `PRIVACY_AND_VISIBILITY` §8 |

**Goal:** a user can log in on ejaab.app by all three methods.

## Slices in build order

> These are features, not slices. Before starting, the owner splits them into slices in `DELIVERY_PLAN.md`.

**1. Foundation**
- F9.1 Web app shell inside `ejaab-web`, alongside the marketing pages.
- F9.2 Web login: email code, Google, Apple; tokens in secure cookies.
- F9.3 Guest activity tracking for website visitors (DEC-128).

## Main rules

- Tokens stay in secure cookies, read only on the Next.js server.
- Marketing pages stay public; the app pages need login.
- Guest tracking starts only after consent.

## Acceptance criteria

Same login rules as mobile M1.

## Owner needs to provide

- Go-ahead to start P2, after the mobile launch
- Google and Apple web login setup: F9.2
