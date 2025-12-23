# Admin Dashboard

The Admin Dashboard is the command center for CleanMyCar’s operations, providing controlled access to partner approvals, booking oversight, analytics, and user management.

## Responsibilities
- **Partner Approval:** Review onboarding submissions, verify KYC documents, approve/ reject applications, and manage suspension or reinstatement.
- **Booking Oversight:** Monitor live job queues (express, scheduled, subscription, detailing, workshop), intervene during escalations, and reassign partners as needed.
- **Analytics & Reporting:** Visualize growth metrics, revenue trends, partner utilization, and SLA adherence. Export datasets for finance and strategy teams.
- **User Management:** Suspend or reinstate car owners/admins when fraud or compliance incidents occur; manage plan entitlements and wallet adjustments with full audit trails.

## Access Model
- Access restricted to allowlisted phone numbers and secured via OTP challenges with device fingerprinting.
- Admin roles (Support, Ops, Finance, Super Admin) determine visible modules and mutation permissions.
- Every critical action (approval, suspension, refund) is logged with actor identity, timestamp, and context.

## Audit & Compliance
- Actions funnel into immutable audit streams consumed by compliance tooling.
- Refresh tokens have short lifetimes to minimize risk on shared machines.
- Sensitive analytics data is masked when exported to keep customer data private.

By segregating admin capabilities from public surfaces and enforcing strong authentication, the dashboard maintains operational agility without sacrificing security.
