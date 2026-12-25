# M14: Monetization

| | |
|---|---|
| Phase | P3: Before the free year ends |
| Previous milestone here | M13 |
| Read | In `docs/requirements/`: `MONETIZATION`; `SECURITY_AND_COMPLIANCE` §3 |

**Goal (all projects together):** AC-MON-001 to 004 pass and a real purchase works in each store and on the web.

## Slices in build order

**1. Web subscriptions**
- S14.2.1 Buy Premium on the web through the chosen payment gateway. _(needs `ejaab-api`)_ [F14.2: OQ-029]
- S14.2.2 Web refunds, tax and receipts. _(needs `ejaab-api`)_ [F14.2: OQ-029]

**2. Free and Premium limits**
- S14.3.2 Contact-view counting; viewing the same profile again is free. _(needs `ejaab-api`; also in `ejaab-mobile`)_ [F14.3: DEC-117]
- S14.3.3 Advanced search filters for Premium. _(needs `ejaab-api`; also in `ejaab-mobile`)_ [F14.3: DEC-117]
- S14.3.5 Plan screen: what is included and what is left. _(needs `ejaab-api`; also in `ejaab-mobile`)_ [F14.3: DEC-117]

**3. Move from free to paid**
- S14.4.1 One free month of Premium for every existing user, and for new users from sign-up. _(needs `ejaab-api`; also in `ejaab-mobile`)_ [F14.4: DEC-113, DEC-114]
- S14.4.2 Founding-member discount. _(needs `ejaab-api`; also in `ejaab-mobile`)_ [F14.4: DEC-113, DEC-114]

## Main rules

- Safety, privacy, verification, wali, block and report are never paid (BR-MON-014).
- A subscription belongs to the candidate and covers all of their representatives, for that candidate only.
- In the free year, everyone has Premium limits (BR-MON-011).
- Limits are admin settings. No paid profile boosts.
- A contact view still respects the phone privacy setting and the invitation filter.

## Acceptance criteria

AC-MON-001 to 004.

## Owner needs to provide

- Web payment gateway (OQ-029), store fee programmes and prices per country

## Open points

- **"Advanced filters"** (S14.3.3): which filters are Premium is not decided.
