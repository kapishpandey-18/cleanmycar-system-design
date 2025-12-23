# Partner Onboarding

CleanMyCar differentiates partner personas to keep onboarding requirements clear and secure. Each partner completes identity verification, service configuration, and admin approval before receiving production credentials.

## Cleaning Partners (In-house Associates)
- Recruited directly by operations teams.
- Submit personal details, employment documents, and shift preferences through an internal portal.
- Admin reviewers validate documents, schedule training, and mark the associate as "Active".
- Onboarding tokens allow them to finish device setup and create secure logins separate from their production access tokens.

## Detailing Partners (Vendors)
- Apply via partner app or outreach links, providing business registration, GST details, workshop photos, and service catalog entries.
- Multi-step review: automatic document checks, manual quality vetting, and sample service validation.
- KYC status transitions (`PENDING → IN_REVIEW → VERIFIED/REJECTED`) are tracked per location.
- Once verified, the system issues onboarding tokens so the vendor can configure pricing and receive the first job without exposing admin credentials.

## Workshop Partners
- Garages handling mechanical repairs and advanced detailing.
- Require expanded compliance (insurance, specialized tools, technician certifications).
- Approval involves cross-functional reviewers (ops, legal, quality).
- Onboarding tokens grant access to setup flows for bays, inventory, and service-level commitments before production logins become active.

## Why Onboarding Tokens?
- Separate onboarding progress from authentication credentials.
- Allow partners to pause/resume setup without generating reusable OTP tokens.
- Ensure approvals are explicitly tied to a verified onboarding record, not just a phone number.
- Simplify audit logging by distinguishing "setup" actions from "live" operations.

Once onboarding is complete and admin approval is granted, partners use the standard OTP challenge flow to obtain session tokens for day-to-day operations.
