---
name: auth-blueprint
description: Implement or extend backend authentication, sessions, role checks and resource ownership in any stack. Use for account APIs, protected endpoints and access policies. Skip for purely visual login forms.
---

# Authentication and authorization blueprint

When invoked, implement the requested scope in the target repository and verify it. For a new backend with no narrower request, deliver all seven account operations below and enforce access policies on existing business operations. This file is self-contained. No original application, particular framework, database, token format or hosted service is required.

## Start with the target project

1. Read repository instructions, entry points, routes, account models, migrations, validation, error handling, configuration and tests. Find every way to reach protected data, including non-HTTP handlers.
2. Reuse existing identity, persistence and session mechanisms. If an identity provider owns credentials, delegate password operations to it and map its verified subject to a local account. Avoid a second password store. Preserve existing client contracts unless a change is requested.
3. Build a small access matrix covering operation, identity requirement, allowed roles, resource scope and returned fields. Derive permissions from existing business rules. Default new accounts to the least privileged member role. Leave uncertain privileges denied and report them. Never infer administrator access from registration order or a client field.
4. For an empty project use the defaults below. Follow the target runtime and project conventions. Ask only if a missing decision blocks implementation or changes an existing trust boundary. Do not require the user to restate these flows.

## Choose current, compatible libraries and features

1. Inspect the project's runtime, framework, package manifests, lockfiles, peer dependencies, CI and deployment targets. Record the versions actually in use and any support constraints.
2. Before selecting or upgrading a library, browse the official release notes, compatibility matrix and security advisories. Check the official package registry for the latest stable release. When an API, default or behavior is uncertain, open the official documentation for the exact version you will use. Check migration guides for breaking changes. Never rely on a search snippet or assume the latest documentation matches the installed version.
3. Prefer the latest stable, supported library version compatible with the project. Use its newest relevant stable features when they improve security, maintainability or correctness. For example, confirm that a new session API supports the deployed runtime and preserves revocation behavior before adopting it. Avoid deprecated APIs and preview features by default.
4. Keep changes within the task. Reuse a suitable existing library and update it when needed. If the newest release requires an unrelated platform migration, choose the newest supported compatible release and explain the constraint. If no safe compatible release exists, flag the blocker and propose a migration. Do not silently select a vulnerable version.
5. Use the project's package manager, update the lockfile where applicable and review the dependency diff. Run compatibility checks, the build and affected authentication tests. Report the versions chosen, reasons for any constraints, links to the official sources consulted and remaining uncertainty. If browsing is unavailable, use installed documentation and local checks, and identify what you could not verify before claiming a version is current.

## Separate responsibilities

Keep these boundaries even when several live in one file.

| Boundary | Responsibility |
| --- | --- |
| Request handler | Parse, validate and allowlist fields. Select the policy and serialize a safe response. |
| Account operations | Coordinate registration, login, profile changes and password changes. |
| Credential and session adapters | Verify passwords, issue and validate credentials, expire and revoke sessions. Use maintained security primitives. |
| Identity resolver | Convert verified credentials into a request-scoped principal using current account state. |
| Policy and domain logic | Check the action, roles, tenant and ownership before reading or changing data. |
| Storage | Enforce uniqueness, scoped queries, atomic updates and expiry cleanup. |

Inject time and credential generation where practical so tests can control expiry and concurrent attempts.

### Minimum persistent state

- Account stores a stable ID, display name, unique normalized email, password verifier or external identity reference, role and timestamps. Include account status if supported. Enforce uniqueness in storage, including concurrent writes.
- Session stores a unique random lookup ID, account ID, verifier for the entire high-entropy renewal secret, creation and absolute expiry times, and revocation state. Index account and expiry. Support independent sessions on different devices. A lookup ID alone proves nothing.
- Principal contains the verified account ID, current role and any required membership scope. Keep session identity available internally. Return only approved profile fields such as ID, name, email, role and timestamps to the account owner.

For server-managed sessions, a single opaque credential can represent the session. Map renewal to the existing session mechanism. For separate access and renewal credentials, use the contract below. Keep raw credentials out of persistent application records and logs.

## Implement the account contract

Use these HTTP paths and field names for a new API. Map them to equivalent commands for other transports. Trim names, reject blanks, apply one email normalization rule across all operations and preserve password input exactly. Reject unexpected fields, especially role, owner ID and account status.

| Operation | Required proof and input | Successful result |
| --- | --- | --- |
| POST /auth/signup | Public, name, email, password | 201 with id, name and email. Sign-in is separate. |
| POST /auth/signin | Public, email and password | 200 with loggedInUser and session credentials |
| POST /auth/refresh | refreshTokenId and refreshToken | 200 with newAccessToken and replacement renewal credentials if rotated |
| POST /auth/signout | refreshTokenId and refreshToken | 200 after ending that session |
| GET /auth/me | Valid access credential, any role | 200 with current safe profile |
| PATCH /auth/profile | Valid access credential and at least one of name or email | 200 with updated safe profile |
| PATCH /auth/password | Valid access credential, currentPassword and newPassword | 200 with a fresh session |

For a token response the session fields are accessToken, refreshToken and refreshTokenId. For cookie sessions issue credentials via protected cookies and omit them from response bodies. Renewal and sign-out must work after access expiry with valid renewal proof.

### Account and session rules

