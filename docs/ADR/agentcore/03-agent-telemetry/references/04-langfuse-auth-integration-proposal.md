# Deferred auth proposal

For the time being, we will use Langfuse standalone auth. Defer all deeper auth integration.

No files edited.

## Feasibility

The click-through behavior is feasible:

```text
Admin dashboard table
  → “See trace”
  → https://observe.example.com/project/{projectId}/traces/{traceId}
  → Langfuse trace UI
```

However, a private Langfuse trace is not viewable without Langfuse authorization. Langfuse states that only project members can view traces by default.

### Ways to handle authentication

| Option | Second login? | Security | Recommendation |
|---|---:|---|---|
| Separate Langfuse email/password | Initially yes | Good | Simplest MVP |
| Shared SSO provider for Laravel and Langfuse | Usually no visible second credential prompt | Best | Recommended target |
| Mark traces `public` | No | Bypasses project membership | Do not use for production |
| Rebuild trace view in dashboard via Langfuse API | No Langfuse UI login | Good, if Laravel proxies API | Not needed initially |

Langfuse supports explicitly public traces, which can be viewed without logging in. That is technically the no-auth solution, but it intentionally bypasses normal project authorization. Anyone who obtains the URL and can reach the Langfuse host can view it.

Even with metadata-only traces, I would not make production traces public.

Also, the documented self-hosted configuration does not provide a supported general-purpose “disable Langfuse UI authentication” mode. Same-domain hosting does not make Langfuse understand Laravel’s session cookie.

## Recommended authentication model

### Initial MVP

Use Langfuse’s own authentication:

1. Provision internal staff in Langfuse.
2. Give them `Viewer` access to the production project.
3. Disable public signup.
4. The dashboard opens traces in a new tab.
5. After the user has logged into Langfuse once, subsequent clicks are seamless for the duration of the Langfuse session.

### Better integrated target

Use the same identity provider for both applications:

```text
                         ┌──────────────┐
                         │ Shared IdP   │
                         │ Entra/Auth0/ │
                         │ Keycloak/etc │
                         └──────┬───────┘
                                │
                  ┌─────────────┴─────────────┐
                  ▼                           ▼
        Laravel admin dashboard         Langfuse UI
```

Langfuse supports Auth0, Authentik, Cognito, Entra ID, Google, Keycloak, Okta, WorkOS, and custom OAuth/OIDC providers.

This remains authentication, but an administrator who already has an IdP session normally does not need to enter credentials again. Langfuse still creates its own authenticated session and applies project RBAC.

If the Laravel admin currently uses only Fortify credentials, it cannot automatically authenticate Langfuse. You would need either:

- both applications to adopt a shared IdP; or
- Laravel to become an OAuth/OIDC identity provider, which is unnecessary complexity.

A reverse proxy can add an outer VPN/zero-trust gate, but it does not automatically replace Langfuse’s application-level authentication.

## Recommended public topology

Use a dedicated subdomain:

```text
admin.example.com       → frontend/Laravel
observe.example.com     → Langfuse Web
```

Prefer this over:

```text
example.com/langfuse
```

Langfuse supports a custom base path, but its current self-hosting documentation requires building the web image from source because the base path is embedded in static assets. A subdomain works with the prebuilt image and is operationally simpler.

Configure Langfuse’s public authentication URL to match the browser-facing HTTPS subdomain, including the correct OAuth callback configuration.

## Container-network distinction

A container being on the same network is sufficient for **server-to-server ingestion**, but not for browser access.

```text
Node → http://langfuse-web:3000
```

works inside Docker or Kubernetes. The administrator’s browser cannot resolve `langfuse-web`, so the UI still needs:

- an HTTPS ingress/reverse proxy;
- a public or VPN-resolvable hostname;
- TLS;
- Langfuse authentication.

Therefore, use two addresses:

| Purpose | Example |
|---|---|
| Internal ingestion/API | `http://langfuse-web:3000` |
| Browser-facing UI | `https://observe.example.com` |

Laravel should construct trace links using the public URL, not Node’s internal SDK base URL.

## Proposed deployment architecture

