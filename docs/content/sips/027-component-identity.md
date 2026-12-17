title = "SIP 027 - Component Identity"
template = "main"
date = "2026-12-09T00:00:00Z"
---

Summary: Allow a Spin component to obtain a short-lived identity (an access token or identity assertion) from an external identity provider, without the component ever holding long-lived credentials.

Owner(s): Mikkel Mørk Hegnhøj

Created: Dec 9, 2026

Status: Draft

# Background

Spin components regularly need to call authenticated services: cloud APIs, internal microservices, databases that accept token authentication, message brokers, and so on. Today a component has three options for getting credentials:

1. **Application variables.** Store an API key or client secret in a variable (`{{ api_key }}`) backed by the environment, Vault, or Azure Key Vault. The secret is long-lived, is readable by the component's code (and by any dependency it composes), and must be rotated manually.
2. **Host-side authentication.** Some Spin interfaces (key-value, SQLite, PostgreSQL) authenticate on behalf of the component using credentials in the runtime config. This works only for the interfaces Spin knows about and does not help with arbitrary outbound HTTP.
3. **Ambient environment.** The component reads credentials from environment variables. This is the same as (1) with less structure.

Modern platforms have converged on *workload identity*: instead of handing a workload a secret, the platform issues the workload a short-lived, audience-scoped token that proves *who the workload is*. Examples include Azure Managed Identity, AWS IAM Roles (STS `AssumeRoleWithWebIdentity`), Google Cloud workload identity, Kubernetes projected service account tokens, SPIFFE/SPIRE SVIDs, and generic OAuth 2.0 / OpenID Connect flows (client credentials, RFC 8693 token exchange).

Spin has no first-class way to use any of these. This SIP proposes one.

## Goals

- A component can request a token for a named identity and a target audience/scope, and use it to call an external service.
- The component never sees long-lived secrets (client secrets, private keys, refresh tokens). These stay in the host's runtime configuration.
- The set of identities a component may use is declared in `spin.toml` and enforced by the host, consistent with `key_value_stores`, `sqlite_databases`, and `ai_models`.
- Providers are pluggable, following the factor/runtime-config provider model used by key-value and variables.
- Tokens are short-lived and cached by the host, so components can request a token on every request cheaply.

## Non-goals

