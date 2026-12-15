---
title: CloseGitlabMergeRequest
weight: 78
---

{{< alert level="info" >}}
Для выполнения действия требуется токен пользователя, от имени которого оно будет выполнено.
{{< /alert >}}

CloseGitlabMergeRequest — закрывает merge request GitLab без влития. Ветка merge request остаётся в проекте.

### Пример запроса

```yaml
project_id: group/project
iid: "1"
```

### Спецификация запроса

| Название   | Обязательность | Описание                                                                                                     |
| ---------- | -------------- | ------------------------------------------------------------------------------------------------------------ |
| project_id | Да             | Идентификатор проекта GitLab или путь проекта, например `group/project`                                       |
| iid        | Да             | Номер merge request в проекте — например, поле `iid` ответа [GetGitlabMergeRequests](getgitlabmergerequests/) |

### Ответ

Ответ действия содержит поле `state` со значением `closed`. Если merge request уже закрыт, действие завершается успешно с тем же ответом.

### Примечание

Действие осуществляет PUT-запрос по URL: `/api/v4/projects/:id/merge_requests/:merge_request_iid`.
