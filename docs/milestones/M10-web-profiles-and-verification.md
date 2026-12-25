# M10: Web Profiles, Representatives and Verification

| | |
|---|---|
| Phase | P2: User web app |
| Previous milestone here | M9 |
| Read | In `docs/requirements/`: `PROFILE_REQUIREMENTS`, `IDENTITY_VERIFICATION`, `USER_ROLES_AND_PERMISSIONS`, `PRIVACY_AND_VISIBILITY` |

**Goal (all projects together):** a user can complete, manage and verify a profile in the browser.

## Slices in build order

**1. Profile on the web**
- S10.1.1 Create and edit all profile fields. [F10.1]
- S10.1.2 Partner preferences and "Who can send me invitations" (DEC-006, DEC-053, DEC-185). [F10.1]
- S10.1.3 Photos, field visibility and phone visibility (DEC-013, DEC-088, DEC-175). [F10.1]
- S10.1.4 "Verify with WhatsApp" (DEC-108). [F10.1]

**2. Representatives on the web**
- S10.2.1 Representative drafts and manages a candidate's profile. [F10.2: DEC-046 to DEC-050]
- S10.2.2 Candidate manages representatives, wali and activity history. [F10.2: DEC-046 to DEC-050]
- S10.2.3 Candidate consent step in the browser (DEC-048). _(needs `ejaab-api`)_ [F10.2: DEC-046 to DEC-050]

**3. Verification on the web**
- S10.3.1 ID upload and webcam selfie. [F10.3: DEC-096, DEC-183]
- S10.3.2 Hand-off to the phone by QR code when the webcam check fails. _(needs `ejaab-api`; also in `ejaab-mobile`)_ [F10.3: DEC-096, DEC-183]
- S10.3.3 Verification status, resubmission and re-verification warning (DEC-098). [F10.3: DEC-096, DEC-183]

## Main rules

- Same rules as mobile; they live in the Go API.
- If the webcam check fails, the user finishes on the phone with a QR code (DEC-183).

## Acceptance criteria

Same as mobile M2 and M3.
