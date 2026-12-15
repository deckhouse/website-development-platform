---
title: Установка
description: Короткий путь установки DDP с managed-экземплярами PostgreSQL, Valkey и ClickHouse — от включения модулей до первого входа и ключа лицензии.
weight: 20
---

Страница описывает установку Deckhouse Development Portal (DDP) с managed-экземплярами PostgreSQL, Valkey и ClickHouse: модули Deckhouse Platform (DP) создают их сами.
Этот вариант подходит для знакомства с DDP и демо. Установка для production с внешними экземплярами и все параметры описаны в разделе [«Установка»](../admin/install/) руководства администратора.

## Требования

Кластер для установки должен соответствовать требованиям:

- DP 1.72 или новее, редакция Enterprise Edition;
- включён модуль [`user-authn`](/modules/user-authn/): через него пользователи входят в DDP;
- в кластере есть StorageClass по умолчанию;
- для публикации через Ingress значение `spec.annotationPolicy.riskLevel` в IngressNginxController не ниже `High`;
- ресурсы узлов соответствуют [требованиям к вычислительным ресурсам](../admin/resource-requirements/).

## Включение managed-модулей

DDP хранит данные в PostgreSQL, Valkey и ClickHouse. В режиме `managed` экземпляры создают модули `managed-postgres`, `managed-valkey` и `managed-clickhouse`; модулю `managed-valkey` нужна версия 0.1.6 или новее.

Включите модули:

1. Сохраните ModuleConfig модулей в файл `managed-modules.yaml`:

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

1. Примените файл:

   ```shell
   d8 k apply -f managed-modules.yaml
   ```

Если какой-то из модулей не включён, установка DDP завершится ошибкой с названием этого модуля.

## Включение модуля DDP

В минимальной конфигурации задаются суперадминистратор, ключ шифрования сохранённых учётных данных и режим PostgreSQL, Valkey и ClickHouse. Режим Valkey задаётся в параметре `redis`.

Включите модуль:

1. Сгенерируйте ключ шифрования — 32 печатных ASCII-символа:

   ```shell
   openssl rand -base64 24
   ```

1. Сохраните ModuleConfig модуля в файл `development-platform.yaml`:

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
         superAdminEmail: admin@example.com # Email пользователя с полным доступом к DDP.
       security:
         secretKey: "<SECRET_KEY>" # Ключ, сгенерированный на предыдущем шаге.
       postgres:
         mode: managed
       redis:
         mode: managed
       clickhouse:
         mode: managed
   ```

   Где:

   - `admin@example.com` — email пользователя DP, который станет суперадминистратором DDP;
   - `<SECRET_KEY>` — ключ шифрования. Сохраните его: без него DDP не расшифрует сохранённые учётные данные.

1. Примените файл:

   ```shell
   d8 k apply -f development-platform.yaml
   ```

1. Дождитесь, когда все поды в неймспейсе `d8-development-platform` перейдут в статус `Running`:

   ```shell
   d8 k -n d8-development-platform get pods
   ```

В Deckhouse ниже версии 1.79 первый ModuleConfig модуля принимается только с `version: 1`. После установки в статусе ModuleConfig появится сообщение `Update available, latest spec.settings schema version is 2`. Укажите в ModuleConfig `version: 2`: настройки при этом не меняются.

## Первый вход

Адрес веб-интерфейса складывается из параметра кластера `publicDomainTemplate` и префикса `ddp`. Например, при `publicDomainTemplate: "%s.example.com"` DDP открывается по адресу `https://ddp.example.com`. Другой домен задаётся параметрами модуля `domain.useCustomDomain` и `domain.customDomain`.

Войдите в DDP:

1. Откройте адрес DDP в браузере.
1. Войдите через страницу входа DP учётной записью с email из параметра `rbac.superAdminEmail`.

После первого входа на главной отображается баннер «Платформа готова к настройке» с кнопкой «Запустить» — она открывает мастер первоначальной настройки.

![Главная DDP после первого входа суперадминистратора](../images/install/first-login.ru.png)

## Ключ лицензии

Ключ лицензии не задаётся в параметрах модуля. Без ключа DDP работает и показывает администраторам предупреждение «Лицензия DDP неактивна.».

Добавьте ключ в разделе «Администрирование» → «Система» → «Лицензия». Порядок действий описан в разделе [«Лицензия»](../admin/license/).

## Следующий шаг

Настройте главную и каталог мастером первоначальной настройки — страница [«Первоначальная настройка»](setup/).
