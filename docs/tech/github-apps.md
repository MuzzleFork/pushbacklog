# GitHub Apps

## What they are

A GitHub App is a first-class GitHub integration identity — separate from any user account — that can be installed on a user's personal account or an organisation. Once installed, the app can perform GitHub API actions on behalf of the installation (read/write code, create PRs, manage webhooks, etc.) using short-lived **installation access tokens**.

**Key GitHub App concepts**:

- **App registration**: a developer creates the app in GitHub's developer settings, defining its name, logo, permissions, and webhook URL. This produces an App ID and a private key (PEM file) used to sign JWTs.
- **Installation**: a GitHub user or org admin installs the app on their account or specific repositories. Each installation gets an **Installation ID**.
- **Installation access token**: the server acquires a short-lived token (1 hour, auto-refreshable) by signing a JWT with the app's private key and exchanging it at `/app/installations/{id}/access_tokens`. The token is scoped to the repositories selected during installation.
- **Permissions**: defined at app registration. Common permissions include `contents: write` (push code), `pull_requests: write` (open PRs), `metadata: read` (list repos), `webhooks: read`.
- **Webhooks**: the GitHub App receives real-time event notifications (PR opened, PR merged, push, issue commented) at the registered webhook URL, signed with a shared secret.

**GitHub App vs OAuth App vs personal access token (PAT)**:

| | GitHub App | OAuth App | PAT |
|--|-----------|-----------|-----|
| Identity | App identity (not a user) | App identity | Specific user |
| Token lifetime | 1 hour (auto-refresh) | Until revoked | Until revoked or expired |
| Scope | Per-installation (specific repos) | Per-user | User-wide |
| Rate limits | 5,000/hr per installation | 5,000/hr per user | 5,000/hr |
| Webhooks | Built-in per event type | Requires manual setup | None |
| SSH key mgmt | Not required | Not required | Not required |
| Secret exposed risk | Low (short-lived tokens) | Medium | High (long-lived) |

## Useful links

- [GitHub Apps documentation](https://docs.github.com/en/apps/overview)
- [Creating a GitHub App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps)
- [Installation access tokens](https://docs.github.com/en/rest/apps/apps#create-an-installation-access-token-for-an-app)
- [Authenticating as a GitHub App (JWT)](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app)
- [GitHub App webhooks](https://docs.github.com/en/webhooks/about-webhooks)
- [Octokit](https://github.com/octokit/octokit.js) — official GitHub API client for Node.js

## How it applies to PushBackLog

GitHub Apps is the git integration mechanism for PushBackLog. Tenants install the PushBackLog GitHub App on their GitHub organisation (or personal account) to authorise PushBackLog to act on their repositories.

**Connection flow**:

1. Tenant admin clicks "Connect GitHub" in PushBackLog settings.
2. PushBackLog redirects them to GitHub's App installation URL (`https://github.com/apps/pushbacklog/installations/new`).
3. The tenant admin selects which repositories to grant access to and approves.
4. GitHub redirects back to PushBackLog's callback URL with an `installation_id` query parameter.
5. PushBackLog stores the `installation_id` against the tenant record in DynamoDB.
6. No token is stored — only the `installation_id`.

**Token acquisition at execution time**:

When a persona execution task needs to perform git operations:
1. The task retrieves the PushBackLog App private key from AWS Secrets Manager.
2. It signs a JWT with the private key (App ID in the claim, 10-minute expiry).
3. It exchanges the JWT at the GitHub API for an installation access token scoped to the tenant's installation.
4. It uses the token for all git operations (clone, push, PR creation).
5. Token expires in 1 hour. If a run exceeds 1 hour, the task refreshes the token.

The private key (step 1) never leaves AWS Secrets Manager and is never present in application source code.

**Webhooks**: the GitHub App is configured to send webhook events (PR opened, PR merged, push) to PushBackLog's webhook endpoint. The endpoint verifies the `X-Hub-Signature-256` header using the webhook secret (also stored in Secrets Manager), then publishes the event to EventBridge.

**Why not SSH key management**: SSH keys require per-repo management, rotation tracking, and user-scoped credentials. Installation access tokens are scoped, ephemeral, and auto-refreshable — no rotation ceremony required.
