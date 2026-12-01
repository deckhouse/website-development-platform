---
title: Типы источников данных
description: Встроенные типы источников данных DDP — авторизация, спецификация ответа, конфигурация и параметры.
weight: 20
---

## DefectdojoProducts

Источник данных типа `DefectdojoProducts` возвращает список продуктов в Defectdojo.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис DefectDojo»](../external-services/#defectdojo).

### Спецификация ответа

DDP (портал) выполняет GET-запрос по URL: `/api/v2/products`. Возвращаются все доступные значения. [Спецификация ответа](https://demo.defectdojo.org/api/v2/oa3/swagger-ui/).

### Конфигурация

- `URL` — URL DefectDojo в формате `https://example.com`.

### Параметры

Настраиваемые параметры отсутствуют.

## GitlabGroups

Источник данных типа `GitlabGroups` возвращает список групп в GitLab.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис GitLab»](../external-services/#gitlab).

### Спецификация ответа

Портал выполняет GET-запрос к API GitLab по URL: `/api/v4/groups`. Портал возвращает все доступные значения. [Спецификация ответа](https://docs.gitlab.com/api/groups/#list-groups).

### Конфигурация

- `URL` — URL GitLab в формате `https://gitlab.com`, без части `/api/v4`.

### Параметры

Настраиваемые параметры отсутствуют.

## GitlabProjects

Источник данных типа `GitlabProjects` возвращает список проектов в GitLab.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис GitLab»](../external-services/#gitlab).

### Спецификация ответа

В зависимости от [конфигурации параметров](#gitlabprojectsparameters), портал выполняет GET-запрос к API GitLab и возвращает соответствующую спецификацию.

Если значение параметра `all` равно `true`, выполняется GET-запрос по URL: `/api/v4/projects`. Портал возвращает все доступные значения. [Спецификация ответа](https://docs.gitlab.com/api/projects/#list-all-projects).

Если значение параметра `all` равно `false`, выполняется GET-запрос по URL: `/api/v4/groups/:id/projects`. Портал возвращает все доступные значения. [Спецификация ответа](https://docs.gitlab.com/api/projects/#list-all-projects).

Если значение параметра `tags` равно `true`, портал дополнительно получает git-теги. Для получения git-тегов выполняется GET-запрос по URL: `/api/v4/projects/:id/repository/tags`. Портал получает список всех git-тегов и расширяет [спецификацию ответа](https://docs.gitlab.com/api/projects/#list-all-projects) полем `ddp_repository_tags`, которое соответствует [спецификации ответа list-project-repository-tags](https://docs.gitlab.com/api/tags/#list-project-repository-tags).

### Конфигурация

- `URL` — URL GitLab в формате `https://gitlab.com`, без части `/api/v4`.

<a id="gitlabprojectsparameters"></a>

### Параметры

|Название         |Обязательность                              |Описание                                                                                                                                                                                                                                                                                                                 |Возможные значения                                                            |По умолчанию                                                                  |
|-----------------|--------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|------------------------------------------------------------------------------|
|all              |Опционально                                 |В явном виде указывает, что необходимо собирать репозитории всех групп, к которым есть доступ                                                                                                                                                                                                                            |true, false                                                                   |false                                                                         |
|group_ids        |Обязательно, если `all` в значении `false`|Источник данных будет собирать проекты групп с указанным ID. ID групп указываются через запятую                                                                                                                                                                                                                          |Пример: 1001,1002                                                             |\-                                                                            |
|tags             |Опционально                                 |Портал дополнительно получает список всех git тегов и расширяет [спецификацию ответа](https://docs.gitlab.com/api/projects/#list-all-projects) полем `ddp_repository_tags`, которое соответствует [спецификации ответа list-project-repository-tags](https://docs.gitlab.com/api/tags/#list-project-repository-tags)  |true, false                                                                   |false                                                                         |
|include_subgroups|Опционально                                 |Если указан параметр `group_ids`, то параметр `include_subgroups` определяет, собирать ли проекты подгрупп указанных групп                                                                                                                                                                                           |true, false                                                                   |false                                                                         |
|tags_order_by    |Опционально                                 |Поле для сортировки тегов. Описание параметра — в [GitLab Tags API](https://docs.gitlab.com/api/tags/#list-project-repository-tags)                                                                                                                                                                                      |`updated`, `name`, `version`                                                  |`updated`                                                                     |
|tags_sort        |Опционально                                 |Направление сортировки тегов. Описание параметра — в [GitLab Tags API](https://docs.gitlab.com/api/tags/#list-project-repository-tags)                                                                                                                                                                                   |`asc`, `desc`                                                                 |`desc`                                                                        |
|tags_search      |Опционально                                 |Строка для поиска тегов по имени. Описание параметра — в [GitLab Tags API](https://docs.gitlab.com/api/tags/#list-project-repository-tags)                                                                                                                                                                               |Строка                                                                        |\-                                                                            |

## GitlabRepositoryActivity

Источник данных типа `GitlabRepositoryActivity` возвращает активность проектов GitLab: число открытых merge request, последний коммит и последний пайплайн ветки по умолчанию.

Источник можно настроить для записи активности репозиториев в собственные параметры каталога. Для вывода пайплайнов и запросов на слияние на странице микросервиса на главной используются [дашборды ресурса микросервисов](../examples/home-service-dashboard/).

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис GitLab»](../external-services/#gitlab).

### Спецификация ответа

Портал выполняет POST-запросы к GraphQL API GitLab по URL `/api/graphql`, по 50 проектов на запрос. Для каждой группы, заданной числовым ID, дополнительно выполняется GET-запрос по URL `/api/v4/groups/:id`.

Для каждого проекта источник возвращает поля:

| Поле                    | Описание                                                          |
| ----------------------- | ----------------------------------------------------------------- |
| `path`                  | Путь проекта без пути группы                                      |
| `gitlab_repository_id`  | Числовой ID проекта                                               |
| `default_branch`        | Ветка по умолчанию                                                |
| `open_mr_count`         | Число открытых merge request                                      |
| `last_commit_sha`       | Короткий SHA последнего коммита ветки по умолчанию                |
| `last_commit_message`   | Заголовок последнего коммита                                      |
| `last_commit_author`    | Автор последнего коммита                                          |
| `last_pipeline_id`      | Номер (`iid`) последнего пайплайна ветки по умолчанию             |
| `last_pipeline_status`  | Статус последнего пайплайна в нижнем регистре                     |
| `last_pipeline_web_url` | Ссылка на последний пайплайн                                      |

Если у проекта нет коммитов или пайплайнов, поля коммита и пайплайна отсутствуют.

### Конфигурация

- `URL` — URL GitLab в формате `https://gitlab.com`, без части `/api/graphql`.

### Параметры

| Название          | Обязательность                             | Описание                                                                                       | Возможные значения          | По умолчанию |
| ----------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------- | --------------------------- | ------------ |
| all               | Опционально                                | Собирать активность всех проектов, участником которых является пользователь токена. Параметр `group_ids` при этом не используется | true, false                 | false        |
| group_ids         | Обязательно, если `all` в значении `false` | ID или полные пути групп через запятую                                                         | Пример: `1001,platform/backend` | \-           |
| include_subgroups | Опционально                                | Собирать проекты подгрупп указанных групп                                                      | true, false                 | false        |

Если группа не найдена или недоступна, синхронизация завершается ошибкой `gitlab group "<id>" not found or not accessible`.

## GitlabRepositoryFiles

Источник данных типа `GitlabRepositoryFiles` читает структурированные файлы (YAML или JSON) из репозиториев проектов GitLab и возвращает по одной записи на каждый документ файла или на каждый элемент списка в документе.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис GitLab»](../external-services/#gitlab).

### Спецификация ответа

Портал получает список проектов GET-запросом к API GitLab по URL `/api/v4/projects`, если значение параметра `all` равно `true`, или по URL `/api/v4/groups/:id/projects` для каждой группы из параметра `group_ids`. [Спецификация ответа](https://docs.gitlab.com/api/projects/#list-projects).

Затем для каждого проекта портал определяет файлы для чтения:

- если задан параметр `file_path`, читается только указанный файл;
- если задан параметр `file_pattern`, портал получает дерево репозитория GET-запросом по URL `/api/v4/projects/:id/repository/tree` и выбирает файлы, подходящие под маску.

Содержимое каждого файла портал получает GET-запросом по URL `/api/v4/projects/:id/repository/files/:file_path`. Файл может содержать несколько YAML-документов, разделённых `---`. Каждый документ должен быть объектом.

Каждая запись содержит поля документа (при `document_mode: file`) или поля элемента списка (при `document_mode: list`), а также служебные поля:

| Поле              | Описание                                                                 |
| ----------------- | ------------------------------------------------------------------------ |
| `_file_path`      | Путь файла в репозитории                                                 |
| `_file_name`      | Имя файла                                                                |
| `_dir`            | Директория файла в репозитории                                           |
| `_ref`            | Ветка или тег, из которых прочитан файл                                  |
| `_project_id`     | Числовой ID проекта                                                      |
| `_project_path`   | Полный путь проекта (`path_with_namespace`)                              |
| `_project_name`   | Название проекта                                                         |
| `_default_branch` | Ветка по умолчанию проекта                                               |
| `_project_url`    | Ссылка на проект. Отсутствует, если GitLab не вернул ссылку на проект    |
| `_web_url`        | Ссылка на файл в веб-интерфейсе GitLab. Отсутствует вместе с `_project_url` |
| `_document`       | Весь документ, из которого получена запись                               |
| `_index`          | Номер элемента в списке, начиная с `0`. Только при `document_mode: list` |

Проекты, файлы которых не удалось прочитать, пропускаются. Файл с синтаксической ошибкой пропускается целиком. Сведения о пропущенных проектах и файлах записываются в лог синхронизации.

### Конфигурация

- `URL` — URL GitLab в формате `https://gitlab.com`, без части `/api/v4`.

### Параметры

| Название          | Обязательность                                 | Описание                                                                                                                                                                         | Возможные значения               | По умолчанию |
| ----------------- | ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- | ------------ |
| all               | Опционально                                    | Читать файлы из проектов всех групп, к которым есть доступ. Параметр `group_ids` при этом не используется                                                                        | true, false                      | false        |
| group_ids         | Обязательно, если `all` в значении `false`     | ID групп через запятую                                                                                                                                                           | Пример: `1001,1002`              | \-           |
| include_subgroups | Опционально                                    | Если указан параметр `group_ids`, определяет, читать ли файлы из проектов подгрупп указанных групп                                                                               | true, false                      | false        |
| topic             | Опционально                                    | Читать файлы только из проектов с указанной темой (topic) GitLab. Фильтрация выполняется на стороне GitLab                                                                       | Строка                           | \-           |
| project_pattern   | Опционально                                    | Регулярное выражение для полного пути проекта (`path_with_namespace`). Проекты, путь которых не совпадает с выражением, пропускаются                                             | Регулярное выражение             | \-           |
| max_projects      | Опционально                                    | Максимальное число проектов, из которых читаются файлы. Остальные проекты не обрабатываются, в лог синхронизации записывается предупреждение. `0` — без ограничения              | Целое неотрицательное число      | `0`          |
| ref               | Опционально                                    | Ветка или тег, из которых читаются файлы. Если не задан, используется ветка по умолчанию каждого проекта                                                                         | Строка                           | \-           |
| file_path         | Обязательно, если не задан `file_pattern`      | Точный путь файла в репозитории. Дерево репозитория при этом не запрашивается                                                                                                    | Пример: `catalog/service.yaml`   | \-           |
| path              | Опционально                                    | Директория в репозитории, с которой начинается поиск файлов по маске `file_pattern`. Пустое значение — корень репозитория                                                        | Пример: `catalog`                | `""`         |
| file_pattern      | Обязательно, если не задан `file_path`         | Маска имени файла в формате [path.Match](https://pkg.go.dev/path#Match). Если маска содержит `/`, она сопоставляется с полным путём файла в репозитории                          | Пример: `*.yaml`                 | \-           |
| recursive         | Опционально                                    | Искать файлы по маске `file_pattern` во вложенных директориях                                                                                                                    | true, false                      | true         |
| document_mode     | Опционально                                    | Способ преобразования документа в записи: `file` — документ становится одной записью, `list` — записью становится каждый элемент списка по ключу `list_path`                      | `file`, `list`                   | `file`       |
| list_path         | Обязательно, если `document_mode` равен `list` | Ключ верхнего уровня документа, по которому находится список элементов                                                                                                           | Пример: `items`                  | \-           |

Должен быть задан ровно один из параметров `file_path` и `file_pattern`. Если параметры заданы некорректно, синхронизация завершается ошибкой.

### Пример

Получить записи из списка `services` в файле `catalog/services.yaml` проектов группы `1001` с темой `ddp`:

```yaml
group_ids: "1001"
topic: ddp
file_path: catalog/services.yaml
document_mode: list
list_path: services
```

## HarborArtifacts

Источник данных типа `HarborArtifacts` собирает информацию о всех артефактах в Harbor.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис Harbor»](../external-services/#harbor).

### Спецификация ответа

Портал получает список всех проектов и репозиториев, которые содержатся в этих проектах, затем по каждому из доступных проектов выполняется GET-запрос к API Harbor: `/api/v2.0/projects/{project_name}/repositories/{repository_name}/artifacts`. Спецификация ответа доступна [в интерфейсе Harbor](https://goharbor.io/docs/main/working-with-projects/using-api-explorer/).

### Конфигурация

- `URL` — URL Harbor в формате `https://example.com`.

### Параметры

Настраиваемые параметры отсутствуют.

## HarborProjects

Источник данных типа `HarborProjects` собирает информацию о всех проектах в Harbor.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис Harbor»](../external-services/#harbor).

### Спецификация ответа

Портал получает список всех доступных проектов, выполняя GET-запросы к API Harbor: `/api/v2.0/projects`. Спецификация ответа доступна [в интерфейсе Harbor](https://goharbor.io/docs/main/working-with-projects/using-api-explorer/).

### Конфигурация

- `URL` — URL Harbor в формате `https://example.com`.

### Параметры

Настраиваемые параметры отсутствуют.

## HarborRepositories

Источник данных типа `HarborRepositories` собирает информацию о всех репозиториях в Harbor.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис Harbor»](../external-services/#harbor).

### Спецификация ответа

Портал получает список всех проектов, затем получает список всех репозиториев в каждом из проектов, выполняя GET-запросы к API Harbor: `/api/v2.0/projects/{project_name}/repositories`. Спецификация ответа доступна [в интерфейсе Harbor](https://goharbor.io/docs/main/working-with-projects/using-api-explorer/).

### Конфигурация

- `URL` — URL Harbor в формате `https://example.com`.

### Параметры

Настраиваемые параметры отсутствуют.

## HarborTags

Источник данных типа `HarborTags` собирает информацию о всех тегах у артефактов в Harbor.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис Harbor»](../external-services/#harbor).

### Спецификация ответа

Портал получает список всех проектов и репозиториев, которые содержатся в этих проектах, затем по каждому из доступных проектов выполняется GET-запрос к API Harbor: `/api/v2.0/projects/{project_name}/repositories/{repository_name}/artifacts`. Затем происходит сбор всех тегов по всем артефактам (поле `tags`) и результат возвращается в виде массива. Спецификация ответа доступна [в интерфейсе Harbor](https://goharbor.io/docs/main/working-with-projects/using-api-explorer/).

### Конфигурация

- `URL` — URL Harbor в формате `https://example.com`.

### Параметры

Настраиваемые параметры отсутствуют.

## HelmReleases

Источник данных типа `HelmReleases` возвращает список всех HelmReleases в кластере Kubernetes.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис Kubernetes»](../external-services/#kubernetes).

Аутентификация в Kubernetes описана [в официальной документации](https://kubernetes.io/docs/reference/access-authn-authz/authentication/).

### Спецификация ответа

Портал возвращает все HelmReleases в кластере Kubernetes. Спецификация:

```json
[
  {
    "name": "string",              // Название.
    "info": {
      "first_deployed": "string",  // Дата и время первого деплоя.
      "last_deployed": "string",   // Дата и время последнего деплоя.
      "deleted": "string",         // Дата и время удаления (может быть пустой строкой).
      "description": "string",     // Описание.
      "status": "string",          // Статус.
      "notes": "string"            // Заметки.
    },
    "chart": {
      "metadata": {
        "name": "string",          // Название чарта.
        "home": "string",          // Домашняя страница.
        "sources": "array",        // Массив строк с URL-адресами источников.
        "version": "string",       // Версия чарта.
        "description": "string",   // Описание чарта.
        "keywords": "array",       // Массив строк с ключевыми словами.
        "maintainers": "array",    // Массив объектов с информацией о мейнтейнерах.
        "icon": "string",          // URL иконки.
        "apiVersion": "string",    // Версия API.
        "appVersion": "string"     // Версия приложения.
      },
      "templates": [               // Массив объектов с шаблонами.
        {
          "name": "templates/NOTES.txt",
          "data": "..."
        },
        {
          "name": "templates/_helpers.tpl",
          "data": "..."
        }
        // ... другие шаблоны.
      ],        
      "values": "object",          // Объект с доступными настройками Helm-чарта.
      "schema": "null",            // Схема (может быть null).
      "files": [                   // Массив объектов с файлами.
        {
          "name": ".helmignore",
          "data": "..."
        },
        {
          "name": "LICENSE",
          "data": "..."
        }
        // ... другие файлы.
      ]             
    },
    "config": {        // Текущая конфигурация.
      "caSecretName": "string",
      "cache": {
        "enabled": "boolean", 
        "expireHours": "integer"
      }
      // ... другие настройки.
    },
    "manifest": "string", // Отрендеренные манифесты.
    "version": "integer", // Версия HelmRelease.
    "namespace": "string" // Неймспейс, где развёрнут релиз.
  },
  // ... другие ресурсы типа HelmRelease.
]

```

### Конфигурация

- `URL` — URL Kubernetes API в формате `https://api.example.com`.

### Параметры

Настраиваемые параметры отсутствуют.

## KafkaAcls

Источник данных типа `KafkaAcls` собирает информацию о доступных ACL.

### Авторизация

Портал поддерживает аутентификацию в Kafka с помощью [SASL/PLAIN](https://kafka.apache.org/documentation/#security_sasl_plain), [SASL/SCRAM](https://kafka.apache.org/documentation/#security_sasl_scram).

### Спецификация ответа

Портал запрашивает информацию о настроенных ACL в Kafka. Полученные данные предоставляются в следующем формате:

```json
[
  {
    "Cluster": "string",             // Название кластера Kafka.
    "ResourceType": "string",        // Тип ресурса (TOPIC, GROUP и т. д.).
    "ResourceName": "string",        // Название ресурса.
    "PatternType": "string",         // Тип паттерна (LITERAL, PREFIXED и т. д.).
    "Principal": "string",           // Principal пользователя (например: "User:Alice").
    "Host": "string",                // Хост (обычно "*" для любого хоста).
    "Operation": "string",           // Операция (READ, WRITE, DESCRIBE и т. д.).
    "PermissionType": "string"       // Тип разрешения (ALLOW, DENY).
  },
  // ... другие записи ACL.
]
```

### Конфигурация

- `URL` — URL Kafka в формате `example.com`.

### Параметры

|Название         |Обязательность   | Описание                                                                                                                                                                                                   |Возможные значения                   |
|-----------------|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------|
|SecurityProtocol | Обязательно | Протокол для подключения к Kafka — [в документации Kafka](https://kafka.apache.org/documentation/#adminclientconfigs_security.protocol)                                                                                | PLAINTEXT, SASL_PLAINTEXT, SASL_SSL |
|SaslMechanism    | Опционально     | Механизм аутентификации, который будет использовать SASL. Обязателен при использовании протокола SASL_PLAINTEXT или SASL_SSL — [в документации Kafka](https://kafka.apache.org/documentation/#security_sasl_mechanism) | PLAIN, SCRAM-SHA-256, SCRAM-SHA-512 |
|User             | Обязательно | Имя пользователя для подключения к Kafka                                                                                                                                                                   | -                                   |
|Pass             | Обязательно | Пароль пользователя для подключения к Kafka                                                                                                                                                                | -                                   |

## KafkaBrokers

Источник данных типа `KafkaBrokers` собирает информацию о доступных брокерах.

### Авторизация

Портал поддерживает аутентификацию в Kafka с помощью [SASL/PLAIN](https://kafka.apache.org/documentation/#security_sasl_plain), [SASL/SCRAM](https://kafka.apache.org/documentation/#security_sasl_scram).

### Спецификация ответа

Портал выполняет несколько запросов к Kafka с целью получения сведений о доступных брокерах. Полученные данные предоставляются в следующем формате:

```json
{
  "Cluster": "string",          // Название кластера Kafka (из kafkaBrokerMetadata.Cluster).
  "Leader": "boolean",          // Является ли брокер лидером-контроллером (true/false).
  "NodeID": "number",           // Уникальный ID брокера (из broker.NodeID).
  "Port": "number",             // Порт брокера (из broker.Port).
  "Host": "string",             // Хост брокера (из broker.Host).
  "Rack": "string|null",        // Рек (зона доступности) брокера (из broker.Rack).
  "Configs": {                  // Конфигурации брокера.
    {
      "Name": "number",         // Уникальный ID брокера.
      "Configs": [              // Массив отдельных конфигураций.
        {
          "Key": "listeners",       // Ключ конфигурации.
          "Value": "CLIENT://:9092,INTERNAL://:9094", // Значение конфигурации.
          "Source": "STATIC_BROKER_CONFIG" // Источник конфигурации.
        },
        {
          "Key": "log.retention.hours", // Ключ конфигурации.
          "Value": 168,                 // Значение конфигурации.
          "Source": "DEFAULT_CONFIG"    // Источник конфигурации.
        },
        {
          "...": "..."                  // Другие параметры.
          // Полный список параметров — в официальной документации:
          // https://kafka.apache.org/documentation/#brokerconfigs.
        }
      ]
    }
  }
}
```

### Конфигурация

- `URL` — URL Kafka в формате `example.com`.

### Параметры

|Название         |Обязательность   | Описание                                                                                                                                                                                                   |Возможные значения                   |
|-----------------|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------|
|SecurityProtocol | Обязательно | Протокол для подключения к Kafka — [в документации Kafka](https://kafka.apache.org/documentation/#adminclientconfigs_security.protocol)                                                                                | PLAINTEXT, SASL_PLAINTEXT, SASL_SSL |
|SaslMechanism    | Опционально     | Механизм аутентификации, который будет использовать SASL. Обязателен при использовании протокола SASL_PLAINTEXT или SASL_SSL — [в документации Kafka](https://kafka.apache.org/documentation/#security_sasl_mechanism) | PLAIN, SCRAM-SHA-256, SCRAM-SHA-512 |
|User             | Обязательно | Имя пользователя для подключения к Kafka                                                                                                                                                                   | -                                   |
|Pass             | Обязательно | Пароль пользователя для подключения к Kafka                                                                                                                                                                | -                                   |

## KafkaTopics

Источник данных типа `KafkaTopics` собирает информацию о доступных топиках в Kafka.

### Авторизация

Портал поддерживает аутентификацию в Kafka с помощью [SASL/PLAIN](https://kafka.apache.org/documentation/#security_sasl_plain), [SASL/SCRAM](https://kafka.apache.org/documentation/#security_sasl_scram).

### Спецификация ответа

Портал осуществляет несколько запросов к Kafka с целью получения сведений о доступных топиках. Полученные данные предоставляются в следующем формате:

```json
{
  "Cluster": "string",           // Название кластера Kafka.
  "Topic": "string",             // Название топика.
  "ID": "string",                // Уникальный идентификатор топика.
  "IsInternal": "boolean",       // Является ли топик внутренним (Пример внутреннего топика: __consumer_offsets).
  "Partitions": "number",        // Количество партиций в топике.
  "Configs": {                   // Конфигурации топика (динамические параметры).
    "retention.ms": 604800000,   // Пример параметра: время хранения сообщений.
    "cleanup.policy": "delete",  // Пример параметра: политика очистки.
    "...": "..."                 // Другие параметры.
    // Полный список параметров — в официальной документации:
    // https://kafka.apache.org/documentation/#topicconfigs.
  }
}
```

### Конфигурация

- `URL` — URL Kafka в формате `example.com`.

### Параметры

|Название         |Обязательность   | Описание                                                                                                                                                                                                   |Возможные значения                   |
|-----------------|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------|
|SecurityProtocol | Обязательно | Протокол для подключения к Kafka — [в документации Kafka](https://kafka.apache.org/documentation/#adminclientconfigs_security.protocol)                                                                                | PLAINTEXT, SASL_PLAINTEXT, SASL_SSL |
|SaslMechanism    | Опционально     | Механизм аутентификации, который будет использовать SASL. Обязателен при использовании протокола SASL_PLAINTEXT или SASL_SSL — [в документации Kafka](https://kafka.apache.org/documentation/#security_sasl_mechanism) | PLAIN, SCRAM-SHA-256, SCRAM-SHA-512 |
|User             | Обязательно | Имя пользователя для подключения к Kafka                                                                                                                                                                   | -                                   |
|Pass             | Обязательно | Пароль пользователя для подключения к Kafka                                                                                                                                                                | -                                   |

## KubernetesResources

Источник данных типа `KubernetesResources` возвращает список ресурсов Kubernetes. Тип возвращаемых ресурсов задаётся через параметры источника данных. Поддерживаются как встроенные в Kubernetes типы ресурсов, так и любые кастомные ресурсы.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис Kubernetes»](../external-services/#kubernetes).

### Спецификация ответа

Спецификация ответа зависит от типа ресурса, который планируется получить. Для получения точной информации необходимо обратиться к документации. Для встроенных в Kubernetes ресурсов доступна [официальная документация](https://kubernetes.io/docs/reference/kubernetes-api/).

При отсутствии возможности обратиться к документации можно получить описание спецификации с помощью команды `d8 k explain`.

Пример для deployment:

`d8 k explain deployment --recursive`

Примерный вывод:

```console
GROUP:      apps
KIND:       Deployment
VERSION:    v1

DESCRIPTION:
    Deployment enables declarative updates for Pods and ReplicaSets.
    
FIELDS:
  apiVersion <string>
  kind <string>
  metadata <ObjectMeta>
    annotations <map[string]string>
    creationTimestamp <string>
...
```

Описание спецификации находится внутри `FIELDS:`.

### Конфигурация

- `URL` — URL Kubernetes API в формате `https://api.example.com`.

### Параметры

|Название    |Обязательность | Описание                                                                                                                                                                                                      |Возможные значения                       |
|------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|
|apiGroup    |Опционально    | API-группа ресурса. Для ресурсов в core API-группе поле не задаётся                                                                                                                                           |[См. определение требуемых Group и Version](#определение-требуемых-group-и-version)|
|version     |Обязательно| Версия API ресурса                                                                                                                                                                                            |[См. определение требуемых Group и Version](#определение-требуемых-group-и-version)|
|isNamespaced|Обязательно| Принадлежность ресурса неймспейсам. Проверить принадлежность можно с помощью команды `d8 k api-resources`                                                                                                     |true, false                              |
|namespace   |Опционально    | Неймспейс, из которого будут собираться ресурсы. Если не указан, ресурсы будут собираться из всех неймспейсов. Значение параметра учитывается, только если значение `isNamespaced` равно `true`              |                                         |
|resource    |Обязательно| Название ресурса. Указывается маленькими буквами во множественном числе, как в поле NAME вывода команды `d8 k api-resources`                                                                                  |                                         |

### Примеры

Собрать все ingress-ресурсы Kubernetes-кластера:

```yaml
apiGroup: networking.k8s.io
version: v1
isNamespaced: true
resource: ingresses
```

Собрать все поды Kubernetes-кластера:

```yaml
version: v1
isNamespaced: true
resource: pods
```

Собрать все поды Kubernetes-кластера в неймспейсе `d8-development-platform`:

```yaml
version: v1
isNamespaced: true
resource: pods
namespace: d8-development-platform
```

Собрать все неймспейсы Kubernetes-кластера:

```yaml
version: v1
isNamespaced: false
resource: namespaces
```

Собрать все кастомные ресурсы ModuleRelease Kubernetes-кластера:

```yaml
apiGroup: deckhouse.io
version: v1alpha1
isNamespaced: false
resource: modulereleases
```

### Определение требуемых Group и Version

Каждому типу ресурса соответствует своя версия и группа. Полный список API-ресурсов с их группами и версиями — в [документации Kubernetes](https://kubernetes.io/docs/reference/kubernetes-api/).

Если неизвестно, какие требуются группы и версии, можно попробовать подставить актуальные значения. Есть несколько вариантов, как их посмотреть, например с помощью утилиты `d8 k`: команда `d8 k explain` показывает `version` и `apiGroup` для ресурса.

Пример:

```bash
d8 k explain deployment
```

Вывод:

```console
GROUP:      apps
KIND:       Deployment
VERSION:    v1

DESCRIPTION:
    Deployment enables declarative updates for Pods and ReplicaSets.
    
FIELDS:
...
```

## NexusArtifacts

Источник данных типа `NexusArtifacts` возвращает список артефактов в Nexus.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис Nexus»](../external-services/#nexus).

### Спецификация ответа

Портал формирует список доступных репозиториев, затем по каждому репозиторию выполняется GET-запрос к API Nexus: `/service/rest/v1/components`. [Спецификация ответа](https://help.sonatype.com/en/components-api.html).

### Конфигурация

- `URL` — URL Nexus в формате `https://example.com`.

### Параметры

Настраиваемые параметры отсутствуют.

## NexusRepositories

Источник данных типа `NexusRepositories` возвращает список репозиториев в Nexus.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис Nexus»](../external-services/#nexus).

### Спецификация ответа

Портал выполняет GET-запрос к API Nexus: `/service/rest/v1/repositories`. [Спецификация ответа](https://help.sonatype.com/en/repositories-api.html).

### Конфигурация

- `URL` — URL Nexus в формате `https://example.com`.

### Параметры

Настраиваемые параметры отсутствуют.

## PrometheusMetrics

Источник данных типа `PrometheusMetrics` возвращает результат запроса PromQL в Prometheus.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис Prometheus»](../external-services/#prometheus).

### Спецификация ответа

Портал выполняет GET-запрос к API Prometheus: `/api/v1/query`. [Спецификация ответа](https://prometheus.io/docs/prometheus/latest/querying/api/#instant-queries).

### Конфигурация

- `URL` — URL Prometheus API в формате `https://example.com/api/v1/query`.
- «Query» — запрос [в формате PromQL](https://prometheus.io/docs/prometheus/latest/querying/basics/), на основе которого будет сформирован ответ.

### Параметры

Настраиваемые параметры отсутствуют.

## SonarqubeProjects

Источник данных типа `SonarqubeProjects` возвращает список проектов в SonarQube.

### Авторизация

Конфигурация авторизации описана в разделе [«Внешний сервис SonarQube»](../external-services/#sonarqube).

### Спецификация ответа

Портал выполняет GET-запрос к API SonarQube: `/api/projects/search`. Система собирает все доступные `components` и возвращает их в виде массива. [Спецификация `components`](https://next.sonarqube.com/sonarqube/web_api/api/projects/search).

### Конфигурация

- `URL` — URL SonarQube в формате `https://example.com`.

### Параметры

Настраиваемые параметры отсутствуют.

## GenericAPI

Источник данных типа `GenericAPI` позволяет подключаться к любому REST API и получать данные в формате JSON. Поддерживаются различные типы пагинации и настраиваемые параметры запроса.

### Авторизация

GenericAPI поддерживает любые типы аутентификации через настройку заголовков HTTP. Наиболее распространённые способы:

Bearer Token:

```text
Authorization: Bearer <токен>
```

Basic Authentication:

```text
Authorization: Basic <base64-encoded-credentials>
```

API Key:

```text
X-API-Key: <ключ>
```

### Конфигурация

- `URL` — базовый URL API в формате `https://api.example.com`.
- `Method` — HTTP-метод (GET, POST, PUT, PATCH, DELETE).
- `Query` — дополнительные query-параметры (например, для фильтрации или поиска).

### Параметры

| Название            | Обязательность | Описание                                                                                  | Возможные значения                                | Примеры                               | По умолчанию |
|---------------------|----------------|-------------------------------------------------------------------------------------------|---------------------------------------------------|---------------------------------------|--------------|
| `paginationType`    | Опционально    | Тип пагинации для обработки больших объёмов данных                                        | `none`, `offset`, `cursor`, `page`, `link_header` | `none`                                | `none`       |
| `path`              | Опционально    | Путь к эндпоинту API, который будет добавлен к базовому URL                               | Любая строка, начинающаяся с `/`                  | `/api/v1/users`, `/projects`          | `""`         |
| `dataPath`          | Опционально    | Путь к данным в ответе (цепочка ключей через точку)                                       | Любая строка                                      | `data`, `results.items`, `.`          | `.`          |
| `responseFormat`    | Опционально    | Формат ответа                                                                             | `array`, `map`                                    | `array`, `map`                        | `array`      |
| `mapKeyField`       | Опционально    | При `responseFormat` равном `map`: название поля, в которое записать ключ из JSON-объекта | Любая строка                                      | `slug`, `externalId`                  | `""`         |
| `pageParam`         | Опционально    | Название параметра для номера страницы (для page-пагинации)                               | Любая строка                                      | `page`, `_page`, `pageNumber`         | `page`       |
| `offsetParam`       | Опционально    | Название параметра смещения (для offset-пагинации)                                        | Любая строка                                      | `offset`, `skip`                      | `offset`     |
| `limitParam`        | Опционально    | Название параметра для количества элементов на странице (для offset-пагинации)            | Любая строка                                      | `limit`, `_limit`                     | `limit`      |
| `sizeParam`         | Опционально    | Название параметра для размера страницы (для page-пагинации)                              | Любая строка                                      | `size`, `pageSize`, `_size`           | `size`       |
| `cursorParam`       | Опционально    | Название параметра для курсора (для cursor-пагинации)                                     | Любая строка                                      | `cursor`, `after`, `next`             | `cursor`     |
| `pageSize`          | Опционально    | Количество элементов на странице для пагинации                                            | Положительное целое число                         | `10`, `20`, `50`, `100`               | `100`        |
| `maxPages`          | Опционально    | Максимальное количество загружаемых страниц для всех типов пагинации. `0` — без ограничения | Целое неотрицательное число                       | `10`, `50`                            | `0`          |
| `nextCursorPath`    | Обязательно при `paginationType: cursor` | Название поля в последнем элементе полученных данных, в котором содержится курсор следующей страницы | Любая строка                                      | `next_cursor`, `cursor`               | `""`         |
| `requestBody`       | Опционально    | Тело запроса для POST/PUT/PATCH-методов                                                   | Любая строка                                      | `{"query": "example"}`                | `""`         |

### Спецификация ответа

Формат ожидаемого ответа задаётся параметром `responseFormat` (по умолчанию `array`).

Пример ответа для `responseFormat: array`:

```json
[
  {
    "id": 1,
    "name": "Example Item",
    "description": "Description of the item",
    "created_at": "2023-01-01T00:00:00Z"
  },
  {
    "id": 2,
    "name": "Another Item",
    "description": "Another description",
    "created_at": "2023-01-02T00:00:00Z"
  }
]
```

Пример ответа для `responseFormat: map`:

```json
{
  "billing": { "title": "Billing", "owner": "team-a" },
  "shipping": { "title": "Shipping", "owner": "team-b" }
}
```

Перед обработкой ответ с `responseFormat: map` преобразуется в массив с учётом значения параметра `mapKeyField`.

При `mapKeyField: example` в обработку передаётся массив с добавленным полем `example` со значением, взятым из ключа объекта:

```json
[
  { "example": "billing", "title": "Billing", "owner": "team-a" },
  { "example": "shipping", "title": "Shipping", "owner": "team-b" }
]
```

Если `mapKeyField` не задан (пустая строка), в обработку передаётся массив без добавления нового поля:

```json
[
  { "title": "Billing", "owner": "team-a" },
  { "title": "Shipping", "owner": "team-b" }
]
```

### Типы пагинации

- `none` — без пагинации, получает все данные одним запросом.

- `offset` — пагинация по смещению и лимиту:
  - Использует параметры `offsetParam` и `limitParam`.
  - Смещение начинается с `0` и увеличивается на число полученных записей.
  - Пример: `?offset=0&limit=100`, затем `?offset=100&limit=100`.

- `page` — пагинация по номеру страницы и размеру:
  - Использует параметры `pageParam` и `sizeParam`.
  - Пример: `?page=1&size=20`.

- `cursor` — пагинация по курсору:
  - Использует параметры `cursorParam` и `nextCursorPath`. Параметр `nextCursorPath` обязателен: если он не задан, загружается только первая страница.
  - Курсор следующей страницы берётся из поля `nextCursorPath` последнего элемента полученных данных и передаётся в query-параметре `cursorParam`. Загрузка завершается, когда поле с курсором отсутствует, пустое или не является строкой.
  - Пример: `?cursor=eyJpZCI6MTIzfQ==`.

- `link_header` — пагинация через заголовок Link:
  - Использует заголовок `Link` в ответе для определения следующей страницы.
  - Стандарт RFC 5988.

### Примеры конфигурации

JSONPlaceholder API (без пагинации):

```yaml
url: https://jsonplaceholder.typicode.com
path: /users
paginationType: none
dataPath: .
```

GitLab API (page-пагинация):

```yaml
url: https://gitlab.example.com
path: /api/v4/projects
paginationType: page
pageParam: page
sizeParam: per_page
pageSize: 20
headers:
  Authorization: Bearer <token>
```

DefectDojo API (offset-пагинация):

```yaml
url: https://defectdojo.example.com
path: /api/v2/engagements
paginationType: offset
limitParam: limit
pageSize: 100
dataPath: results
query: "product=42"
headers:
  Authorization: Token <token>
```

GitHub API (link header пагинация):

```yaml
url: https://api.github.com
path: /repos/owner/repo/issues
paginationType: link_header
headers:
  Authorization: Bearer <token>
  Accept: application/vnd.github.v3+json
```

API с вложенными данными:

```yaml
url: https://api.example.com
path: /data
dataPath: response.data.items
paginationType: page
pageParam: page
sizeParam: limit
query: "filter=active&sort=name"
```

POST-запрос с телом:

```yaml
url: https://api.example.com
path: /search
method: POST
requestBody: '{"query": "example", "filters": {"status": "active"}}'
query: "include=metadata&format=json"
headers:
  Content-Type: application/json
  Authorization: Bearer <token>
```
