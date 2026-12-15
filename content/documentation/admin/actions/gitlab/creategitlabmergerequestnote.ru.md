---
title: CreateGitlabMergeRequestNote
weight: 77
---

{{< alert level="info" >}}
Для выполнения действия требуется токен пользователя, от имени которого оно будет выполнено.
{{< /alert >}}

CreateGitlabMergeRequestNote — добавляет комментарий в merge request GitLab.

### Пример запроса

```yaml
project_id: group/project
iid: "1"
body: Проверка завершена
```

### Спецификация запроса

| Название   | Обязательность | Описание                                                                                                     |
| ---------- | -------------- | ------------------------------------------------------------------------------------------------------------ |
| project_id | Да             | Идентификатор проекта GitLab или путь проекта, например `group/project`                                       |
| iid        | Да             | Номер merge request в проекте — например, поле `iid` ответа [GetGitlabMergeRequests](getgitlabmergerequests/) |
| body       | Да             | Текст комментария, поддерживается Markdown                                                                   |

### Ответ

Ответ действия содержит поле `note_id` — идентификатор созданного комментария.

### Примечание

Действие осуществляет POST-запрос по URL: `/api/v4/projects/:id/merge_requests/:merge_request_iid/notes`.
