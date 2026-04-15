# Clerk

## What it is

Clerk is a complete authentication and user management platform. It provides hosted sign-in/sign-up flows, pre-built React components, session management, and a backend SDK for verifying tokens — removing the need to build and maintain any authentication infrastructure yourself.

Key features relevant to PushBackLog:

- **Social logins (OAuth)**: GitHub, Google, and other providers configured with a few clicks. No custom OAuth flow code required.
- **Organizations**: Clerk's built-in multi-tenancy primitive. An Organization has members, roles, and metadata. This maps directly to PushBackLog's tenant concept.
- **Pre-built React components**: `<SignIn>`, `<SignUp>`, `<UserButton>`, `<OrganizationSwitcher>` — fully styled, customisable, and accessible. Zero auth UI to build.
- **JWT issuance**: Clerk issues short-lived JWTs for authenticated sessions. The backend verifies these using Clerk's public JWKS endpoint — no database lookup required for most auth checks.
- **Webhooks**: Clerk fires webhooks on user created/deleted, org created/deleted, membership changed. These are used to sync Clerk's user/org state into PushBackLog's DynamoDB tables.
- **Magic links + passkeys**: passwordless login options out of the box.
- **Enterprise SSO (SAML/OIDC)**: available on Clerk's Enterprise plan — each org can have its own IdP without any architectural change on the PushBackLog side.
- **Generous pricing**: free tier covers the early stages; MAU-based pricing scales proportionally.

## Useful links

- [Clerk documentation](https://clerk.com/docs)
- [Clerk + React quickstart](https://clerk.com/docs/quickstarts/react)
- [Clerk Organizations](https://clerk.com/docs/organizations/overview)
- [Clerk JWT verification (backend)](https://clerk.com/docs/backend-requests/handling/manual-jwt)
- [Clerk webhooks](https://clerk.com/docs/integrations/webhooks/overview)
- [Clerk + Fastify integration](https://clerk.com/docs/references/backend/overview)
- [Clerk pricing](https://clerk.com/pricing)

## How it applies to PushBackLog

Clerk is the authentication provider for PushBackLog.

**Why Clerk over AWS Cognito**:
- Social logins (especially GitHub OAuth) are first-class in Clerk — the primary audience for PushBackLog is developers who already have GitHub accounts.
- Clerk Organizations replace the need to build a custom multi-tenancy layer on top of Cognito's user pools.
- Cognito's hosted UI is notoriously difficult to customise; Clerk's components are polished, well-designed, and themeable.
- No MFA setup, password hashing, or session management to implement or maintain.

**GitHub OAuth as primary login**: since PushBackLog requires a GitHub connection for git operations anyway, using GitHub as the primary social login reduces the number of OAuth consents a user must complete on signup.

**Auth flow**:
1. User signs in via Clerk (`<SignIn>` component on `pushbacklog.app`).
2. Clerk handles OAuth with GitHub, issues a session, and returns a short-lived JWT.
3. The React app attaches the JWT to every API request (`Authorization: Bearer <token>`).
4. Fastify verifies the JWT using Clerk's JWKS public key on every protected route — no database hit.
5. The decoded JWT payload includes `orgId` (= `tenantId`) and the user's `orgRole` — auth and tenant scoping in one token.

**Clerk → DynamoDB sync**:
- Clerk webhook (org created) → Lambda → create Tenant record in DynamoDB.
- Clerk webhook (user joined org) → Lambda → create User record in DynamoDB.
- Clerk webhook (user removed from org) → Lambda → update User record, trigger data cleanup if needed.
- This keeps Clerk as the source of truth for identity, and DynamoDB as the source of truth for application data.

**Note on Clerk's GitHub connection**: Clerk manages the GitHub OAuth token for authentication purposes. The PushBackLog GitHub App installation token (for git operations) is a separate credential managed independently via the GitHub App flow.
