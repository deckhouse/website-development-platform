---
title: Installation
description: Install Deckhouse Development Portal with internal, external, or managed PostgreSQL, Redis, and ClickHouse instances.
weight: 11
---

This page describes the minimum configuration that starts Deckhouse Development Portal (DDP)
and the ways to connect PostgreSQL, Redis and ClickHouse.
Before you start, check that the cluster meets the [system requirements of the module](/modules/development-platform/)
and allocate resources according to the [compute resource requirements](resource-requirements/).

Managed instances are recommended for demo installations; external instances are recommended for production. Internal instances are available as a separate installation option.

The `postgres.mode`, `redis.mode` and `clickhouse.mode` parameters are required and have no default value. Without them, installation and upgrade fail settings validation.

## Installation with managed instances

In the `managed` mode, the module creates PostgreSQL, Valkey (Redis-compatible) and ClickHouse instances. Before installing DDP, the corresponding Deckhouse modules must be enabled in the cluster for each service with `mode: managed`:

| DDP setting | Module that must be enabled |
|---|---|
| `postgres.mode: managed` | `managed-postgres` |
| `redis.mode: managed` | `managed-valkey` |
| `clickhouse.mode: managed` | `managed-clickhouse` |

With `redis.mode: managed`, the `managed-valkey` module version 0.1.6 or later is required. DDP connects to Valkey as the `ddp` user; the module generates the password and stores it in the `redis-credentials` Secret in the `d8-development-platform` namespace.

For the demo configuration below, enable all three modules using ModuleConfig:

```yaml
apiVersion: deckhouse.io/v1alpha1
kind: ModuleConfig
metadata:
  name: managed-postgres
spec:
  enabled: true
---
apiVersion: deckhouse.io/v1alpha1
kind: ModuleConfig
metadata:
  name: managed-valkey
spec:
  enabled: true
---
apiVersion: deckhouse.io/v1alpha1
kind: ModuleConfig
metadata:
  name: managed-clickhouse
spec:
  enabled: true
```

If a required module is not enabled, DDP installation fails with an error naming the module to enable.

### Enabling the module

To install DDP, enable the `development-platform` module with ModuleConfig.
The minimum configuration sets the super administrator, the encryption key and the deployment mode of PostgreSQL, Redis and ClickHouse:

```yaml
apiVersion: deckhouse.io/v1alpha1
kind: ModuleConfig
metadata:
  name: development-platform
spec:
  enabled: true
  version: 1
  settings:
    rbac:
      superAdminEmail: admin@deckhouse.io # Email of the user with full access to the platform configuration. Can be changed at any time.
    security:
      secretKey: "16charssecretkey" # Key that encrypts stored credentials: 16, 24 or 32 printable ASCII characters. Replace the example value with your own key.
    postgres:
      mode: managed # Deployment mode: managed, external or internal. Required for postgres, redis and clickhouse.
    redis:
      mode: managed
    clickhouse:
      mode: managed
```

In Deckhouse versions earlier than 1.79, set `version: 1` in the first ModuleConfig of the module, as in the examples on this page.
Until the module is downloaded, Deckhouse accepts only settings schema version 1 and rejects `version: 2` with the `spec.version=2 is unsupported` error.
Deckhouse converts the settings to the current schema version.
With `version: 1`, an omitted `clickhouse.mode` parameter gets the `external` value without an error, so set all three `*.mode` parameters explicitly.

After the module is installed, the ModuleConfig status shows the `Update available, latest spec.settings schema version is 2` message.
Set `version: 2` in the ModuleConfig: the settings do not change.

The web interface address is built from the `publicDomainTemplate` cluster parameter and the `domain.prefix` module parameter, `ddp` by default.
For example, with `publicDomainTemplate: "%s.example.com"` the web interface opens at `https://ddp.example.com`.
To use another domain, set the `domain.useCustomDomain` and `domain.customDomain` parameters.
All parameters are listed in the [module settings](/modules/development-platform/configuration.html).

### Configuring instance resources

With `mode: managed`, the connection host and port are resolved automatically. The `host`, `port` and `image` parameters are not used in this mode.

