# M13: Web Launch

| | |
|---|---|
| Phase | P2: User web app |
| Previous milestone here | M12 |
| Read | In `docs/requirements/`: `SECURITY_AND_COMPLIANCE`, `PRIVACY_AND_VISIBILITY` §1, §2 |

**Goal (all projects together):** the full web app is live with the same features as mobile.

## Slices in build order

**1. Web safety**
- M13-01 Web reports and appeals: Report users and messages; appeal (DEC-079). [F13.1]
- M13-02 Web account deletion: Deactivate, delete and restore the account (DEC-061, DEC-080, DEC-082). [F13.1]
- M13-03 Web alerts and sessions: New-device alerts and active sessions (DEC-107). [F13.1]

**2. Photos on the web**
- M13-04 Web photo choice: Candidate's choice: clear photos on the web, or mobile app only. _(needs `ejaab-api`; also in `ejaab-mobile`)_ [F13.2: DEC-183]
- M13-05 Photo watermark and blur: Viewer watermark, and blur when the window loses focus. _(needs `ejaab-api`)_ [F13.2: DEC-183]
- M13-06 Web privacy policy: Update the privacy policy for the web app. [F13.2: DEC-183]

**3. Launch**
- M13-07 Browser testing: Test on desktop and mobile browsers. [F13.3]
- M13-08 Web app release: Release the web app at ejaab.app. [F13.3]

## Main rules

- Browsers cannot block screenshots, so say so honestly.
- Clear photos carry a watermark naming the viewer, and blur when the window loses focus.
- Update the privacy policy before launch.

## Acceptance criteria

Same as mobile M7, plus FR-PRV-014.

## Owner needs to provide

- Lawyer review of the policy updates
