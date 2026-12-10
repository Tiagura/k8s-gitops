# External Secrets Operator

External Secrets Operator (ESO) synchronizes values from HashiCorp Vault into Kubernetes `Secret` resources. Applications consume those Kubernetes Secrets through their normal environment-variable or volume references; application pods do not need Vault credentials.

## Table of Contents

- [External Secrets Operator](#external-secrets-operator)
  - [Table of Contents](#table-of-contents)
  - [Secret flow](#secret-flow)
  - [Vault backend](#vault-backend)
  - [Authentication](#authentication)
  - [ESO configuration](#eso-configuration)
  - [Operational notes](#operational-notes)
  - [Monitoring & Alerts](#monitoring--alerts)
    - [Monitor](#monitor)
    - [Alerts](#alerts)
  - [References](#references)

## Secret flow

```text
Vault KV v2
    |
    | Kubernetes auth
    v
ESO ClusterSecretStore
    |
    | ExternalSecret
    v
Kubernetes Secret
    |
    v
Application
```

## Vault backend

The backend is the HashiCorp Vault instance running in the `vault` namespace. ESO connects directly to the Service at `http://vault.vault.svc:8200`; it does not go through the Gateway. The Vault KV v2 engine is mounted at `secrets`.

The UI/API is available to Gateway clients at `https://secrets.tamhomelab.com`. The Gateway terminates client-side HTTPS; Vault and ESO use HTTP on the in-cluster network because Cilium 1.20 accepts `BackendTLSPolicy` with `wellKnownCACertificates: System` but does not generate an upstream TLS socket. See [Cilium issue #49422](https://github.com/cilium/cilium/issues/49422) and [PR #48895](https://github.com/cilium/cilium/pull/48895).

## Authentication

ESO authenticates using Vault's Kubernetes auth method, not a static token or AppRole SecretID. Vault's Kubernetes auth role should be restricted to the ESO ServiceAccount in namespace `eso`, use audience `vault`, and attach a read-only policy for the paths ESO needs. The Vault chart enables `server.authDelegator` so its ServiceAccount can call the Kubernetes TokenReview API.

The intended `ClusterSecretStore` authentication shape is:

```yaml
provider:
  vault:
    server: http://vault.vault.svc:8200
    path: secrets
    version: v2
    auth:
      kubernetes:
        mountPath: kubernetes
        role: eso
        serviceAccountRef:
          name: external-secrets
          namespace: eso
          audiences:
            - vault
```

The Vault role must bind `external-secrets` in `eso` to the `eso-read` policy. A KV v2 read policy typically grants `read` on `secrets/data/<allowed-path>`. Grant `list` on `secrets/metadata/<allowed-path>` only when ESO needs to list paths. Avoid granting broad access unless the cluster-wide trust boundary is intentional.

## ESO configuration

ESO runs in namespace `eso`. Its Helm values install the CRDs, keep PushSecret processing disabled, and configure the webhook certificate through the `internal-cluster-issuer` ClusterIssuer. Prometheus metrics and the Grafana dashboard are enabled.

A workload requests a Vault value by defining an `ExternalSecret`. For example:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: example
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-secret-store
    kind: ClusterSecretStore
  target:
    name: example-secret
    creationPolicy: Owner
  data:
    - secretKey: password
      remoteRef:
        key: prod/example
        property: password
```

For KV v2, `remoteRef.key` is relative to the configured `secrets` mount. ESO writes the selected property into the target Kubernetes Secret and refreshes it according to `refreshInterval`.

## Operational notes

* The `ClusterSecretStore` is cluster-scoped and is a broad trust boundary. Keep Vault policies narrow and bind only intended ServiceAccounts.
* ESO is read-only against Vault; PushSecret support is disabled.
* cert-manager is needed for the ESO webhook certificate. The webhook uses the internal CA issuer.
* Cloudflare DNS-01 credentials are also delivered through ESO as a Kubernetes Secret in namespace `cert-manager`; cert-manager uses that Secret for ACME challenges.
* ESO's Vault connection, the Vault Kubernetes auth role, the ESO policy, and the ClusterSecretStore must all agree on the endpoint, mount path, role, namespace, ServiceAccount, and audience.
* After changing the endpoint, authentication role, or Vault policy, verify `status.conditions` on the `ClusterSecretStore` and the `ExternalSecret` resources.

### Monitoring & Alerts

### Monitor

ESO exposes Prometheus metrics and is configured with a `ServiceMonitor`.

Monitoring is enabled directly in the Helm values:

```yaml
serviceMonitor:
  enabled: true
  namespace: prometheus-stack
```

A Grafana dashboard is also enabled as part of the ESO deployment.

### Alerts

ESO-specific alert rules are not currently defined.

## References

- [External Secrets Operator documentation](https://external-secrets.io/)
- [External Secrets Operator Vault provider](https://external-secrets.io/latest/provider/hashicorp-vault/)
- [External Secrets Operator Kubernetes authentication](https://external-secrets.io/latest/provider/hashicorp-vault/#kubernetes-authentication)
- [Vault Kubernetes auth method](https://developer.hashicorp.com/vault/docs/auth/kubernetes)
- [Vault KV v2](https://developer.hashicorp.com/vault/api-docs/secret/kv/kv-v2)
