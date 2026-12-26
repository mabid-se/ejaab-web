# M10: Web Profiles, Representatives and Verification

| | |
|---|---|
| Phase | P2: User web app |
| Previous milestone here | M9 |
| Read | In `docs/requirements/`: `PROFILE_REQUIREMENTS`, `IDENTITY_VERIFICATION`, `USER_ROLES_AND_PERMISSIONS`, `PRIVACY_AND_VISIBILITY` |

**Goal (all projects together):** a user can complete, manage and verify a profile in the browser.

## Slices in build order

**1. Profile on the web**
- M10-01 Web profile editing: Create and edit all profile fields. [F10.1]
- M10-02 Web partner preferences: Partner preferences and "Who can send me invitations" (DEC-006, DEC-053, DEC-185). [F10.1]
- M10-03 Web photos and visibility: Photos, field visibility and phone visibility (DEC-013, DEC-088, DEC-175). [F10.1]
- M10-04 Web WhatsApp verification: "Verify with WhatsApp" (DEC-108). [F10.1]

**2. Representatives on the web**
- M10-05 Web representative drafts: Representative drafts and manages a candidate's profile. [F10.2: DEC-046 to DEC-050]
- M10-06 Web representative management: Candidate manages representatives, wali and activity history. [F10.2: DEC-046 to DEC-050]
- M10-07 Web candidate consent: Candidate consent step in the browser (DEC-048). _(needs `ejaab-api`)_ [F10.2: DEC-046 to DEC-050]

**3. Verification on the web**
- M10-08 Web ID and selfie: ID upload and webcam selfie. [F10.3: DEC-096, DEC-183]
- M10-09 QR phone hand-off: Hand-off to the phone by QR code when the webcam check fails. _(needs `ejaab-api`; also in `ejaab-mobile`)_ [F10.3: DEC-096, DEC-183]
- M10-10 Web verification status: Verification status, resubmission and re-verification warning (DEC-098). [F10.3: DEC-096, DEC-183]

## Main rules

- Same rules as mobile; they live in the Go API.
- If the webcam check fails, the user finishes on the phone with a QR code (DEC-183).

## Acceptance criteria

Same as mobile M2 and M3.