1. **Sign up.** Validate new passwords against the project policy. For password-only projects without a policy, use a 15-character minimum, support at least 64 characters and reject common or compromised passwords. Use a maintained adaptive password hashing facility with unique salts and no silent truncation. Assign the default role on the server. Map duplicate email to conflict where account disclosure is acceptable.
2. **Sign in.** Apply rate limits by account and source. Verify the password using the established verifier. Use equivalent work for unknown accounts and one generic failure for unknown, disabled or incorrect credentials. Persist a new independent session before returning credentials.
3. **Resolve access.** Accept one credential from the configured transport. For bearer access require one well-formed Authorization header. Verify integrity, access purpose, subject format and expiry. For signed tokens pin allowed algorithms and trusted keys, issuer and audience. Separate access and renewal purposes and keys. Bind access to the session and check that it is active and belongs to the subject. Reload the current account and memberships. Reject deleted or inactive accounts. Ignore stale role claims.
4. **Renew.** Load the session by lookup ID. Check expiry, revocation, full secret verifier and active account. For signed renewal tokens also verify signature, purpose, subject and session binding. Issue access from current identity. For new token APIs rotate renewal secrets atomically with a conditional write so only one concurrent request succeeds. Return the replacement pair together. Reject reused credentials. Preserve the absolute session deadline.
5. **Sign out.** Verify renewal proof before revoking the matching session. Clear client cookies where applicable. Leave other sessions untouched. Clean up expired records separately. Enforce expiry during validation even if cleanup has never run.
6. **Edit profile.** Derive the target ID from the principal. Update only supplied allowed fields. For login email changes require recent authentication and verify the new address before switching it. Preserve the old address on failure. Handle uniqueness races.
7. **Change password.** Verify the current secret and reject an unchanged or invalid replacement. In one atomic operation conditionally update the verifier against the version checked, revoke every previous session and create one replacement for the caller. Release credentials only after commit. Prevent a concurrent login using the old verifier from creating a surviving session by checking the same account version at session creation.

## Enforce authorization on every entry point

Apply an explicit operation policy. Resolve an operation override before a group default. Reject missing policies and empty role lists. An authenticated operation open to any role must say so explicitly.

| Policy | Example from commerce | Rule |
| --- | --- | --- |
| Public | Category browsing | Expose only public fields |
| Optional identity | Product browsing | Missing credential permits guest access. Invalid supplied proof fails. |
| Authenticated | My profile | Any active account |
| Owner | Addresses and cart | Restrict to the current account |
| Any allowed role | Category changes | Admin or seller |
| Restricted role | Dashboard and collection changes | Admin only |

Use these examples to infer the pattern. Introduce commerce roles only where the target domain needs them. A role never implies an ownership bypass without a specific grant.

~~~text
policy = operation.policy or group.policy or DENY
reject DENY or invalid policy
if public: run public action without trusting caller identity
if optional and credential absent: run guest action
otherwise:
    principal = resolveVerifiedIdentity(credential)
    require policy permits principal for this action
    scope = authorizedScope(principal, action)
    execute action within scope and project allowed fields
~~~

For an owned address, fetch or modify where ID equals the requested ID AND owner equals the principal ID. Include verified tenant membership when applicable. Apply the same scope to lists, counts, exports, nested records and bulk writes. Assign ownership on creation from the principal. Check affected rows. Never rely on hidden UI controls. Keep these checks in shared application logic so alternate handlers cannot skip them.

## Configure and operate

- Use one configurable short access lifetime for sign-in, renewal and password change. Start with 15 minutes for access and seven days for the absolute session limit. Cap access at the session deadline. Validate configuration at startup and fail closed on missing keys or invalid durations.
- Require encrypted transport. For browser cookies use Secure, HttpOnly, appropriate SameSite settings and forgery protection for state changes. Restrict credentialed origins. Keep secrets out of URLs, examples, analytics, logs and error messages. Disable caching of credential responses.
- Return 400 for malformed input, 401 for failed authentication, 403 for insufficient permission, 404 for absent or concealed out-of-scope objects, 409 for allowed uniqueness conflicts and 429 for throttling. Follow existing error envelopes. Record security events with safe identifiers, action, time and outcome.
- Keep elevated role assignment behind an explicit privileged workflow. Audit changes and enforce current permissions on the next request. Add recovery, multifactor login or external sign-in only when in scope.

## Verify before handing off

Run real handler and persistence tests alongside unit tests. Use separate accounts A and B, two sessions for A, a privileged account and a guest.

- Exercise all seven successful operations. Confirm safe response fields and absence of password verifiers and renewal secrets outside the designated credential delivery channel.
- Test simultaneous duplicate registration, incorrect login, injected role or owner fields, blank profile changes and conflicting email changes.
- Test missing, malformed, expired, wrong-purpose and revoked credentials. Verify optional access distinguishes missing from invalid proof. Remove an account and demote a role while access is still live.
- Prove B cannot list, read, change or delete A's records. Check denied writes leave data unchanged. Test each allowed role, a disallowed role, group defaults and operation overrides.
- Test mismatched renewal ID and secret, expiry at the exact deadline, concurrent renewal and replay. Sign out A's first session and verify the second still works.
- Test wrong current password, unchanged password, successful replacement and transaction rollback. Verify old credentials fail after success and prior sessions survive rollback.
- Run the project's build, checks and relevant integration suite. Report changed files, migration and configuration steps, access matrix, client behavior, tests run and any unverified paths. Never claim a test passed without running it.

## Design provenance

Adapted from the ecom NestJS backend's account operations, access guard, optional identity guard, role metadata, live account lookup and owner-scoped address queries. The original issues seven-day access credentials in token pairs and 15-minute access credentials on refresh. It reuses the renewal credential and checks access without consulting session revocation. The consistent lifetime, rotation and immediate session checks above are deliberate defaults for new projects. Coordinate client changes before introducing rotation into an existing API.

For further review see OWASP guidance on [authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html), [session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) and [authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).
