---
title: Установка
description: Установка Deckhouse Development Portal с внутренними, внешними или managed-экземплярами PostgreSQL, Redis и ClickHouse.
weight: 11
---

На этой странице описаны минимальная конфигурация для запуска Deckhouse Development Portal (DDP)
и способы подключения PostgreSQL, Redis и ClickHouse.
Перед началом проверьте, что кластер соответствует [системным требованиям модуля](/modules/development-platform/),
и выделите ресурсы по [требованиям к вычислительным ресурсам](resource-requirements/).

Для демо рекомендуется установка с managed-экземплярами, для production — с внешними экземплярами. Внутренние экземпляры доступны как отдельный вариант установки.

Параметры `postgres.mode`, `redis.mode` и `clickhouse.mode` обязательны и не имеют значения по умолчанию. Без них установка и обновление модуля завершаются ошибкой проверки настроек.

## Установка с managed-экземплярами

В режиме `managed` модуль создаёт экземпляры PostgreSQL, Valkey (совместим с Redis) и ClickHouse. До установки DDP в кластере должны быть включены соответствующие модули Deckhouse для каждого сервиса, у которого выбран `mode: managed`:

| Параметр DDP | Модуль, который должен быть включён |
|---|---|
| `postgres.mode: managed` | `managed-postgres` |
| `redis.mode: managed` | `managed-valkey` |
| `clickhouse.mode: managed` | `managed-clickhouse` |

Для `redis.mode: managed` нужен модуль `managed-valkey` версии 0.1.6 или новее. DDP подключается к Valkey от имени пользователя `ddp`; пароль модуль генерирует и хранит в Secret `redis-credentials` в неймспейсе `d8-development-platform`.

Для демо-конфигурации ниже включите все три модуля с помощью ModuleConfig:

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

Если необходимый модуль не включён, установка DDP завершится ошибкой с названием модуля, который нужно включить.

### Включение модуля

Чтобы установить DDP, включите модуль `development-platform` в ModuleConfig.
В минимальной конфигурации задаются суперадминистратор, ключ шифрования и режим развёртывания PostgreSQL, Redis и ClickHouse:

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
      superAdminEmail: admin@deckhouse.io # Email пользователя с полным доступом к конфигурации платформы. Можно изменить в любой момент.
    security:
      secretKey: "16charssecretkey" # Ключ шифрования сохранённых учётных данных: 16, 24 или 32 печатных ASCII-символа. Замените значение из примера своим ключом.
    postgres:
      mode: managed # Режим развёртывания: managed, external или internal. Обязателен для postgres, redis и clickhouse.
    redis:
      mode: managed
    clickhouse:
      mode: managed
```

В Deckhouse версий ниже 1.79 в первом ModuleConfig модуля укажите `version: 1`, как в примерах на этой странице.
Пока модуль не загружен, Deckhouse принимает только версию 1 схемы настроек и отклоняет `version: 2` с ошибкой `spec.version=2 is unsupported`.
Deckhouse сам преобразует настройки к текущей версии схемы.
При `version: 1` пропущенный параметр `clickhouse.mode` без ошибки получает значение `external`, поэтому задайте все три параметра `*.mode` явно.

После установки модуля в статусе ModuleConfig появляется сообщение `Update available, latest spec.settings schema version is 2`.
Укажите в ModuleConfig `version: 2` — настройки при этом не меняются.

Адрес веб-интерфейса формируется из параметра кластера `publicDomainTemplate` и параметра модуля `domain.prefix`, по умолчанию `ddp`.
Например, при `publicDomainTemplate: "%s.example.com"` веб-интерфейс открывается по адресу `https://ddp.example.com`.
Чтобы использовать другой домен, задайте параметры `domain.useCustomDomain` и `domain.customDomain`.
Все параметры перечислены в разделе [настроек модуля](/modules/development-platform/configuration.html).

### Настройка ресурсов экземпляров

В режиме `managed` адрес и порт подключения определяются автоматически. Параметры `host`, `port` и `image` для этого режима не используются.

Ресурсы экземпляра задаются в `instance.cpu`, `instance.memory` и `instance.persistentVolumeClaim`. Класс выбирается параметром `instance.className`, по умолчанию `default`; он определяет допустимые размеры и размещение экземпляра. Размеры памяти и диска задавайте в формате Kubernetes Quantity, например `512Mi` или `20Gi`.

Пример настройки ресурсов PostgreSQL:

```yaml
    postgres:
      mode: managed
      instance:
        className: default
        cpu:
          cores: 2
          coreFraction: 50          # Для redis и clickhouse — строка, например "50%"
        memory:
          size: 2Gi
        persistentVolumeClaim:
          size: 20Gi
          storageClassName: replicated  # Необязательно, по умолчанию — StorageClass кластера
```

Размер диска можно только увеличить, и только если StorageClass поддерживает расширение томов.

## Установка с внешними экземплярами

Секции `postgres`, `redis` и `clickhouse` переключают компонент на внешний экземпляр при `mode: external`.
Секции независимы: можно подключить только часть компонентов, а для остальных указать `mode: internal` или `mode: managed`.

Шифрование подключения к внешнему экземпляру задаётся параметром `tls.mode` в секции `postgres`, `redis` или `clickhouse`:

