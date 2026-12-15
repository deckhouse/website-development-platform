---
title: Trusted certificates
menuTitle: Trusted certificates
description: Add certificates for secure HTTPS connections of Deckhouse Development Portal, its workspace operations, and workspaces to external services.
weight: 73
---

Trusted certificates allow you to upload root and intermediate certificate authority (CA) certificates or server certificates to Deckhouse Development Portal (DDP, portal). The portal uses them for TLS/SSL verification when connecting to external services over HTTPS, for example when accessing external service APIs from data sources and widgets.

This mechanism provides secure connections to services that use self-signed or corporate certificates without disabling SSL verification.

{{< alert level="info" >}}
Certificates for the services the portal itself relies on are set in ModuleConfig `development-platform` or in the module settings in the Deckhouse Platform web interface:

- the CA that issued the Dex certificate — in the `extraCA` parameter (`spec.settings.extraCA`): sign-in through Dex has to work before certificates are uploaded in the section;
- the CA of external PostgreSQL, Redis, and ClickHouse — in the `tls.caCertificate` parameter of the `postgres`, `redis`, or `clickhouse` section with `tls.mode: Verify`. The "Trusted certificates" section and `extraCA` do not apply to these connections.
{{< /alert >}}

Configure trusted certificates under "Administration" → "Integrations" → "Trusted certificates".

## Configuration

Specify the following parameters when adding a trusted certificate:

| Parameter | Description |
|-----------|-------------|
| "Name" | Certificate name displayed in the interface, for example "Corporate CA" |
| "Certificate (PEM)" | Certificate content in PEM format. Required when creating the certificate |

One record holds one certificate. A record with several PEM blocks is not saved, and the "Add one certificate per entry" error is shown. Add a CA chain as separate records.

Specify the certificate in PEM format:

```text
-----BEGIN CERTIFICATE-----
MIIDXTCCAkWgAwIBAgIJAKL...
...
-----END CERTIFICATE-----
```

After you save the certificate, its card displays data extracted from the PEM content, including the subject, issuer, validity period, and alternative names.

When editing a certificate, the "Certificate (PEM)" field is hidden. For security, the API does not return the saved value. To update a certificate, create a new record and delete the old one if necessary.

## Usage

The DDP trust set is the certificates of the "Trusted certificates" section and of the `extraCA` module parameter, that is, everything DDP trusts beyond the system CAs. The certificates from `extraCA` are not shown in the section but work the same way.

The trust set is used:

- in all outgoing HTTPS connections of the DDP backend and workers: to external services (actions, widgets, data sources, status checks), to infrastructure system APIs such as GitLab, Kubernetes, Vault, and Prometheus, to MCP servers and MCP HTTP tools, to external A2A agents, to custom AI providers, to S3, and in AI PDLC;
- in workspace operations: OpenTofu trusts the set when it accesses the state storage in DDP, the Kubernetes API of the target cluster, and provider registries;
- in workspaces themselves, if the workspace template uses the set. See [Workspaces](#workspaces).

If an external service uses a certificate issued by your own or a corporate CA, add the corresponding root or intermediate certificate under "Trusted certificates". The portal then trusts the connection without disabling SSL verification. If the certificate of DDP itself is issued by your CA, add this CA to the set as for any other service.

{{< alert level="info" >}}
Instead of disabling SSL verification for an external service with the "Disable SSL verification" option, add the required certificates as trusted. This preserves authentication and connection security. Disable verification only for a certificate that cannot be verified at all, for example one issued for another name or expired.
{{< /alert >}}

Changes to the trusted certificate list, including additions, updates, and deletions, apply to new outgoing connections of DDP without a restart. A change of `extraCA` restarts the backend and workers.

If the certificate of a service fails verification, DDP names the reason, for example "GitLab certificate failed verification. Add the certificate of its certificate authority to Trusted certificates or turn off SSL verification for the external service". AI PDLC, MCP tool calls, and workspace operations with the Kubernetes API of the workspace cluster show such reasons.

## Workspaces

A workspace gets the trust set in the `ddp_trusted_ca_bundle` template variable: the certificates in PEM format, or an empty string if the set is empty. The starter workspace template delivers the set to every container of the pod and sets the `SSL_CERT_FILE`, `CURL_CA_BUNDLE`, `GIT_SSL_CAINFO`, `NODE_EXTRA_CA_CERTS`, and `REQUESTS_CA_BUNDLE` environment variables for the agent, IDE, terminal, and `bootstrap` containers. So `git`, `curl`, `go`, `npm`, and `pip` in the workspace trust internal servers and mirrors. Java and other runtimes with a certificate store of their own do not read these variables: set them up in the [repository start script](../../user/workspaces/#project-tools), for example import the certificates from the `$DDP_TRUSTED_CA_FILE` file with `keytool`.

The "Disable SSL verification" flag of the GitLab external service of the workspace is passed in the `ddp_repository_insecure_skip_verify` template variable. The starter template disables verification only for the repository address: in `git` and in the GitLab API calls that DDP skills make. Connections to DDP, mirrors, and other addresses are always verified.

A template created from an earlier starter template does not use these variables. If the trust set is not empty, the card of such a template shows the warning "The workspaces of this template do not trust the certificates from the “Trusted certificates” section and the extraCA parameter…". If SSL verification is disabled for the GitLab service of the template, and the template does not use `ddp_repository_insecure_skip_verify`, the warning "SSL verification is disabled for the GitLab service, but it stays enabled in the workspaces of this template…" is shown. The warnings do not block publication. To use the variables in your own template, create a new manual template and copy the trust set settings from its `main.tf`: the `trusted_ca` key of the Secret mounted at `/run/ddp`, the `local.ca_bundle_file` and `local.trust_environment` locals, the `SSL_CERT_FILE` variable of the `gate` container, and the `DDP_REPOSITORY_INSECURE_SKIP_VERIFY` variable.

A running workspace gets a changed set after the **Update** operation: stop it, [update it](../../user/workspaces/#updating-the-template), and start it. New workspaces and operations get the current set at once.

## Access permissions

Trusted certificate management is controlled by the following global permissions:

- `read:trusted-certificates` — view the certificate list and details;
- `create:trusted-certificates` — add certificates;
- `update:trusted-certificates` — edit the name of an existing certificate;
- `delete:trusted-certificates` — delete certificates.

For details about the role model, refer to the [RBAC documentation](../security/rbac/).
