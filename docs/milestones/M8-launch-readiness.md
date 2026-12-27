# M8: Launch Readiness

| | |
|---|---|
| Phase | P1: Mobile MVP, marketing site and admin |
| Previous milestone here | M2 |
| Read | In `docs/requirements/`: `PROJECT_VISION`, `SECURITY_AND_COMPLIANCE`, `PRIVACY_AND_VISIBILITY` §8 |

**Goal:** ejaab.app is live with every public page the app stores need.

## Slices in build order

**1. Pages (no API needed; start right after M1-04)**
- M8-12 Landing page: Landing page with app store download links. [F8.5: DEC-168]
- M8-13 Information pages: About, How it works, Safety, FAQ pages. [F8.5: DEC-168]

**2. Legal (publish by week 6)**
- M8-03 Privacy policy and terms: Write the privacy policy and terms, including scanning, retention and tracking disclosures. [F8.2]
- M8-15 Policy pages: Pages that show the privacy policy and terms from M8-03 (needed for store submission; publish by week 6 for the test build). [F8.5: DEC-168]
- M8-16 Cookie consent banner: Cookie/analytics consent banner for all visitors (DEC-181). [F8.5: DEC-168]

**3. Contact and test**
- M8-14 Contact form: Contact page with form (sent by email via Resend). _(needs `ejaab-api`)_ [F8.5: DEC-168]
- M8-01 End-to-end tests: End-to-end test run against all acceptance criteria. _(needs `ejaab-api`; also in `ejaab-mobile`, `ejaab-admin`)_ [F8.1]

**4. Release**
- M8-10 Cloudflare deployment: Deploy the website and the admin dashboard to Cloudflare (DEC-170). _(also in `ejaab-admin`)_ [F8.4]

## Main rules

- No invented user numbers, testimonials or success stories.
- Privacy policy and terms stay marked as drafts until the lawyer approves them.
- Ask every visitor before analytics tracking.
- Pages are server components with SEO metadata.

## Acceptance criteria

Every AC that applies to the website, plus NFR-082.

## Owner needs to provide

- Lawyer review of the privacy policy and terms
- Store download links: M8-12

## Open points

- **This milestone starts early:** most of it needs no API, so `docs/PROGRESS.md` puts it before M2.
