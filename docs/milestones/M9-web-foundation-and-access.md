# M9: Web Foundation and Access

| | |
|---|---|
| Phase | P2: User web app |
| Previous milestone here | M8 |
| Read | In `docs/requirements/`: `SECURITY_AND_COMPLIANCE` §1a; `PRIVACY_AND_VISIBILITY` §8 |

**Goal (all projects together):** a user can sign up and log in on ejaab.app by all three methods.

## Slices in build order

**1. Web app shell**
- S9.1.1 Logged-in app area with layout and navigation, beside the marketing pages. [F9.1]

**2. Web login**
- S9.2.1 Email code login, with tokens in secure cookies. [F9.2: DEC-106]
- S9.2.2 Google and Apple login in the browser. _(needs `ejaab-api`)_ [F9.2: DEC-106]
- S9.2.3 Sign-up steps: account type, gender, date of birth, country, analytics consent (DEC-068, DEC-174, DEC-181). [F9.2: DEC-106]
- S9.2.4 Session refresh and logout. [F9.2: DEC-106]

**3. Guest tracking**
- S9.3.1 Record website visitor activity, only after consent (DEC-181). _(needs `ejaab-api`)_ [F9.3: DEC-128]

## Main rules

- Tokens stay in secure cookies, read only on the Next.js server.
- Marketing pages stay public; the app pages need login.
- Guest tracking starts only after consent.

## Acceptance criteria

Same login rules as mobile M1.

## Owner needs to provide

- Go-ahead to start P2, after the mobile launch
- Google and Apple web login setup: S9.2.2
