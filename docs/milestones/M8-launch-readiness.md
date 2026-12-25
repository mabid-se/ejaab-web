# M8: Launch Readiness

| | |
|---|---|
| Phase | P1: Mobile MVP, marketing site and admin |
| Previous milestone here | M2 |
| Read | In `docs/requirements/`: `PROJECT_VISION`, `SECURITY_AND_COMPLIANCE`, `PRIVACY_AND_VISIBILITY` §8 |

**Goal:** ejaab.app is live with every public page the app stores need.

## Slices in build order

**1. Pages (no API needed; start right after S1.1.4)**
- S8.5.1 Landing page with app store download links. [F8.5: DEC-168]
- S8.5.2 About, How it works, Safety, FAQ pages. [F8.5: DEC-168]

**2. Legal (publish by week 6)**
- S8.2.1 Write the privacy policy and terms, including scanning, retention and tracking disclosures. [F8.2]
- S8.5.4 Pages that show the privacy policy and terms from S8.2.1 (needed for store submission; publish by week 6 for the test build). [F8.5: DEC-168]
- S8.5.5 Cookie/analytics consent banner for all visitors (DEC-181). [F8.5: DEC-168]

**3. Contact and test**
- S8.5.3 Contact page with form (sent by email via Brevo). _(needs `ejaab-api`)_ [F8.5: DEC-168]
- S8.1.1 End-to-end test run against all acceptance criteria. _(needs `ejaab-api`; also in `ejaab-mobile`, `ejaab-admin`)_ [F8.1]

**4. Release**
- S8.4.4 Deploy the website and the admin dashboard to Cloudflare (DEC-170). _(also in `ejaab-admin`)_ [F8.4]

## Main rules

- No invented user numbers, testimonials or success stories.
- Privacy policy and terms stay marked as drafts until the lawyer approves them.
- Ask every visitor before analytics tracking.
- Pages are server components with SEO metadata.

## Acceptance criteria

Every AC that applies to the website, plus NFR-082.

## Owner needs to provide

- Lawyer review of the privacy policy and terms
- Store download links: S8.5.1

## Open points

- **This milestone starts early:** most of it needs no API, so `docs/PROGRESS.md` puts it before M2.
