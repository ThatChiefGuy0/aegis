CP-AUTH — Better Auth Integration Plan

Project information

Property	Value
Upstream	better-auth/better-auth
Repository	https://github.com/better-auth/better-auth
Inspected source version	1.7.32
License	MIT
Integration strategy	Upstream dependency
Target infrastructure	Cloudflare Workers and D1
Public domain	auth.cruciblepvp.me
Status	Selected — Integration deferred

Objective

Replace the custom Aegis authentication engine with Better Auth while retaining CruciblePvP-specific functionality, branding and infrastructure.

Minimize custom authentication code and preserve compatibility with upstream security updates.

01 — Upstream preservation

* Preserve the original MIT license and copyright notice.
* Do not modify the upstream authentication engine.
* Select a supported stable release when integration begins.
* Record the exact upstream version, commit and dependency lockfile.
* Establish a security update procedure.

02 — Cloudflare integration

* Configure Better Auth for Cloudflare Workers.
* Connect the native D1 database adapter.
* Configure Node.js compatibility.
* Configure authentication secrets.
* Configure trusted origins.
* Configure production cookies.
* Configure Cloudflare client IP handling.
* Generate and apply the required database schema.
* Verify Cloudflare Free runtime compatibility.

03 — Authentication configuration

Evaluate and configure the official Better Auth capabilities required by CruciblePvP:

* Email OTP.
* Passwordless authentication.
* Passkeys and WebAuthn.
* Two-factor authentication.
* Recovery codes.
* Session management.
* Session revocation.
* Administrative authorization.
* Account management.
* Rate limiting.

Prefer official plugins over custom implementations.

Verify that the selected plugins satisfy the required authentication and MFA policies before enabling them.

04 — CP-EMAIL integration

Connect Better Auth’s email delivery callbacks to the existing CP-EMAIL service.

Preserve:

* Existing CruciblePvP email templates.
* Authentication email budgets.
* Service-binding authentication.
* Idempotency.
* Delivery error handling.
* Existing email infrastructure.

Do not create a second email service.

05 — CruciblePvP branding

Reuse suitable frontend components from the existing Aegis Web implementation.

Adapt:

* Login.
* Registration.
* Account settings.
* Security settings.
* Account recovery.
* Minecraft connection approval.

Replace custom authentication API calls with Better Auth client integrations.

Preserve the CruciblePvP dark and gold visual identity.

06 — Minecraft integration

Implement a separate integration layer for functionality not provided by Better Auth:

* Permanent Minecraft identity mapping.
* Premium UUID verification.
* Non-premium account association.
* Premium username reservation.
* Username change handling.
* Browser-based Minecraft authentication.
* Proxy/backend authorization.
* Connection approval.
* Single-use authentication tickets.
* Minecraft session revocation.

Review and selectively reuse suitable components from the existing Aegis implementation.

Do not place Minecraft-specific functionality inside the upstream Better Auth source.

07 — Existing Aegis preservation

Archive the current Aegis implementation.

Retain:

* Authentication requirements.
* Security research.
* Minecraft integration concepts.
* Frontend components.
* CP-EMAIL integration code.
* Relevant regression tests.
* Deployment documentation.

Review these components before reuse.

Do not automatically migrate the existing custom authentication database schema.

08 — Verification before deployment

When integration resumes:

* Verify upstream security advisories.
* Verify dependency licenses.
* Execute local authentication tests.
* Verify Cloudflare runtime resource consumption.
* Test email delivery integration.
* Test passkeys and MFA.
* Test account recovery.
* Test Minecraft identity association.
* Test concurrent authentication requests.
* Verify production configuration.

Production deployment requires separate approval.

Current closure criteria

* Upstream project selected.
* Source archive inspected.
* MIT license confirmed.
* Integration requirements documented.
* Existing Aegis implementation preserved.
* Remaining implementation explicitly deferred.

Current status: SELECTION_COMPLETE / INTEGRATION_DEFERRED

No production-readiness claim is made.
