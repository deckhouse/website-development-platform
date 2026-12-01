---
title: Шифрование трафика
description: TLS между компонентами Deckhouse Development Portal, CA модуля, TLS-подключение к PostgreSQL, Redis и ClickHouse и требования к Ingress и Gateway API.
weight: 37
---

Deckhouse Development Portal (DDP) шифрует трафик между своими компонентами по TLS.
Сертификаты выпускает модуль `development-platform`, cert-manager и Istio для этого не нужны.

## Шифруемые подключения

Всегда шифруются:

- запросы Ingress-контроллера или Gateway к frontend и backend;
- вызовы между backend и агентом DDP;
- подключения к PostgreSQL, Redis и ClickHouse при `mode: internal` и `mode: managed`.

Шифрование подключений к PostgreSQL, Redis и ClickHouse при `mode: external` задаётся параметром `tls.mode`, как описано в разделе [«Внешние экземпляры»](#внешние-экземпляры).

## CA модуля и сертификаты компонентов

Модуль создаёт собственный CA и серверные сертификаты компонентов и хранит их в Secret в неймспейсе `d8-development-platform`.
CA действует 10 лет, сертификаты компонентов — 2 года.
При каждом применении своих настроек модуль проверяет срок действия и перевыпускает сертификат, если до окончания осталось меньше года.
Поды модуля, которые используют перевыпущенный сертификат, перезапускаются.

При перевыпуске CA модуль перевыпускает все сертификаты компонентов, и все поды модуля перезапускаются.
Пока поды перезапускаются, DDP кратковременно недоступен: поды со старым и новым CA не доверяют друг другу.

### Доступ к ключу CA

Ключ CA хранится в Secret `ddp-internal-ca`.
Тот, кто может читать Secret в неймспейсе `d8-development-platform`, может выпустить сертификат, которому доверяют компоненты DDP.
Права на создание подов и контроллеров, которые их создают (Deployment, StatefulSet, DaemonSet, Job, CronJob), в этом неймспейсе дают такой же доступ: под может смонтировать Secret.
Ограничьте в этом неймспейсе права на чтение Secret и на создание подов и таких контроллеров.

## Внешние экземпляры

При `mode: external` режим TLS подключения к серверу задаётся параметром `tls.mode` в секции `postgres`, `redis` или `clickhouse`.
По умолчанию используется `Disabled`.

| Значение `tls.mode` | Поведение |
|---|---|
| `Disabled` | Подключение без шифрования. |
| `Encrypt` | TLS без проверки сертификата сервера. |
| `Verify` | TLS с проверкой цепочки сертификата по `tls.caCertificate` и имени сервера по `host`. DDP доверяет только сертификатам из `tls.caCertificate`, системные CA не используются. |

Пример подключения к внешнему PostgreSQL с проверкой сертификата:

```yaml
postgres:
  mode: external
  host: postgres.example.com
  port: 5432
  database: ddp
  username: ddp_user
  password: secure_password
  tls:
    mode: Verify
    caCertificate: |
      -----BEGIN CERTIFICATE-----
      ...
      -----END CERTIFICATE-----
```

Для ClickHouse с TLS укажите в `port` защищённый порт нативного протокола сервера, например `9440`.

Остальные параметры подключения описаны [в руководстве по установке](../install/#установка-с-внешними-экземплярами).

## Managed-экземпляры

При `mode: managed` модуль создаёт экземпляры PostgreSQL, Valkey и ClickHouse с `spec.tls.mode: CustomCertificate`.
Экземпляры используют сертификат, выпущенный CA модуля, а DDP проверяет его по CA модуля и по имени Service экземпляра.
Managed ClickHouse принимает подключения на защищённом порту нативного протокола `9440`.

## Ingress и Gateway API

Ingress-контроллер подключается к backend и frontend по HTTPS и проверяет их сертификат по CA модуля. Это задают аннотации `nginx.ingress.kubernetes.io/proxy-ssl-*` Ingress-ресурсов DDP.
Аннотация `proxy-ssl-name` имеет уровень риска `High`.
Если в IngressNginxController значение `spec.annotationPolicy.riskLevel` ниже `High`, контроллер не примет Ingress-ресурсы DDP.

При публикации через Gateway API модуль создаёт BackendTLSPolicy (`gateway.networking.k8s.io/v1`) для Service `backend` и `frontend`.
В кластерах с модулем `alb` этот API есть всегда.
Если реализация Gateway API в кластере его не предоставляет, установка и обновление модуля завершаются ошибкой: компоненты DDP принимают только HTTPS.

## Обновление на версию с шифрованием

После обновления компоненты принимают только TLS-подключения.
Пока поды перезапускаются, старые и новые поды не могут подключиться друг к другу, и DDP временно недоступен.
После перезапуска всех подов работа восстанавливается без вмешательства.

Порт Service `frontend`, `backend` и `agent` переименован с `http` на `https`.
Инструменты и объекты, которые подключаются к компонентам DDP или к PostgreSQL, Redis и ClickHouse с `mode: internal` без TLS либо ссылаются на имя порта `http`, после обновления перестают работать.

Модуль переводит существующие managed-экземпляры на `spec.tls.mode: CustomCertificate`, и экземпляры перезапускаются.
