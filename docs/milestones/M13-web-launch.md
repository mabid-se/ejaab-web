# M13: Web Launch

| | |
|---|---|
| Phase | E. User web app |
| Previous milestone here | M12 |
| Read | In `docs/requirements/`: `SECURITY_AND_COMPLIANCE`, `PRIVACY_AND_VISIBILITY` §1, §2 |

**Goal:** the full user web app is live and as safe as a browser allows.

## Slices in build order

> These are features, not slices. Before starting, the owner splits them into slices in `DELIVERY_PLAN.md`.

**1. Launch**
- F13.1 Web safety: reporting, blocking, account deletion and restore, session management.
- F13.2 Web photo choice, viewer watermark and focus blur (DEC-183) and policy updates.
- F13.3 Cross-browser and mobile-browser testing; launch at ejaab.app.

## Main rules

- Browsers cannot block screenshots, so say so honestly.
- Clear photos carry a watermark naming the viewer, and blur when the window loses focus.
- Update the privacy policy before launch.

## Acceptance criteria

Same as mobile M7, plus FR-PRV-014.

## Owner needs to provide

- Lawyer review of the policy updates
