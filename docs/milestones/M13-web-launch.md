# M13: Web Launch

| | |
|---|---|
| Phase | P2: User web app |
| Previous milestone here | M12 |
| Read | In `docs/requirements/`: `SECURITY_AND_COMPLIANCE`, `PRIVACY_AND_VISIBILITY` §1, §2 |

**Goal (all projects together):** the full web app is live with the same features as mobile.

## Slices in build order

**1. Web safety**
- S13.1.1 Report users and messages; appeal (DEC-079). [F13.1]
- S13.1.2 Deactivate, delete and restore the account (DEC-061, DEC-080, DEC-082). [F13.1]
- S13.1.3 New-device alerts and active sessions (DEC-107). [F13.1]

**2. Photos on the web**
- S13.2.1 Candidate's choice: clear photos on the web, or mobile app only. _(needs `ejaab-api`; also in `ejaab-mobile`)_ [F13.2: DEC-183]
- S13.2.2 Viewer watermark, and blur when the window loses focus. _(needs `ejaab-api`)_ [F13.2: DEC-183]
- S13.2.3 Update the privacy policy for the web app. [F13.2: DEC-183]

**3. Launch**
- S13.3.1 Test on desktop and mobile browsers. [F13.3]
- S13.3.2 Release the web app at ejaab.app. [F13.3]

## Main rules

- Browsers cannot block screenshots, so say so honestly.
- Clear photos carry a watermark naming the viewer, and blur when the window loses focus.
- Update the privacy policy before launch.

## Acceptance criteria

Same as mobile M7, plus FR-PRV-014.

## Owner needs to provide

- Lawyer review of the policy updates
