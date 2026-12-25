# M11: Web Discovery and Invitations

| | |
|---|---|
| Phase | P2: User web app |
| Previous milestone here | M10 |
| Read | In `docs/requirements/`: `MATCHMAKING_REQUIREMENTS`, `AI_REQUIREMENTS`, `INVITATION_AND_CONNECTIONS`, `PRIVACY_AND_VISIBILITY` |

**Goal (all projects together):** the M5 scenario (AC-INV-001 to 003) passes in the browser.

## Slices in build order

**1. Discovery on the web**
- S11.1.1 Search, blurred cards and profile view (DEC-053, DEC-054). [F11.1]
- S11.1.2 Daily recommendations with explanations, Close matches and "Not interested" (DEC-100, DEC-185, DEC-059). [F11.1]
- S11.1.3 Shortlist (DEC-046). [F11.1]

**2. Invitations on the web**
- S11.2.1 Send with note and daily limit (DEC-055, DEC-058). [F11.2]
- S11.2.2 Accept, reject, withdraw and history (DEC-046, DEC-015, DEC-017). [F11.2]
- S11.2.3 End connection, block, hide and Found my match (DEC-057, DEC-016, DEC-059). [F11.2]

## Main rules

- Photos stay blurred on the web until the candidate allows clear photos there (FR-PRV-014).
- Never show a score, or the reason an invitation is not allowed.
- Rejection, blocking and the rest show the same generic message as on mobile.

## Acceptance criteria

Same as mobile M4 and M5.

## Open points

- **Clear photos on the web** depend on the photo choice in S13.2.1. Until then, every photo here stays blurred.