Set instance resources in `instance.cpu`, `instance.memory` and `instance.persistentVolumeClaim`. Select the class with `instance.className`, `default` by default; it defines allowed sizes and placement of the instance. Specify memory and disk sizes as Kubernetes quantities, such as `512Mi` or `20Gi`.

Example of PostgreSQL resource settings:

```yaml
    postgres:
      mode: managed
      instance:
        className: default
        cpu:
          cores: 2
          coreFraction: 50          # For redis and clickhouse, a string, for example "50%"
        memory:
          size: 2Gi
        persistentVolumeClaim:
          size: 20Gi
          storageClassName: replicated  # Optional, the cluster default StorageClass is used by default
```

The disk size can only be increased, and only if the StorageClass supports volume expansion.

## Installation with external instances

The `postgres`, `redis` and `clickhouse` sections switch each component to an external instance with `mode: external`.
The sections are independent: you can connect only some of the components and set `mode: internal` or `mode: managed` for the rest.

The `tls.mode` parameter in the `postgres`, `redis` or `clickhouse` section sets the encryption of the connection to an external instance:

- `Disabled`: connection without encryption, the default value;
- `Encrypt`: TLS without verification of the server certificate;
- `Verify`: TLS with verification of the certificate chain by `tls.caCertificate` and of the server name by `host`. Set the PEM-encoded CA certificate of the server in `tls.caCertificate`: DDP trusts only this certificate and does not use the system CAs.

### Connecting external PostgreSQL

To use an external PostgreSQL instance, specify the connection parameters in the `postgres` section:

```yaml
apiVersion: deckhouse.io/v1alpha1
kind: ModuleConfig
metadata:
  name: development-platform
spec:
  enabled: true
  version: 1
  settings:
    rbac:
      superAdminEmail: admin@deckhouse.io
    security:
      secretKey: "16charssecretkey"
    postgres:
      mode: external
      host: postgres.example.com  # Hostname or IP address of the PostgreSQL server.
      port: 5432                  # PostgreSQL port.
      database: ddp               # Database name.
      username: ddp_user          # Username for the connection.
      password: secure_password   # Password for the connection.
      tls:
        mode: Verify              # TLS mode: Disabled, Encrypt or Verify.
        caCertificate: |          # PEM-encoded CA certificate of the server. Required with mode: Verify.
          -----BEGIN CERTIFICATE-----
          ...
          -----END CERTIFICATE-----
    redis:
      mode: internal
    clickhouse:
      mode: internal
```

#### pg_trgm extension

DDP requires the PostgreSQL `pg_trgm` extension.
For PostgreSQL deployed in the cluster, the module creates the extension automatically.
For external PostgreSQL, create it before starting DDP: connect to the database as a user with the privilege to create extensions and run the command:

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
```

### Connecting external Redis

To use an external Redis instance, specify the connection parameters in the `redis` section:

```yaml
apiVersion: deckhouse.io/v1alpha1
kind: ModuleConfig
metadata:
  name: development-platform
spec:
  enabled: true
  version: 1
  settings:
    rbac:
      superAdminEmail: admin@deckhouse.io
    security:
      secretKey: "16charssecretkey"
    postgres:
      mode: internal
    redis:
      mode: external
      host: redis.example.com       # Hostname or IP address of the Redis server.
      port: 6379                    # Redis port.
      database: "0"                 # Redis database index.
      username: ""                  # Redis ACL username. Leave empty to authenticate with the password only.
      password: redis_password      # Password for the connection. Leave empty if Redis has no password.
    clickhouse:
      mode: internal
```

### Connecting external ClickHouse

ClickHouse stores the historical data of the platform, such as the history of entity property changes.
To run without the features that require ClickHouse, set `mode: external` and leave `host` empty.
The rest of the platform works without changes.

To use an external ClickHouse instance, specify the connection parameters in the `clickhouse` section:

```yaml
apiVersion: deckhouse.io/v1alpha1
kind: ModuleConfig
metadata:
  name: development-platform
