# HashiCorp Vault

## Declarative Setup

Vault is deployed with the official Helm chart through Kustomize from [`infrastructure/controllers/vault/`](../../infrastructure/controllers/vault/). It runs in namespace `vault`; ESO connects over HTTP to `http://vault.vault.svc:8200`, while Gateway clients use `https://secrets.tamhomelab.com`.

## Table of Contents

- [HashiCorp Vault](#hashicorp-vault)
  - [Table of Contents](#table-of-contents)
  - [Declarative Setup](#declarative-setup)
  - [Configuration](#configuration)
  - [Initial Setup](#initial-setup)
  - [ESO Authentication](#eso-authentication)
  - [Backups and Recovery](#backups-and-recovery)
  - [References](#references)
- [Sealed Secrets (Removed)](#sealed-secrets-removed)

## Configuration

* Standalone mode is used for simplicity. HA mode is too complex and requires too many resources for a homelab cluster.
* The UI is enabled behind the Gateway.
* ESO uses Kubernetes auth. `server.authDelegator` grants Vault permission to validate ServiceAccount tokens through TokenReview.
* The injector is disabled because ESO reads Vault directly.
* Shamir seal is used, so each restart requires manual unseal.

## Initial Setup

Check Vault from its pod:

```sh
kubectl -n vault exec -it vault-0 -- sh
vault status
```

Initialize a new data store once:

```sh
vault operator init -key-shares=5 -key-threshold=3
```

Store the five unseal keys and initial root token securely outside Kubernetes and Git. Unseal with three different keys:

```sh
vault operator unseal
```

Repeat the unseal command for each key. Confirm `Sealed: false` with `vault status`. After initialization, log in with the initial root token and use it only to configure Vault:

```sh
vault login
```

## ESO Authentication

Run these commands from the Vault pod after login. Enable KV v2 at the mount path used by ESO and enable Kubernetes auth once:

```sh
vault secrets enable -path=secrets kv-v2
vault auth enable kubernetes
vault write auth/kubernetes/config \
  kubernetes_host="https://${KUBERNETES_SERVICE_HOST}:${KUBERNETES_SERVICE_PORT}"
```

Create a read policy for the paths ESO needs. Example:

```sh
vault policy write eso-read - <<'EOF'
path "secrets/data/<allowed-path>/*" {
  capabilities = ["read"]
}
path "secrets/metadata/<allowed-path>/*" {
  capabilities = ["list"]
}
EOF
```

Bind only ESO's ServiceAccount to that policy:

```sh
vault write auth/kubernetes/role/eso \
  bound_service_account_names=<eso-service-account> \
  bound_service_account_namespaces=<eso-namespace> \
  audience=vault \
  policies=eso-read \
  ttl=1h
```

The `ClusterSecretStore` endpoint, KV mount, Kubernetes auth mount, role, ServiceAccount, and audience must match. See [`eso.md`](eso.md) for ESO configuration.

## Backups and Recovery

The PVCs are labeled for recurring Longhorn backups.

Longhorn needs a credential to restore backups, but that credential is stored in Vault. Keep a recoverable copy of the [Longhorn backup-store credential](../../infrastructure/storage/longhorn/s3-remote-backup-external-secret.yaml) outside this cluster; an in-cluster Vault cannot provide the credential needed to restore its own cluster.

Vault uses manual Shamir unseal. Keep the unseal keys and root token separate from the cluster. If the namespace and PVC are deleted, data recovery depends on the Longhorn backup. If the backup is lost, the Vault data is unrecoverable. The Vault pod must be unsealed after each restart.

## References

* [Vault Helm deployment](https://developer.hashicorp.com/vault/docs/deploy/kubernetes/helm)
* [Vault Kubernetes auth](https://developer.hashicorp.com/vault/docs/auth/kubernetes)
* [Vault KV v2](https://developer.hashicorp.com/vault/docs/secrets/kv/kv-v2)
* [Vault seal and unseal](https://developer.hashicorp.com/vault/docs/concepts/seal)

# [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) (Removed)

This projets previously used [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) to manage cluster secrets. If you need to help/understand how they work, refer to commit [ddb74c6](https://github.com/Tiagura/k8s-gitops/tree/ddb74c674e7209b55c6c7a54fe12f5d24b74aeb8) for an example how to add them to your clusters and/or use them.