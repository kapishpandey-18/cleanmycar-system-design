# Copilot Instructions for CleanMyCar Architecture

## Project Overview
- **CleanMyCar** is a multi-surface mobility-care platform connecting car owners with cleaning, detailing, and workshop partners, plus an internal admin dashboard.
- This repo is **documentation-only**: it contains architecture, flows, and sample contracts, not production code.

## Architecture & Major Components
- **User App:** React client for car owners (booking, plans, wallet, notifications)
- **Partner App:** React clients for cleaning associates, vendors, and workshops (job queue, KYC, payouts)
- **Admin Dashboard:** Internal React dashboard for ops (approvals, analytics, escalations)
- **Backend Services:** Node.js + Express, modularized (Auth, Bookings, Partners, Admin, Payments), MongoDB, JWT auth, event bus for async flows

## Key Patterns & Flows
- **Authentication:**
  - OTP-based login for all surfaces
  - `challengeId` required for OTP verification
  - JWT access/refresh tokens, strict TTLs, server-side revocation
- **Booking:**
  - Express, Scheduled, Subscription, Detailing/Workshop flows
  - Assignment engines use proximity, availability, and partner ranking
  - Admin dashboard can intervene/escalate bookings
- **Partner Onboarding:**
  - Distinct flows for in-house, vendor, and workshop partners
  - Onboarding tokens separate setup from live credentials
  - Multi-step KYC and admin approval
- **Admin Operations:**
  - Role-based access, allowlist enforcement, device fingerprinting
  - All critical actions logged for audit/compliance

## Directory Guide
- `architecture/` — Core flows: `auth-flow.md`, `booking-flow.md`, `partner-onboarding.md`, `admin-dashboard.md`, `system-overview.md`
- `api-contracts/` — Sample endpoint contracts
- `architecture/diagrams/` — System/flow diagrams (planned)
- `screenshots/` — Redacted UI screenshots (planned)

## Conventions & Notes
- **No build/test/dev workflows** in this repo; it is for documentation only
- **Sensitive details** (infra, credentials, code) are excluded by design
- **Refer to `system-overview.md`** for the big picture and trust boundaries
- **Use flow docs** for specifics on auth, booking, onboarding, and admin

## Example: Booking Assignment
- Express jobs: assign to nearest on-duty cleaner
- Scheduled: enforce partner rest windows, SLA
- Subscription: recurring slots, auto-reassignment if unavailable

## Example: Auth Flow
- OTP sent → challengeId issued → verify with phone+otp+challengeId → tokens issued

---
For more, see `architecture/system-overview.md` and related flow docs.
