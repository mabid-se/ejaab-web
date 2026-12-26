# M2: Profiles and Representatives

| | |
|---|---|
| Phase | P1: Mobile MVP, marketing site and admin |
| Previous milestone here | M1 |
| Read | In `docs/requirements/`: `USER_ROLES_AND_PERMISSIONS` §4; `USER_FLOWS` UF-02 |

**Goal:** a candidate who opens a consent link without the app installed gets a page with store links.

## Slices in build order

**1. Consent link**
- M2-19 Candidate consent link: Candidate consent link by email or share sheet, opening the app or a store-download page; consent screen with live selfie (DEC-048, DEC-108, DEC-176). An officer matches the selfie to the ID in M3. _(needs `ejaab-api`; also in `ejaab-mobile`)_ [F2.6: DEC-046 to DEC-050]

## Main rules

- The web part is only the download page. The selfie, consent and login happen in the app (DEC-176).
- The page never shows who sent the link or any profile details.

## Acceptance criteria

FR-ROL-021.

## Owner needs to provide

- Store links, once the app has been published
