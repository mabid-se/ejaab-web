# M10: Web Profiles, Representatives and Verification

| | |
|---|---|
| Phase | E. User web app |
| Previous milestone here | M9 |
| Read | In `docs/requirements/`: `PROFILE_REQUIREMENTS`, `IDENTITY_VERIFICATION`, `USER_ROLES_AND_PERMISSIONS`, `PRIVACY_AND_VISIBILITY` |

**Goal:** a user can complete, manage and verify a profile in the browser.

## Slices in build order

> These are features, not slices. Before starting, the owner splits them into slices in `DELIVERY_PLAN.md`.

**1. Profile**
- F10.1 Profile creation and editing, preferences, photos and privacy settings.
- F10.2 Representative management and candidate consent on web.
- F10.3 Identity verification on web (webcam selfie, or hand-off to phone by QR code; DEC-183).

## Main rules

- Same rules as mobile; they live in the Go API.
- If the webcam check fails, the user finishes on the phone with a QR code (DEC-183).

## Acceptance criteria

Same as mobile M2 and M3.
