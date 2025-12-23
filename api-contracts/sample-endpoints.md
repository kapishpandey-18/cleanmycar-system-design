# Sample API Endpoints

> **Note:** The following endpoints are illustrative and non-exhaustive. Real payloads, validation rules, and response schemas live in private repositories.

## Auth
- `POST /v1/auth/owner/otp/send` – Create OTP challenge for car owners.
- `POST /v1/auth/owner/otp/verify` – Verify OTP with challengeId, issue tokens.
- `POST /v1/auth/owner/token/refresh` – Rotate refresh token and issue new access token.
- `POST /v1/auth/partner/otp/send|verify|refresh` – Equivalent partner flows with partner metadata.
- `POST /v1/auth/admin/otp/send|verify|refresh` – Allowlisted admin authentication.

## Bookings
- `POST /v1/bookings` – Create booking (express, scheduled, subscription, detailing).
- `GET /v1/bookings/:bookingId` – Retrieve booking lifecycle status.
- `PATCH /v1/bookings/:bookingId/status` – Update job state (admin or partner only).
- `GET /v1/bookings?type=subscription&status=pending` – Filtered listing for dashboards.

## Partners
- `POST /v1/partners` – Submit partner onboarding packet.
- `GET /v1/partners/:partnerId` – Fetch partner profile and KYC status.
- `POST /v1/partners/:partnerId/approve` – Admin approval action.
- `POST /v1/partners/:partnerId/reject` – Admin rejection with reason.
- `PATCH /v1/partners/:partnerId/services` – Update vendor service catalog.

## Admin
- `GET /v1/admin/analytics/dashboard` – Aggregated KPIs for dashboard cards.
- `GET /v1/admin/users` – Paginated car-owner listing with status filters.
- `POST /v1/admin/users/:userId/suspend` – Suspend account with reason tracking.
- `GET /v1/admin/jobs` – Multi-tab job overview (express/scheduled/subscription/detailing/workshop).
- `POST /v1/admin/logout` – Revoke refresh tokens for admins.

These examples outline the API surface area while keeping sensitive implementation details private.
