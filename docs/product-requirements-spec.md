# PushBackLog — Product Requirements Spec

> **Status**: Draft — requirements actively being gathered; core decisions being confirmed  
> **Last updated**: 2026-04-15

---

## Table of Contents

1. [Vision & Goals](#1-vision--goals)
2. [Domains & Branding](#2-domains--branding)
3. [Core Concepts](#3-core-concepts)
4. [Tenancy & Multi-tenancy](#4-tenancy--multi-tenancy)
5. [Users & Roles](#5-users--roles)
6. [Backlog Management](#6-backlog-management)
7. [Backlog Refinement](#7-backlog-refinement)
8. [AI Personas](#8-ai-personas)
9. [AI Workers & Autopilot Execution](#9-ai-workers--autopilot-execution)
10. [Git Integration](#10-git-integration)
11. [Subscription & Feature Gating](#11-subscription--feature-gating)
12. [Integrations](#12-integrations)
13. [Open Questions](#13-open-questions)
14. [Out of Scope (for now)](#14-out-of-scope-for-now)

---

## 1. Vision & Goals

### Vision

PushBackLog turns a messy backlog into a continuous stream of completed work — autonomously.

Teams connect their existing backlog tools, configure their AI workforce (personas with defined skills and priorities), and let the platform progressively shape vague tickets into well-defined, self-contained tasks that AI workers can execute in the background against real codebases.

### Primary Goals

- Reduce the cost of turning a backlog item into shipped code.
- Keep humans in the loop for shaping/refinement; remove them from repetitive execution.
- Support any team size — from solo indie devs to enterprise engineering orgs.
- Meet teams where they are — work with Jira, Monday, or the platform's own backlog.

### Success Metrics

> TBD — to be defined once MVP is launched and instrumented.

### MVP Scope (confirmed)

The minimum viable product consists of three things and nothing else:

1. **Native backlog** — tenants manage work items directly in PushBackLog. No external tool integrations in v1.
2. **Manual refinement** — human users refine items with AI-assisted enrichment until they reach a readiness threshold.
3. **AI persona autopilot execution** — refined items are dispatched to a persona, which executes the work and raises a PR.

External backlog integrations (Jira, Monday, etc.) are post-MVP.

### PushBackLog is its own first client

**Confirmed**: Once the platform is functional enough to manage a backlog and dispatch work, PushBackLog's own continued development will be managed through itself. This means:

- The platform's backlog, personas, and projects are real production data, not a demo.
- Dogfooding begins as early as possible — ideally before the MVP is feature-complete.
- Any friction encountered while using the tool on itself is a first-class bug or missing feature.
- This accelerates development and validates the product against a real, demanding use-case from day one.

---

## 2. Domains & Branding

Six domain names are registered under the `pushbacklog` base:

| Domain | Intended Use |
|--------|-------------|
| pushbacklog.app | Primary product / app entrypoint |
| pushbacklog.com | Marketing / landing pages |
| pushbacklog.ai | AI-focused marketing angle |
| pushbacklog.work | Work / team-focused angle |
| pushbacklog.tech | Developer / technical audience |
| pushbacklog.io | Developer / startup audience |

> **Confirmed**: Audience-segmented. **pushbacklog.com** is the marketing and landing site. **pushbacklog.app** is the product. The remaining domains (.ai, .work, .tech, .io) redirect to `.com` or `.app` as contextually appropriate.

---

## 3. Core Concepts

| Concept | Description |
|---------|-------------|
| **Tenancy** | An isolated customer account. All data, config, users, and AI personas are scoped per tenant. |
| **Backlog** | A prioritised list of work items, sourced from an integrated tool or managed natively. |
| **Work Item** | A unit of work in the backlog. May map 1:1 to a Jira ticket, a Monday item, etc. |
| **Refinement** | The process of enriching, splitting, and contextualising work items until they are AI-executable. |
| **Persona** | An AI worker with a defined skill set, role, and priorities — configured per client or per project. |
| **Autopilot Run** | A background execution in which a Persona works through a refined task on a codebase. |
| **Project** | A codebase or deliverable within a tenancy against which Personas execute work. |

---

## 4. Tenancy & Multi-tenancy

### Requirements

- Each tenant is fully isolated: data, configuration, users, integrations, and personas are not shared across tenants.
- Tenants are identified by a unique slug or ID.
- Tenants may have one or more **Projects**.
- Backlog source is configured at the tenancy level (default) but may be overridden per Project.
- Feature availability is governed by the tenancy's active **subscription tier** (see §11).

### Tenant Configuration

> To be expanded. Possible config items:
- Backlog source and credentials
- Default git provider / org
- AI persona roster
- Notification and webhook settings
- Branding / white-label options (if applicable)

### Compliance

**Confirmed**: GDPR and SOC 2 Type II are both targets — built in from the start, not retrofitted. Implications:

- Data erasure and tenant offboarding must be a first-class operation.
- Personal data must be identifiable and deletable on request.
- Audit logs are mandatory for all administrative actions and execution runs.
- Data residency options should be considered in the deployment architecture.
- SOC 2 controls (access control, logging, change management, incident response) are design inputs, not afterthoughts.

---

## 5. Users & Roles

### Requirements

- A tenancy supports **multiple human users**.
- Users authenticate to the platform; their access is scoped to their tenancy.
- Role-based access control (RBAC) is required.

### Proposed Roles (draft)

| Role | Description |
|------|-------------|
| **Owner** | Full control; manages billing, users, and tenant settings. |
| **Admin** | Manages users, projects, personas. Cannot manage billing. |
| **Member** | Participates in refinement, reviews AI runs, manages own work items. |
| **Viewer** | Read-only access to backlog and run results. |

> **Confirmed**: Project-level role overrides are supported. A Member can have Admin rights on one or more specific projects without being a tenant-wide Admin.

---

## 6. Backlog Management

### Backlog Sources

Backlog source is configurable per tenancy (with optional per-project override):

| Source | Notes |
|--------|-------|
| **Jira** | Via Jira REST API / OAuth. |
| **Monday.com** | Via Monday API. |
| **Other tracking tools** | Generic integration pattern TBD (e.g. Linear, Trello, GitHub Issues, Azure DevOps). |
| **Self-hosted / native** | PushBackLog manages the backlog internally — no external tool required. |

### Backlog Item Fields

> To be defined. Minimum set likely includes:
- Title / summary
- Description / acceptance criteria
- Priority
- Status / stage
- Assignee (human or persona)
- Labels / tags
- Linked project
- Estimated effort
- Refinement score / readiness indicator

### Backlog Views

> To be defined. Likely includes:
- Prioritised list view
- Kanban board view (for native backlog)
- Refinement queue (items flagged as ready for AI execution)

---

## 7. Backlog Refinement

Refinement is the core workflow that transforms raw backlog items into AI-executable tasks.

### Refinement Goals

- Ensure sufficient context exists for an AI worker to complete the task without human intervention.
- Break large items into smaller, atomic work units.
- Attach relevant codebase context (file paths, existing patterns, dependencies).
- Define clear acceptance criteria and test conditions.

### Refinement Process (draft)

1. **Triage** — Assign items to a refinement queue.
2. **Enrich** — AI-assisted suggestions to fill in missing context (description, AC, affected code areas).
3. **Split** — Decompose epics/stories into atomic tasks.
4. **Score** — Assign a readiness score indicating how close an item is to being AI-executable.
5. **Approve** — Human approves item for autopilot execution.

### Readiness Score

> **Confirmed**: Flexible and configurable per tenant, with optional project-level override. The platform provides sensible defaults (a checklist-driven score is the recommended default). The specific model — numeric score, named checklist, or hybrid — is a tenant-level configuration.

---

## 8. AI Personas

### Overview

A **Persona** is a named AI worker with a defined identity, skill set, and set of priorities. Personas are configured at the tenancy level and optionally specialised per Project.

### Persona Attributes (draft)

| Attribute | Description |
|-----------|-------------|
| **Name** | Human-readable identifier (e.g. "Alex — Senior Backend Engineer"). |
| **Skills** | Defined capabilities: languages, frameworks, domains (e.g. TypeScript, React, API design). |
| **Priorities** | What this persona optimises for: correctness, speed, test coverage, security, etc. |
| **Role/Archetype** | e.g. Backend Engineer, QA Engineer, DevOps, Technical Writer. |
| **Project scope** | Which projects this persona is available for. |
| **Constraints** | Guardrails: what the persona may/may not modify; branch conventions; PR etiquette. |
| **Tone / style guide** | Code style, commit message format, PR description format. |

### Persona Management

- Personas are created and managed by Admins/Owners.
- A persona can be assigned to a work item (or auto-assigned based on skill match).
- Multiple personas may collaborate on a single task (to be defined).

---

## 9. AI Workers & Autopilot Execution

### Overview

Once a work item is refined and approved, it can be dispatched to an AI worker (persona) for autonomous execution in the background.

### Execution Flow (draft)

1. Refined task is dispatched to an available persona.
2. Persona clones / checks out the relevant codebase (via git).
3. Persona reads context: task description, AC, linked files, codebase patterns.
4. Persona executes work: writes/modifies code, runs tests, fixes failures, iterates.
5. Persona opens a PR (or equivalent) with changes and a description.
6. Run result is surfaced back in PushBackLog for human review.

### Execution Modes

| Mode | MVP? | Description |
|------|------|-------------|
| **Autopilot** | Yes | Fully autonomous; persona executes and raises a PR without intervention. |
| **Supervised** | Yes | Persona executes in steps, pausing for human approval at configurable checkpoints. Included in MVP to help early users build trust with AI workers. |
| **Draft** | Post-MVP | Persona produces a plan/outline only; human reviews before any execution begins. |

### Run Management

> To be defined. Likely includes:
- Run history per task / per project
- Logs and audit trail of what the persona did
- Diff viewer for output
- Approval / rejection workflow for PRs raised by personas

---

## 10. Git Integration

### Access Strategy

**MVP**: GitHub OAuth via **[GitHub Apps](tech/github-apps.md)** for repository selection and access. No manual SSH key management required from the user.

- The user installs the PushBackLog GitHub App on their account or organisation.
- During installation they select which repositories PushBackLog may access.
- The platform receives short-lived **installation access tokens** (scoped to selected repos) which are used for all git operations over HTTPS.
- Tokens are refreshed automatically; no long-lived credentials are stored.
- No SSH key generation, distribution, or enrollment is needed on the user's side.

**Why GitHub Apps over plain OAuth (`repo` scope)**:

| | GitHub Apps | OAuth (`repo` scope) |
|---|------------|---------------------|
| Token scope | Repo-specific, installation-scoped | Entire account |
| Token lifetime | Short-lived (1h), auto-refreshed | Long-lived until revoked |
| Org-level access | Fine-grained, admin-installable | Broad |
| Webhook delivery | Built-in | Requires separate setup |
| Auditability | App appears in repo audit log | User appears in log |

**Future providers** (post-MVP): GitLab and Bitbucket use OAuth Apps rather than a GitHub App model, but the HTTPS token-based git operation pattern is the same. The access strategy layer is designed so additional providers slot in without changing the core execution engine.

**SSH key management**: deferred indefinitely. If a future use-case arises (e.g. a self-hosted git server without OAuth), the service will generate and manage keypairs internally and issue public keys for enrollment — but this is not an MVP concern.

### Repository Connection Flow (MVP)

1. Tenant admin connects their GitHub account via the PushBackLog GitHub App install flow.
2. They select the repositories to grant access to.
3. PushBackLog stores the installation ID per tenancy (not a raw token).
4. When a Persona needs to operate on a repo, the platform exchanges the installation ID for a fresh short-lived token on demand.
5. All git operations (clone, branch, commit, push, open PR) use HTTPS with that token.

### Requirements

- Personas operate on short-lived branches, never directly on main/protected branches.
- Branch naming convention is configurable per project.
- PR/MR descriptions are written by the Persona according to its configured tone/style guide.
- The platform must handle webhook events from GitHub (PR merged, PR closed, checks passed/failed) to update run status in realtime.

### Open Items

- How large monorepos are handled (partial checkouts, context windowing).
- Whether repo-level fine-grained PATs are a useful fallback for power users who don’t want to use the GitHub App.

---

## 11. Subscription & Feature Gating

### Overview

Feature availability is governed by the tenancy's active subscription tier. Specific tiers and limits are TBD but the gating mechanism must be built into the platform from the start.

### Likely Gating Dimensions (draft)

| Dimension | Example |
|-----------|---------|
| **Integrations** | Jira/Monday integrations only on paid tiers. |
| **Persona provisioning** | Starter library of pre-built, customisable personas provided by the platform. Tenants can also build fully custom personas from scratch. | High | Resolved |
| **Autopilot runs** | Monthly run quota or concurrent run limit. |
| **Projects** | Number of projects per tenancy. |
| **Users** | Seat limits. |
| **Advanced features** | e.g. supervised mode, custom persona skills, white-label. |

### Proposed Tiers (placeholder)

> Tiers and pricing are TBD. Names and structure are illustrative only.

| Tier | Target |
|------|--------|
| **Free Trial** | Time-limited evaluation; no credit card required at sign-up. No permanent free tier. |
| **Starter** | Small teams. |
| **Pro** | Growing teams with multiple projects. |
| **Enterprise** | Large orgs; custom limits, SLAs, SSO, white-label. |

---

## 12. Integrations

| Integration | Category | MVP? | Priority | Notes |
|-------------|----------|------|----------|-------|
| [GitHub (GitHub App)](tech/github-apps.md) | Git provider | Yes | High | GitHub App install flow; installation access tokens for HTTPS git ops + webhooks |
| GitLab | Git provider | No | Medium | OAuth App; same HTTPS token pattern |
| Bitbucket | Git provider | No | Low | OAuth App |
| Jira | Backlog source | No | High | Post-MVP; OAuth + REST |
| Monday.com | Backlog source | No | High | Post-MVP; Monday API |
| Linear | Backlog source | No | Medium | Post-MVP |
| GitHub Issues | Backlog source | No | Medium | Post-MVP; native to GitHub App integration |
| Trello | Backlog source | No | Low | Post-MVP |
| Azure DevOps | Backlog source | No | Low | Post-MVP |
| Slack | Notifications | No | Deprioritised | Queue management and run alerts are handled in-app. Slack integration may be revisited as a user-facing notification option post-MVP, not as an ops tool. |
| Webhooks (generic) | Notifications/events | No | Medium | |

---

## 13. Open Questions

Resolved decisions are kept here for traceability.

| # | Question | Decision | Status |
|---|----------|----------|--------|
| 1 | Domain strategy? | .com = marketing/landing; .app = product; others redirect | ✅ Resolved |
| 2 | MVP scope? | Native backlog + manual refinement + autopilot execution. No external integrations v1. | ✅ Resolved |
| 3 | White-label / OEM offering planned? | | Open |
| 4 | Persona provisioning model? | Platform starter library + fully custom per tenant | ✅ Resolved |
| 5 | AI model provider strategy? | Platform-provided on paid tiers; BYOK available throughout | ✅ Resolved |
| 6 | Persona execution sandbox? | [AWS ECS Fargate](tech/fargate-ecr.md) — ephemeral task per run, [VPC](tech/vpc-iam.md)-isolated, per-task [IAM](tech/vpc-iam.md) role | ✅ Resolved |
| 7 | Real-time collaboration on refinement (multiple humans simultaneously)? | | Open |
| 8 | Compliance requirements? | GDPR + SOC 2 Type II from day one — built in, not retrofitted | ✅ Resolved |
| 9 | Public developer API? | Not in MVP; internal API designed to be openable later | ✅ Resolved |
| 10 | Secrets storage and rotation? | [AWS Secrets Manager](tech/secrets-manager.md); injected via [Fargate](tech/fargate-ecr.md) task [IAM](tech/vpc-iam.md) role at runtime. [GitHub App](tech/github-apps.md) private key auto-refreshed. | ✅ Resolved |
| 11 | Project-level role overrides? | Yes — a Member can be Admin on a specific project | ✅ Resolved |
| 12 | Readiness score model? | Flexible and configurable per tenant / per project | ✅ Resolved |
| 13 | Supervised mode in MVP? | Yes — included alongside autopilot | ✅ Resolved |
| 14 | Git provider strategy? | GitHub App (MVP); provider-agnostic HTTPS token pattern for future providers. SSH key management deferred. | ✅ Resolved |
| 15 | Deployment target: Full-AWS or Digital Ocean? | Full-AWS | ✅ Resolved |
| 16 | Authentication provider? | [Clerk](tech/clerk.md) — social logins (GitHub OAuth primary), Organizations = tenants, pre-built React UI | ✅ Resolved |
| 17 | Multi-region / GDPR data residency? | Single region (us-east-1) for MVP; EU + APAC regions as paid data-residency option post-MVP. GDPR compliance via AWS DPA/SCCs does not require EU hosting. | ✅ Resolved |

---

## 14. Out of Scope (for now)

- **Mobile application** — [React Native + Expo](tech/react-native-expo.md) is the confirmed stack _if_ mobile ships; the API and realtime layer are being designed with mobile as a first-class future consumer from day one. Not in MVP scope, but not excluded.
- Desktop / Electron client
- Real-time pair programming with personas
- Persona-to-persona communication
- Self-hosted / on-premise deployment

> Items may be moved in-scope as requirements evolve.
