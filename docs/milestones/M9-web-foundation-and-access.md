# M9: Web Foundation and Access

| | |
|---|---|
| Phase | P2: User web app |
| Previous milestone here | M8 |
| Read | In `docs/requirements/`: `SECURITY_AND_COMPLIANCE` §1a; `PRIVACY_AND_VISIBILITY` §8 |

**Goal (all projects together):** a user can sign up and log in on ejaab.app by all three methods.

## Slices in build order

**1. Web app shell**
- M9-01 Web app shell: Logged-in app area with layout and navigation, beside the marketing pages. [F9.1]

**2. Web login**
- M9-02 Web email login: Email code login, with tokens in secure cookies. [F9.2: DEC-106]
- M9-03 Web Google and Apple: Google and Apple login in the browser. _(needs `ejaab-api`)_ [F9.2: DEC-106]
- M9-04 Web sign-up steps: Sign-up steps: account type, gender, date of birth, country, analytics consent (DEC-068, DEC-174, DEC-181). [F9.2: DEC-106]
- M9-05 Web sessions and logout: Session refresh and logout. [F9.2: DEC-106]

**3. Guest tracking**
- M9-06 Guest tracking: Record website visitor activity, only after consent (DEC-181). _(needs `ejaab-api`)_ [F9.3: DEC-128]

## Main rules

- Tokens stay in secure cookies, read only on the Next.js server.
- Marketing pages stay public; the app pages need login.
- Guest tracking starts only after consent.

## Acceptance criteria

Same login rules as mobile M1.

## Owner needs to provide

- Go-ahead to start P2, after the mobile launch
- Google and Apple web login setup: M9-03
