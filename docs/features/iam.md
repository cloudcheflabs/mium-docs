# Identity and Access Management

Mium includes a built-in IAM system that provides authentication, authorization, and access control for the platform. The model is intentionally close to AWS IAM so operators familiar with that vocabulary can land quickly.

## Authentication

- **Username + password** — basic authentication on `/auth/login`. Passwords are hashed; an admin-forced password change can be required on first login. HTTP `Basic` auth (username:password) is also accepted on any route.
- **JWT bearer tokens** — HMAC-SHA256 signed access tokens (`Authorization: Bearer <jwt>`) used on all API requests. TTL configurable via `mium.jwt.ttl.seconds`. Refresh available via `/auth/refresh`.
- **Access keys** — AWS-style `(accessKeyId, secretAccessKey)` pairs for programmatic / SDK access, with optional expiry. Each key also mints an `MTOK…` shorthand token usable as `Authorization: Token <mtok>`; the raw `AKIA…`/secret can also be presented via HTTP `Basic`.
- **STS** — short-lived credentials issued via `assume-role`-style endpoints for delegated, time-bounded access.
- **Federated identity (SSO)** — an account that lives in your identity provider rather than here: OIDC, SAML 2.0, or LDAP / Active Directory. It carries groups from your directory instead of having a user record on this cluster, and the policies attached to the mapped groups authorize it the same way. See [Single Sign-On](sso.md).

Passwords are stored as PBKDF2-HMAC-SHA256 hashes with a per-user salt.

A session token is bound to the account it was issued for (since 1.1.0):

- **Password change or reset** ends every session issued before it. The page that
  changed the password receives a new token and stays signed in; other browsers and
  scripts holding older tokens are refused and must sign in again.
- **Deleting a user** refuses that user's tokens at once, and removes their access
  keys and the temporary credentials made from them. A user created later under the
  same name does not inherit any of them.
- **A federated (SSO) name that matches a local user** is refused at sign-in — an
  identity provider cannot take over a local account by sending its name.
- An access key is accepted only while it is active and not expired.

Upgrading from 1.0.0: tokens issued by 1.0.0 carry no session stamp, so every
console user signs in once after the upgrade.

All routes except the public probes `/health`, `/ready`, the login route `/auth/login`, and the single-sign-on entry points under `/auth/sso/` require authentication. Those last ones exist to obtain a token, so requiring one would be circular.

> Endpoint paths below are shown for the default (empty) `mium.admin.context.path`. If you set a context path (e.g. `/admin`), it is prepended to every route.

## Identities and Hierarchy

The IAM model carries:

- **Users** — credentials, profile metadata, group memberships.
- **Groups** — sets of users; policies attached to a group apply to every member.
- **Policies** — JSON documents describing allow/deny rules.
- **Companies / Organizations** — top-level grouping above users for multi-tenant deployments.

## Policy-Based Access Control

Mium uses AWS-style JSON policies with deny-by-default semantics:

```json
{
  "version": "2024-01-01",
  "statements": [
    {
      "effect": "Allow",
      "action": ["SYSTEM:CHAT", "SYSTEM:USE_CONNECTION"],
      "resource": "*"
    },
    {
      "effect": "Deny",
      "action": ["SYSTEM:MANAGE_IAM", "SYSTEM:MANAGE_KMS"],
      "resource": "*"
    }
  ]
}
```

The statement fields are `effect`, `action`, and `resource` — **singular** `action`/`resource` (each may be a single string or an array), matching the `IamPolicy.Statement` model. `effect` is compared case-insensitively (`Allow`/`Deny`/`ALLOW`/`DENY` all work). An optional `sid` and `condition` are also accepted.

- Policies can be attached to users or groups (group policies cascade to members).
- Explicit DENY overrides any ALLOW.
- No matching ALLOW means the request is rejected.

## Action Vocabulary

The shipped action constants cover all platform operations:

| Category | Actions |
|---|---|
| Chat / Agent | `SYSTEM:CHAT`, `SYSTEM:USE_TOOL`, `SYSTEM:MANAGE_AGENT` |
| Connections | `SYSTEM:USE_CONNECTION`, `SYSTEM:READ_CONNECTION`, `SYSTEM:WRITE_CONNECTION` |
| Memory / Prompt | `SYSTEM:READ_MEMORY`, `SYSTEM:WRITE_MEMORY`, `SYSTEM:READ_PROMPT`, `SYSTEM:WRITE_PROMPT` |

`SYSTEM:WRITE_PROMPT` also gates the shared assets that shape everybody's answers:
verifying a question/SQL pair (`mium:prompt:verified`), editing the house rules
(`mium:prompt:instructions`), and managing or running the benchmark suite
(`mium:prompt:benchmark`). Reporting a wrong answer and reading any of the three
stay open to every authenticated user — the person who notices a wrong number is
rarely the one who can correct it, and requiring permission to complain loses the
signal.

| LLM | `SYSTEM:MANAGE_LLM_BACKEND` |
| Admin | `SYSTEM:MANAGE_IAM`, `SYSTEM:MANAGE_KMS`, `SYSTEM:MANAGE_COMPANY`, `SYSTEM:MANAGE_ORG`, `SYSTEM:MANAGE_BACKUP` |

## Management

Users, groups, and policies are managed through the Admin UI (Settings → Administration → IAM) or the REST API under `/api/iam/*`. The UI exposes user / group / policy CRUD, group memberships, policy attachment, and access-key issuance / download. Companies and organizations are the top-level model but are currently **read-only over REST** — only `GET /api/iam/companies` and `GET /api/iam/orgs` are exposed; there are no create/update/delete company/org endpoints.

Reading the IAM lists requires the same permission as changing them:
`GET /api/iam/users`, `/api/iam/groups` and `/api/iam/policies` need
`SYSTEM:MANAGE_IAM` and answer 403 otherwise. `GET /api/iam/companies`,
`GET /api/iam/orgs` and `PUT /api/iam/users/me` stay open to every authenticated
user, because the profile page uses them.

Representative endpoints (default context path):

- **Auth** — `POST /auth/login`, `POST /auth/refresh`, `POST /auth/change-password`, `GET /auth/whoami`
- **Users/groups/policies** — `/api/iam/users`, `/api/iam/groups`, `/api/iam/policies`, `/api/iam/add-user-to-group`, `/api/iam/remove-user-from-group`, `/api/iam/attach-group-policy`, `/api/iam/detach-group-policy`
- **Self-service** — `PUT /api/iam/users/me` (own profile)
- **Access keys** — `/api/iam/keys`, `GET /api/iam/download-key` (CSV)
- **Companies/orgs (read-only)** — `GET /api/iam/companies`, `GET /api/iam/orgs`
- **STS** — `GET/POST/DELETE /api/sts/sessions`, `POST /api/sts/assume-role`, `POST /api/sts/sessions/clear`, `GET /api/sts/sessions/download`