```text
                                      Shared IdP
                                  ┌───────┴────────┐
                                  │                │
                                  ▼                ▼
Admin browser ───────────▶ admin.example.com   observe.example.com
                              │                     │
                              ▼                     ▼
                     Next/Laravel ingress    Langfuse Web ingress
                              │                     │
                              │                     ├── UI
                              │                     ├── Auth/RBAC
                              │                     └── Public API
                              │                           │
                              │                           ▼
                              │                ┌─────────────────────┐
                              │                │ Langfuse storage     │
                              │                │ Postgres             │
                              │                │ ClickHouse           │
                              │                │ Redis/Valkey         │
                              │                │ S3/blob storage      │
                              │                └──────────▲──────────┘
                              │                           │
                              │                   Langfuse Worker
                              │
                              ▼
                     Application SQL
                     agent_activations
                     ├── activation_id
                     ├── langfuse_project
                     └── langfuse_trace_id

Node agent runtime
├── cooperative updates ───────────────▶ Laravel
└── Langfuse SDK ──────────────────────▶ Langfuse Web internal service
```

Only Langfuse Web needs browser/network exposure. The worker, Postgres, ClickHouse, Redis, and object storage should remain private.

## Dashboard link contract

Laravel has:

```text
observability_project
langfuse_trace_id
```

Deployment configuration has:

```text
LANGFUSE_PUBLIC_URL=https://observe.example.com
LANGFUSE_PROJECT_ID=<project-id>
```

The dashboard receives a safe link such as:

```text
https://observe.example.com/project/{projectId}/traces/{traceId}
```

Do not put Langfuse API keys in the frontend or URL.

A better API response is:

```json
{
  "activation_id": "...",
  "status": "completed",
  "trace": {
    "provider": "langfuse",
    "available": true,
    "url": "https://observe.example.com/project/project-id/traces/trace-id"
  }
}
```

Laravel constructs the URL from trusted configuration and the stored trace ID.

## Eventual-consistency behavior

Because Langfuse ingestion is asynchronous, a link may exist before the trace is queryable.

The dashboard should support:

- `pending` — activation registered, trace not ingested yet;
- `available` — trace exists;
- `unavailable` — export failed or trace expired;
- `disabled` — observability disabled in this environment.

You do not necessarily need to call Langfuse for every table row. Initially, display the link whenever a trace ID exists and let Langfuse handle the result. Later, Laravel can check availability through Langfuse’s authenticated API.

## Deployment choices

### Low-scale/MVP

```text
Single VM
├── reverse proxy
├── Langfuse Web
├── Langfuse Worker
├── Postgres
├── ClickHouse
├── Redis
└── MinIO/S3-compatible storage
```

Docker Compose is documented for low-scale deployments, but it lacks high availability, scaling, and backup functionality.

### Production

```text
VPC/Kubernetes
├── public/VPN ingress → Langfuse Web
├── private Langfuse Web service → Node ingestion
├── Langfuse Worker replicas
├── managed Postgres
├── ClickHouse
├── Redis/Valkey
└── S3/blob storage
```

For production, Langfuse recommends Kubernetes/Helm or its cloud-specific deployment stacks.

## Recommended decision

I would plan around:

1. `observe.example.com` rather than a path-based deployment.
2. Private traces only—never `setTraceAsPublic()`.
3. A normal new-tab deep link from the admin dashboard.
4. Langfuse `Viewer` roles for operations staff.
5. Separate Langfuse login for the first MVP if necessary.
6. Shared OIDC/SSO for Laravel and Langfuse when seamless login becomes important.
7. Internal service networking for Node ingestion.
8. Public/VPN ingress only for Langfuse Web.
9. Laravel storing project + trace correlation, but no Langfuse credentials in the frontend.

Relevant Langfuse docs:

- [Trace URLs](https://langfuse.com/docs/observability/features/url)
- [Self-hosted authentication and SSO](https://langfuse.com/self-hosting/security/authentication-and-sso)
- [Self-hosting architecture](https://langfuse.com/self-hosting)
- [Networking](https://langfuse.com/self-hosting/security/networking)
- [Custom base paths](https://langfuse.com/self-hosting/configuration/custom-base-path)
