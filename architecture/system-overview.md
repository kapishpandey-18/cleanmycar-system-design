# System Overview

CleanMyCar operates as a monorepo-style platform where experience apps and backend services share common tooling yet deploy independently. The conceptual structure:

```
cleanmycar
├── apps
│   ├── user-app           # Car owner experience
│   ├── partner-app        # Cleaning/Detailing/Workshop portals
│   └── admin-dashboard    # Internal ops console
└── services
    └── api                # Node.js + MongoDB domain modules
```

## Core Responsibilities
- **User App:** Booking creation, subscription upgrades, payment capture, wallet balance, and push-notification consent.
- **Partner App:** Job queue, availability management, KYC submission, payouts, and performance metrics across cleaning, detailing, and workshop personas.
- **Admin Dashboard:** Unified view for partner approvals, booking escalations, SLA audits, and analytics dashboards.
- **Backend Services:** Modularized domains (Auth, Bookings, Partners, Admin, Payments) that expose REST endpoints, webhooks, and asynchronous events.

## Backend Modularization
- **Auth Module:** OTP challenges, token issuance, refresh rotation, policy enforcement, device metadata tracking.
- **Booking Module:** Pricing engines, slot orchestration, assignment strategy, lifecycle tracking.
- **Partner Module:** Onboarding, KYC verification, service catalog management, performance scoring.
- **Admin Module:** Role-based dashboards, audit trails, data exports, configuration toggles.

## High-Level Architecture Diagram
```mermaid
flowchart LR
  subgraph Clients
    U[User App]
    P[Partner App]
    A[Admin Dashboard]
  end

  subgraph Services/API
    AU[Auth]
    BK[Bookings]
    PT[Partners]
    AD[Admin]
  end

  subgraph Data
    MG[(MongoDB)]
    MQ[(Event Bus)]
  end

  U & P & A -->|HTTPS + JWT| AU & BK & PT & AD
  AU & BK & PT & AD --> MG
  BK & PT --> MQ --> P
```

This diagram conveys the trust boundaries: clients communicate with modular services through secured HTTPS, services coordinate through shared databases and messaging, and each service publishes events to drive real-time updates and audit trails.
