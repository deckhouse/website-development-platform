---
title: GetGitlabMergeRequests
weight: 76
---

{{< alert level="info" >}}
Для выполнения действия требуется токен пользователя, от имени которого оно будет выполнено.
{{< /alert >}}

GetGitlabMergeRequests — находит последний созданный merge request из заданной ветки проекта GitLab и возвращает его состояние вместе с состоянием пайплайна.

### Пример запроса

```yaml
project_id: group/project
source_branch: feature
state: all
target_branch: main
```

### Спецификация запроса

| Название      | Обязательность | Описание                                                                                   |
| ------------- | -------------- | ------------------------------------------------------------------------------------------ |
| project_id    | Да             | Идентификатор проекта GitLab или путь проекта, например `group/project`                     |
| source_branch | Да             | Ветка, из которой открыт merge request                                                      |
| state         | Да             | Состояние merge request: `opened`, `merged`, `closed` или `all`                             |
| target_branch | Нет            | Целевая ветка. Если не задана, подходит merge request в любую ветку                         |

Merge request из форка проекта не учитывается, даже если его ветка называется так же.

### Ответ

Ответ действия содержит поля:

| Поле            | Описание                                                                                           |
| --------------- | -------------------------------------------------------------------------------------------------- |
| `found`         | `true`, если merge request найден                                                                  |
| `iid`           | Номер merge request в проекте                                                                      |
| `web_url`       | Ссылка на merge request                                                                            |
| `state`         | Состояние merge request в GitLab                                                                   |
| `merged_at`     | Время влития или `null`, если merge request не влит                                                |
| `sha`           | Головной коммит merge request                                                                      |
| `head_pipeline` | Пайплайн головного коммита: поля `status` и `web_url`. `null`, если пайплайна нет                    |

Если merge request или проект не найден, действие завершается успешно и возвращает только `found: false`. В последующих элементах процесса результат доступен, например, как `{{ .response.found }}`.

### Примечание

Действие осуществляет GET-запросы по URL: `/api/v4/projects/:id/merge_requests` и `/api/v4/projects/:id/merge_requests/:merge_request_iid`.