- **Authenticating inbound requests** (verifying an end user's JWT at the trigger). That is a separate concern and could be built on top of the same provider machinery later.
- **End-user delegation** (acting on behalf of a signed-in user, e.g. the OAuth authorization-code flow or on-behalf-of exchange). The initial scope is the identity *of the workload*. See Future Work.
- **Authorization.** Spin only obtains the identity; what that identity may do is decided by the external service.
- **Automatically attaching tokens to outbound HTTP.** Considered below as an alternative and as future work, but not part of this proposal.

# Proposal

The proposal has three parts: a guest-facing WIT interface, a manifest field that grants access to named identities, and host-side runtime configuration that binds those names to providers.

## Concepts

- **Identity**: a named binding, defined per Spin deployment in the runtime config, to an identity provider and the credentials required to talk to it. The name is a *label* chosen by the app author (e.g. `default`, `storage`, `payments-api`), so that application code is portable across hosting environments in the same way key-value store labels are.
- **Token**: an opaque, short-lived credential returned by the provider, plus its type and expiry. Components should treat the token as opaque; Spin does not require it to be a JWT.
- **Audience / scopes**: parameters the component passes when requesting a token to restrict where the token is valid. Their exact meaning is provider-specific (an OIDC `audience`, an Azure `resource`, an OAuth `scope`).

## WIT interface

A new package `spin:identity@1.0.0`, following the conventions of the other `spin:*@3.0.0` packages (resources, `async` functions):

```wit
package spin:identity@1.0.0;

interface identity {
    /// A handle to a named identity configured for this component.
    resource identity {
        /// Open the identity with the given label.
        ///
        /// The label must be listed in the component's `identities` in the
        /// application manifest, otherwise `error::access-denied` is returned.
        open: static async func(label: string) -> result<identity, error>;

        /// Obtain a token for this identity.
        get-token: async func(request: token-request) -> result<token, error>;
    }

    record token-request {
        /// The intended recipient of the token (OIDC `aud`, Azure `resource`, ...).
        /// Providers that do not support audiences ignore this field.
        audience: option<string>,
        /// Requested scopes, if the provider supports them.
        scopes: list<string>,
    }

    record token {
        /// The token itself. Opaque to Spin. Guests MUST NOT log this value.
        value: string,
        /// How the token is to be presented, e.g. "Bearer".
        token-type: string,
        /// When the token expires, as seconds since the Unix epoch.
        /// `none` if the provider does not report an expiry.
        expires-at: option<u64>,
    }

    variant error {
        /// The identity label is not declared for this component, or is not
        /// configured on this host.
        access-denied,
        /// The provider refused the request (unknown audience, scope not
        /// permitted, identity not authorised, ...).
        denied(string),
        /// The identity is configured but no provider is available on this
        /// host (for example `type = "default"` and the platform supplies none).
        unavailable,
        /// The provider could not be reached or returned an unusable response.
        provider(string),
        /// Some other implementation-specific error.
        other(string),
    }
}

world identity-world {
    import identity;
}
```

Design notes:

- Only *outbound-facing* tokens are exposed. There is deliberately no function that returns client secrets, private keys, or refresh tokens.
- `token.value` is a `string` because the overwhelming majority of tokens (JWTs, opaque bearer tokens) are text. A provider producing binary credentials (e.g. an X.509 SVID) is out of scope for v1 and would be added as a separate function.
- The host, not the guest, decides whether a cached token can be reused. A guest should call `get-token` whenever it needs one and not cache it itself.

### Example guest usage

```rust
let id = identity::Identity::open("storage").await?;
let token = id
    .get_token(TokenRequest {
        audience: Some("https://storage.example.com".into()),
        scopes: vec!["objects.read".into()],
    })
    .await?;

let req = Request::get("https://storage.example.com/objects/42")
    .header("authorization", format!("{} {}", token.token_type, token.value));
let resp: Response = spin_sdk::http::send(req).await?;
```

## Manifest

A component lists the identities it may use with a new `identities` field, mirroring `key_value_stores`:

```toml
[component.api]
source = "api.wasm"
identities = ["storage"]
allowed_outbound_hosts = ["https://storage.example.com"]
```

`identities` is a capability like any other. It participates in:

- **Component dependencies** ([SIP 020](020-component-dependencies.md)): dependencies are denied access to `spin:identity/identity` unless granted via `inherit_configuration`. [SIP 023](023-fine-grained-capability-inheritance.md)'s table of configuration keys gains:

  | Key | Capabilities Allowed |
  |---|---|
  | `identities` | `spin:identity/identity@1.0.0` |

- **Target environments** ([SIP 025](025-validate-target-environment.md)): environments declare whether they support the `spin:identity` world.
- **Spin templates and `spin up --help`-style validation**: using a label not declared in `identities` is a runtime `access-denied`, and a label with no runtime-config binding is reported at startup (see below).

## Runtime configuration

Bindings from labels to providers live in the runtime config file (`--runtime-config-file`), not in `spin.toml`, so the same application can use Azure Managed Identity in one environment and a Kubernetes service account in another without modification:

```toml
[[identity]]
label = "storage"
type = "oidc-client-credentials"
token_endpoint = "https://login.example.com/oauth2/token"
client_id = "spin-storage"
client_secret = "$STORAGE_CLIENT_SECRET"   # resolved from env at host startup
allowed_audiences = ["https://storage.example.com"]
allowed_scopes = ["objects.read", "objects.write"]

[[identity]]
label = "default"
type = "kubernetes-service-account"
token_path = "/var/run/secrets/tokens/spin"
```

A label that is declared by a component but has no runtime binding causes `spin up` to fail at startup with a clear error rather than failing on first request. Running without any runtime config uses a built-in `default` binding only if the user opts in via a flag (open question 3).

### Providers

The initial set of providers should cover the common cases without trying to be exhaustive. Each is a separate implementation behind a common host trait in a new `spin-factor-identity` crate (same shape as `spin-factor-key-value` with its `runtime_config` provider registry), so downstream hosts can add their own.

| `type` | Mechanism | Notes |
|---|---|---|
| `kubernetes-service-account` | Reads a projected, audience-bound service account token from a file | Re-read on each fetch since the kubelet rotates it. No network. Useful as the *subject token* for the exchange providers below. |
| `oidc-client-credentials` | OAuth 2.0 client credentials grant (RFC 6749 §4.4) | Client secret or private-key JWT assertion held by the host. |
| `oauth-token-exchange` | RFC 8693 token exchange | Exchanges a subject token (e.g. from `kubernetes-service-account`) for a token for the requested audience. This is the path to AWS (`AssumeRoleWithWebIdentity` is the AWS flavour), GCP workload identity federation, and Entra federated credentials. |
| `azure-managed-identity` | Azure IMDS / App Service endpoint | Uses the platform identity, no secrets in config. |
| `spiffe` | SPIFFE Workload API | JWT-SVID for the requested audience. Possible follow-up rather than v1. |
| `default` | Adopt the identity the hosting platform provides, if any | See below. |

#### The `default` provider

Identity is never implicit: a label is only bound if there is an `[[identity]]` entry for it. But an entry may say "use whatever the platform gives this process":

```toml
[[identity]]
label = "default"
type = "default"
```

At startup Spin probes the environment in a fixed order and binds the label to the first identity source it finds:

1. A projected Kubernetes service account token (`kubernetes-service-account`), at a configurable path.
2. An Azure managed identity endpoint (`azure-managed-identity`).

If nothing is found, Spin starts normally and logs a warning. The label then exists but is *unavailable*: `open` succeeds, and `get-token` returns `error::unavailable`. This lets the same `spin.toml` and runtime config run on a laptop (no identity) and in a cluster (identity), with the component deciding how to behave when none is available, for example by skipping authenticated calls or falling back to a local credential. Which provider was selected is logged and recorded in the OTel audit event.

Note that `type = "default"` is independent of the label: any label may use it, and the label `default` may use any type. The probe runs once at startup, not per request. `allowed_audiences` and `allowed_scopes` apply as for the selected provider; if the selected provider has a fixed audience, the `allowed_audiences` check is skipped with a warning rather than failing startup, since the selection is not known when the config is written.

Provider-specific cloud variants (`aws-sts`, `gcp`) are deliberately omitted from v1; they can be expressed as `oauth-token-exchange` configurations, and we can add sugar later if that proves awkward.

### Audience and scope restrictions

Every identity binding may carry two optional allow-lists:

- `allowed_audiences`: the `audience` values a component may request.
- `allowed_scopes`: the scopes a component may request.

They exist because several providers (`oidc-client-credentials`, `oauth-token-exchange`) can mint tokens for any audience or scope that the underlying credential is entitled to. Without a restriction, any component granted the label could request a token for an unrelated service. The allow-lists narrow what a token can be *for*; they do not control where a component sends it (that is `allowed_outbound_hosts`) or what the identity may do at the target (that is the target's authorization).

Matching rules:

- **Exact, case-sensitive string comparison.** No globs or prefixes in v1. Audiences are typically URLs or URNs, and a pattern language invites over-broad grants.
- **Audience.** If `allowed_audiences` is set, the request's `audience` must be present and equal to one entry. A request with `audience: none` is rejected with `denied`. If `allowed_audiences` is not set, any audience (including none) is passed to the provider.
- **Scopes.** If `allowed_scopes` is set, every requested scope must appear in the list (the request must be a subset). An empty scope list is always permitted.
- **Failure.** A violation returns `error::denied` without contacting the provider and is recorded in the audit event. The error message names the rejected value but never a token.
- **Providers with a fixed audience or scope** (for example `kubernetes-service-account`, whose audience is set by the kubelet's projection) ignore a request audience. For these, a non-empty `allowed_audiences` is a configuration error at startup, since it could not be enforced meaningfully.
- **Requirement.** Whether `allowed_audiences` should be mandatory for the providers that mint arbitrary audiences is open question 4.

### Caching and refresh

The host caches tokens keyed by `(label, audience, sorted scopes)` and reuses a token until shortly before its expiry (a skew of 30 seconds by default, configurable per identity). Concurrent requests for the same key are coalesced into a single provider call. Failures are not cached, except for a short negative-cache interval to avoid hammering a failing provider.

If a provider does not report an expiry, tokens are not cached.

## Security considerations

- **Secrets stay on the host.** Client secrets, private keys, and subject-token paths are runtime config. Components receive only the derived token, and only for audiences they ask for.
- **Audience restriction.** An identity binding may specify `allowed_audiences` and `allowed_scopes` (see [Audience and scope restrictions](#audience-and-scope-restrictions)). A component asking for a value outside these lists receives `denied`. Without them, any component granted a label could mint a token for any audience that the underlying credential is permitted to access. Operators should be encouraged to set them; whether they should be required for providers that mint tokens for arbitrary audiences is an open question.
- **Capability-based access.** A component can only open labels in its `identities`. Dependencies get nothing unless `inherit_configuration` says so, per SIP 023.
- **Token confidentiality.** Spin never logs tokens, and the provider implementations must not include token values in error strings or traces. Guest SDKs should mark the `token` type as non-`Debug`-printing where the language allows.
- **Token exfiltration.** A component that holds a token can send it anywhere its `allowed_outbound_hosts` permits. Operators should therefore pair `identities` with a tight `allowed_outbound_hosts`; Spin could in future warn when a component has an identity and a wildcard outbound host.
- **Provider endpoint access.** Provider network calls (token endpoints, IMDS) are made by the host and are not subject to the component's `allowed_outbound_hosts`.
- **Auditing.** Each token issuance emits an OpenTelemetry span/event (label, audience, scopes, cache hit/miss, provider type) with no secret material, building on [SIP 018](018-adding-otel-tracing-to-spin.md).

# Alternatives considered

## Do nothing; use variables

Works today, but forces long-lived secrets into component-readable form and pushes token minting/refresh logic into every component, often poorly. Variables remain the right tool for non-identity configuration.

## Automatically inject credentials into outbound HTTP

The host could attach `Authorization` headers to requests matching a configured host, so the component never touches a token at all. This is a stronger security property (the token never enters guest memory) and is attractive. It is not proposed here because it only covers HTTP, hides behaviour from the component, and interacts with the redirect, retry and streaming semantics of `wasi:http`. It can be layered on the same provider machinery later (see Future Work), and the explicit interface proposed here is still needed for non-HTTP protocols and for services that require the token in a request body or custom header.

## Make this a `wasi` proposal

There is no `wasi` identity interface at the moment. Spin should proceed with a `spin:` interface and revisit if a standard emerges, as was done with key-value and SQLite.

## One interface per provider (`spin:azure-identity`, ...)

Couples the component to the hosting environment, defeating the portability that labels provide.

# Open questions

1. **Package name and versioning.** Should the package be `spin:identity@1.0.0` or align with the `3.0.0` convention of the other factor interfaces?
2. **Should `audience`/`scopes` be a single provider-defined string-map?** Typed fields are friendlier, but some providers (Azure `resource`, custom claims) don't map cleanly.
3. **Default identity (resolved in this draft).** Identity requires an explicit `[[identity]]` entry, but that entry can use `type = "default"` to adopt the platform-supplied identity if there is one and run without otherwise. Remaining detail: the probe order and whether other sources should be probed.
4. **Should `allowed_audiences` be mandatory** for providers that can mint tokens for arbitrary audiences (`oidc-client-credentials`, `oauth-token-exchange`)? Proposed: yes for those two, optional otherwise.
5. **Token introspection.** Do guests need `claims` (decoded subject, issuer) without parsing the token themselves? Likely not for v1.
6. **Hosted platforms.** How do hosted Spin platforms (e.g. Akamai Functions) bind labels to platform-managed identities? Expected to be a provider implementation, but the required platform changes should be validated with those teams.

# Future work

- **Host-side credential injection** for outbound HTTP, based on the same identity bindings.
- **End-user delegation** (on-behalf-of / downscoped tokens) when a trigger has already authenticated a caller.
- **Inbound authentication**: using the same providers' JWKS/discovery information to validate inbound tokens at the HTTP trigger.
- **Binary credentials** (X.509 SVIDs, mTLS client certificates) for outbound TLS.
- **Cloud-specific provider sugar** (`aws-sts`, `gcp`) over `oauth-token-exchange`.

# Side-track: SpinKube as a reference implementation

*This section is exploratory and not part of the v1 proposal. It is recorded here to be picked up later.*

[SpinKube](https://www.spinkube.dev) runs Spin applications on Kubernetes, where the natural identity for a workload is that of the pod hosting it. The idea is that a component inherits the identity of its pod, with no per-application secrets.

Sketch:

- The `SpinApp` pod is assigned a Kubernetes service account. The operator (or the user) adds a projected `serviceAccountToken` volume with a chosen audience, which the kubelet rotates.
- The Spin runtime config maps a label to the `kubernetes-service-account` provider pointing at the projected file. Such a config can be generated by the operator from the `SpinApp` spec.
- For services outside the cluster, the projected token is used as the subject token for `oauth-token-exchange`, which is how EKS IRSA/Pod Identity, GKE Workload Identity and Azure Workload Identity work. In-cluster services can validate the projected token directly through the cluster's OIDC issuer.

Questions to explore:

1. **Granularity.** Identity is per pod, but a pod hosts one Spin app with potentially several components. Per-component identity would need either multiple projected tokens (one per label/audience) or the host narrowing the pod's token via exchange. The label plus `allowed_audiences` gives some separation inside the pod, but the external service still sees one subject for the whole app.
2. **Operator support.** Should `SpinApp` get a field such as `spec.identities` that generates the volume projection and the runtime config entry, so that a user declares identity in one place?
3. **Shared-process runtimes.** If several apps are co-located in one process (for example with the containerd shim running multiple apps per pod), they would share the pod's identity. The design must state whether this is supported.
4. **`type = "default"` on Kubernetes.** The conventional token path is `/var/run/secrets/kubernetes.io/serviceaccount/token`, but that token is not audience-bound, so the probe should look for a projected token first, and the SIP should say whether the legacy token is used as a fallback.

# Implementation plan

1. Land this SIP.
2. Add `wit/deps/spin-identity@1.0.0` and a `spin-factor-identity` crate with the provider trait, runtime config, caching, and the `kubernetes-service-account` and `oidc-client-credentials` providers.
3. Wire the `identities` manifest field through `spin-manifest`, `spin-loader`, `spin-compose` (for SIP 020/023 inheritance), and the `spin-runtime-factors` crate.
4. Add runtime tests under `tests/runtime-tests` using a mock token endpoint.
5. Reference example (`examples/identity`) calling a mock protected service, then SDK support in the Rust, Go, JS, and Python SDKs.
6. Remaining providers: `oauth-token-exchange`, `azure-managed-identity`, then `spiffe`.