- `Disabled` — подключение без шифрования, значение по умолчанию;
- `Encrypt` — TLS без проверки сертификата сервера;
- `Verify` — TLS с проверкой цепочки сертификата по `tls.caCertificate` и имени сервера по `host`. В `tls.caCertificate` укажите CA-сертификат сервера в формате PEM: DDP доверяет только ему, системные CA не используются.

### Подключение внешнего PostgreSQL

Чтобы использовать внешний экземпляр PostgreSQL, укажите параметры подключения в секции `postgres`:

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
      host: postgres.example.com  # Имя хоста или IP-адрес сервера PostgreSQL.
      port: 5432                  # Порт PostgreSQL.
      database: ddp               # Название базы данных.
      username: ddp_user          # Имя пользователя для подключения.
      password: secure_password   # Пароль для подключения.
      tls:
        mode: Verify              # Режим TLS: Disabled, Encrypt или Verify.
        caCertificate: |          # CA-сертификат сервера в формате PEM. Обязателен при mode: Verify.
          -----BEGIN CERTIFICATE-----
          ...
          -----END CERTIFICATE-----
    redis:
      mode: internal
    clickhouse:
      mode: internal
```

#### Расширение pg_trgm

DDP требуется расширение PostgreSQL `pg_trgm`.
Для PostgreSQL, развёрнутого в кластере, модуль создаёт расширение автоматически.
Для внешнего PostgreSQL создайте его до запуска DDP: подключитесь к базе данных от имени пользователя с правом на создание расширений и выполните команду:

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
```

### Подключение внешнего Redis

Чтобы использовать внешний экземпляр Redis, укажите параметры подключения в секции `redis`:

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
      host: redis.example.com       # Имя хоста или IP-адрес сервера Redis.
      port: 6379                    # Порт Redis.
      database: "0"                 # Индекс базы данных Redis.
      username: ""                  # Имя ACL-пользователя Redis. Оставьте пустым, чтобы подключаться только по паролю.
      password: redis_password      # Пароль для подключения. Оставьте пустым, если у Redis нет пароля.
    clickhouse:
      mode: internal
```

### Подключение внешнего ClickHouse

В ClickHouse хранятся исторические данные платформы, например история изменений свойств сущностей.
Чтобы работать без функциональности, которой нужен ClickHouse, укажите `mode: external` и оставьте `host` пустым.
Остальная часть платформы работает без изменений.

Чтобы использовать внешний экземпляр ClickHouse, укажите параметры подключения в секции `clickhouse`:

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
      host: clickhouse.example.com  # Имя хоста или IP-адрес сервера ClickHouse.
      port: 9000                    # Порт нативного протокола ClickHouse.
      database: ddp                 # Название базы данных.
      username: ddp_user            # Имя пользователя для подключения.
      password: secure_password     # Пароль для подключения.
```

Для подключения по TLS укажите в `port` защищённый порт нативного протокола сервера, например `9440`.

#### Создание базы данных ClickHouse

DDP применяет миграции схемы к базе данных из параметра `database`, но саму базу данных не создаёт.

При `mode: internal` и `mode: managed` модуль создаёт базу данных автоматически при каждом запуске backend, если её нет.

При `mode: external` создайте базу данных до запуска DDP:

```sql
CREATE DATABASE IF NOT EXISTS ddp;
```

### Полный пример с внешними экземплярами

Пример конфигурации с подключением к внешним экземплярам PostgreSQL, Redis и ClickHouse:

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

## Установка с внутренними экземплярами

В режиме `internal` модуль разворачивает PostgreSQL, Redis и ClickHouse в кластере. Явно укажите этот режим для каждого сервиса:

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
      superAdminEmail: admin@deckhouse.io # Email пользователя с полным доступом к конфигурации платформы. Можно изменить в любой момент.
    security:
      secretKey: "16charssecretkey" # Ключ шифрования сохранённых учётных данных: 16, 24 или 32 печатных ASCII-символа. Замените значение из примера своим ключом.
    postgres:
      mode: internal # Режим развёртывания: internal, external или managed. Обязателен для postgres, redis и clickhouse.
    redis:
      mode: internal
    clickhouse:
      mode: internal
```

Модуль разворачивает по одному экземпляру каждого сервиса с постоянным томом в StorageClass по умолчанию: `5Gi` для PostgreSQL и Redis, `10Gi` для ClickHouse.

### Установка PostgreSQL, Redis и ClickHouse из приватного хранилища образов

При `mode: internal` модуль разворачивает PostgreSQL, Redis и ClickHouse в кластере из публичных образов.
Чтобы загружать образы из приватного хранилища образов контейнеров:

1. Создайте в неймспейсе `d8-development-platform` Secret типа `kubernetes.io/dockerconfigjson` с учётными данными хранилища.
1. Укажите образы в параметрах `image`, а имя Secret — в параметре `additionalImagePullSecrets`:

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

## Добавление ключа лицензии

Ключ лицензии не задаётся в параметрах модуля. После установки войдите в веб-интерфейс DDP от имени суперадминистратора, добавьте ключ в разделе «Администрирование» → «Система» → «Лицензия» и выберите ресурсы каталога для учёта сервисов. Порядок действий описан в разделе [«Лицензия»](license/).

Без ключа DDP работает без ограничений и показывает администраторам предупреждение «Лицензия DDP неактивна.».
