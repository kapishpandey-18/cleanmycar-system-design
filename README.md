# CleanMyCar System Architecture

CleanMyCar is a multi-surface mobility-care platform that connects car owners with trusted cleaning, detailing, and workshop partners, while providing the operations team with a full-suite admin dashboard. This repository is intentionally documentation-only and exists to help recruiters, architects, and collaborators review the public-facing system design. The production source code and infrastructure definitions are private while the product is prepared for upcoming launches.

## What Lives Here
- End-to-end architecture narratives covering client applications and backend services
- Authentication, booking, and partner onboarding flows
- Sample API contracts for discussion purposes
- Diagram and screenshot placeholders that will be populated with redacted assets

- **User App (Car Owners):** A React + Capacitor-based experience focused on frictionless booking, plan management, and wallet integration, deployable as a cross-platform mobile app.
- **Partner App:** Tailored React + Capacitor clients for Cleaning Associates, Detailing Vendors, and Workshop Providers to manage their jobs and earnings, also delivered as cross-platform mobile apps.
- **Admin Dashboard:** An internal React dashboard where operations teams review analytics, approve partners, and monitor bookings.
- **Backend Services:** Node.js + Express services organized into modules (Auth, Bookings, Partners, Admin) backed by MongoDB and secured with JWT-based access/refresh tokens.

- **Frontend:** React, Capacitor (for User/Partner apps), TypeScript, TanStack Query, modern UI tooling
- **Backend:** Node.js, Express, modular service boundaries, messaging hooks
- **Database:** MongoDB Atlas with managed backups and regional failover
- **Security:** OTP-based challenge flows, JWT access/refresh layers, admin audit policies

All implementation details that could expose sensitive IP, credentials, or deployment topologies remain private in the production repositories, but this documentation mirrors how the real platform is engineered.
