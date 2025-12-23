# Authentication Flow

CleanMyCar relies on OTP-based authentication with challenge enforcement across all surfaces. Each login begins with a phone number verification, continues through a `challengeId`, and results in short-lived access tokens plus refresh tokens for renewal.

## Common Concepts
- **ChallengeId:** A unique identifier issued when an OTP is sent. Verification requests must include the `challengeId`, phone number, and OTP. Once validated, the challenge is marked as used or expired.
- **OTP Delivery:** SMS-based six-digit codes with strict resend and attempt limits. Codes are never returned via APIs.
- **Token Strategy:**
  - **Access Token:** JWT with `tokenType=ACCESS`, scoped to the surface (OWNER, PARTNER, ADMIN), short TTL (~15 minutes).
  - **Refresh Token:** JWT or opaque token tracked server-side, `tokenType=REFRESH`, longer TTL (8 hours to 30 days depending on surface). Only accepted on refresh/logout endpoints.

## Owner (User App) Flow
1. Owner enters mobile number and requests OTP.
2. Backend creates an OTP challenge (`surface=OWNER`, `purpose=LOGIN`) and sends the code.
3. Owner submits `phone + otp + challengeId`.
4. Auth service verifies challenge, ensures role from DB, and returns `{accessToken, refreshToken, ownerProfile}`.
5. Mobile client stores tokens securely (e.g., encrypted storage) and attaches access token to subsequent API calls. Refresh token is used only at `/v1/auth/owner/token/refresh`.

## Partner Flow
1. Partner app collects phone number (cleaning associate, detailing vendor, or workshop contact).
2. Upon OTP request, backend records partner metadata (partnerId, role) inside the challenge.
3. Verification requires the same triple (`phone, otp, challengeId`).
4. Success yields partner-scoped access token containing `partnerId`, `partnerType`, and permissions. Refresh tokens rotate more frequently to account for shared devices.
5. Partner app refreshes tokens through `/v1/auth/partner/token/refresh` and never passes refresh tokens in Authorization headers.

## Admin Flow
1. Admin enters phone number on the dashboard login.
2. Auth service validates against allowlist, issues challenge, and sends OTP.
3. Admin submits credentials with `challengeId`; verification enforces stricter attempt limits and IP/device logging.
4. Access token carries `role=ADMIN` or scoped permissions (analytics, support, ops). Refresh tokens have very short TTL and every refresh is audited.
5. Admin dashboard uses background refresh flows but surfaces forced logout when refresh fails, supporting rapid privilege revocation.

All flows share the same principles: immutable challenge enforcement, strict token typing, and server-side revocation to reduce attack surfaces.