spec:
  enabled: true
  version: 1
  settings:
    rbac:
      superAdminEmail: admin@deckhouse.io
    security:
      secretKey: "16charssecretkey"
    postgres:
      mode: internal
    redis:
      mode: internal
    clickhouse:
      mode: external
      host: clickhouse.example.com  # Hostname or IP address of the ClickHouse server.
      port: 9000                    # ClickHouse native protocol port.
      database: ddp                 # Database name.
      username: ddp_user            # Username for the connection.
      password: secure_password     # Password for the connection.
```

To connect over TLS, set `port` to the secure native protocol port of the server, for example `9440`.

#### Creating the ClickHouse database

DDP applies schema migrations to the database from the `database` parameter but does not create the database itself.

With `mode: internal` and `mode: managed`, the module creates the database automatically on every backend start if it does not exist.

With `mode: external`, create the database before starting DDP:

```sql
CREATE DATABASE IF NOT EXISTS ddp;
```

### Complete example with external instances

Example configuration with connections to external PostgreSQL, Redis and ClickHouse instances:

```yaml
apiVersion: deckhouse.io/v1alpha1
kind: ModuleConfig
metadata:
  name: development-platform
spec:
  enabled: true
  version: 1
  settings:
    rbac:
      superAdminEmail: admin@deckhouse.io
    security:
      secretKey: "16charssecretkey"
    postgres:
      mode: external
      host: postgres.production.example.com
      port: 5432
      database: ddp
      username: ddp_user
      password: secure_postgres_password
    redis:
      mode: external
      host: redis.production.example.com
      port: 6379
      database: "0"
      password: secure_redis_password
    clickhouse:
      mode: external
      host: clickhouse.production.example.com
      port: 9000
      database: ddp
      username: ddp_user
      password: secure_clickhouse_password
```

## Installation with internal instances

With `mode: internal`, the module deploys PostgreSQL, Redis and ClickHouse in the cluster. Explicitly select this mode for each service:

```yaml
apiVersion: deckhouse.io/v1alpha1
kind: ModuleConfig
metadata:
  name: development-platform
spec:
  enabled: true
  version: 1
  settings:
    rbac:
      superAdminEmail: admin@deckhouse.io # Email of the user with full access to the platform configuration. Can be changed at any time.
    security:
      secretKey: "16charssecretkey" # Key that encrypts stored credentials: 16, 24 or 32 printable ASCII characters. Replace the example value with your own key.
    postgres:
      mode: internal # Deployment mode: internal, external or managed. Required for postgres, redis and clickhouse.
    redis:
      mode: internal
    clickhouse:
      mode: internal
```

The module deploys one instance of each service with a persistent volume in the default StorageClass: `5Gi` for PostgreSQL and Redis, `10Gi` for ClickHouse.

### Installing PostgreSQL, Redis and ClickHouse from a private registry

With `mode: internal`, the module deploys PostgreSQL, Redis and ClickHouse in the cluster from public images.
To pull the images from a private container registry:

1. Create a Secret of the `kubernetes.io/dockerconfigjson` type with the registry credentials in the `d8-development-platform` namespace.
1. Set the images in the `image` parameters and the Secret name in the `additionalImagePullSecrets` parameter:

   ```yaml
   apiVersion: deckhouse.io/v1alpha1
   kind: ModuleConfig
   metadata:
     name: development-platform
   spec:
     enabled: true
     version: 1
     settings:
       rbac:
         superAdminEmail: admin@deckhouse.io
       security:
         secretKey: "16charssecretkey"
       postgres:
         mode: internal
         image: registry.example.com/postgres:16.3
       redis:
         mode: internal
         image: registry.example.com/redis:7.4.0
       clickhouse:
         mode: internal
         image: registry.example.com/clickhouse/clickhouse-server:24.3
       additionalImagePullSecrets:
         - custom-registry-secret
   ```

## Adding the license key

The license key is not set in the module parameters. After installation, sign in to the DDP web interface as the super administrator, add the key under "Administration" → "System" → "License", and select the catalog resources used to count services.

Without a key, DDP works without restrictions and shows administrators the "The DDP license is inactive." warning.
