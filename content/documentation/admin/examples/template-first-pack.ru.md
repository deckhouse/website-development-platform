---
title: Создание и публикация шаблона микросервиса
weight: 40
description: Пошаговое создание пакета шаблона Go-сервиса для DDP — манифест, параметры, файлы, проверка утилитой ddp-template, публикация в хранилище образов, синхронизация и создание микросервиса из шаблона.
---

Инструкция описывает создание шаблона HTTP-сервиса на Go и его публикацию в реестр шаблонов портала. В результате шаблон отображается в галерее мастера «Новый микросервис» раздела главной «Микросервисы», а созданный из него репозиторий содержит код, CI и Helm-чарт.

## Перед началом работы

Для выполнения инструкции подготовьте:

- хранилище образов контейнеров с OCI Distribution Spec v2, например `registry.example.com`, и токен с правами на запись в репозиторий `ddp-templates/go-service`;
- утилиту `ddp-template`. Скачайте её в меню пользователя портала → «Утилиты», как описано в разделе [«Установка»](../templates/packs/#установка);
- подключение этого хранилища в реестре шаблонов портала с префиксом репозиториев `ddp-templates`. Порядок подключения описан в разделе [«Реестр шаблонов»](../templates/registry/#подключение-хранилища).

## Структура пакета

Создайте директорию пакета со следующими файлами:

```text
go-service/
  template.yaml
  values.yaml
  .templateignore
  .editorconfig
  .gitlab-ci.yml
  Dockerfile
  go.mod
  cmd/{{ .slug }}/main.go
  deploy/helm/Chart.yaml
  deploy/helm/values.yaml
  deploy/helm/templates/deployment.yaml
  deploy/helm/templates/service.yaml
  deploy/helm/templates/ingress.yaml
```

Директория `cmd/{{ .slug }}` получит имя по идентификатору микросервиса.

### Манифест

Манифест `template.yaml` задаёт идентификатор шаблона и правила обновления. CI и Helm-чарт принадлежат шаблону и перезаписываются при обновлении, а `.editorconfig` добавляется, только если его нет в репозитории:

```yaml
id: go-service
name: Go service
description: HTTP service on Go with GitLab CI and Helm chart
language: Go
tags:
  - http
  - helm
update:
  strategy: selective_additive
  overwrite:
    - .gitlab-ci.yml
    - deploy/**
  addIfMissing:
    - .editorconfig
```

Значение `id` совпадает с именем репозитория пакета в хранилище: `ddp-templates/go-service`.

### Параметры

Файл `values.yaml` описывает параметры шаблона. Идентификатор, название микросервиса и система заполняются из контекста запуска и не отображаются в форме. На шаге «Параметры» пользователь вводит порт для кода сервиса и Helm-чарта, а также хранилище образов, пользователя хранилища и тег GitLab Runner для [CI шаблона](#ci-и-helm-чарт):

```yaml
type: object
required:
  - slug
  - name
  - system
  - port
  - registry
  - registryUser
  - runnerTag
properties:
  slug:
    type: string
    title: Service identifier
    x-ddp-from: context.microservice.slug
  name:
    type: string
    title: Service name
    x-ddp-from: context.microservice.name
  system:
    type: string
    title: System
    x-ddp-from: context.system.slug
  port:
    type: integer
    title: HTTP port
    description: Port the service listens on
    default: 8080
  registry:
    type: string
    title: Image registry
    description: Registry the CI pushes the image of the service to
    default: registry.example.com
  registryUser:
    type: string
    title: Registry user
    description: User the CI logs in to the registry with
    default: ci-pusher
  runnerTag:
    type: string
    title: Runner tag
    description: Tag of the GitLab Runner that builds and deploys the service
    default: docker
```

### Файлы репозитория

Файлы репозитория используют параметры шаблона. Файл `go.mod`:

```go-html-template
module {{ .slug }}

go 1.23
```

Файл `cmd/{{ .slug }}/main.go`:

```go-html-template
package main

import (
    "log"
    "net/http"
)

func main() {
    // Service {{ .name }} of system {{ .system }}.
    log.Fatal(http.ListenAndServe(":{{ .port }}", nil))
}
```

Файл `Dockerfile` собирает образ сервиса:

```dockerfile
FROM golang:1.23 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /app ./cmd/{{ .slug }}

FROM gcr.io/distroless/static
COPY --from=build /app /app
ENTRYPOINT ["/app"]
```

Файл `deploy/helm/Chart.yaml` описывает чарт сервиса:

```go-html-template
apiVersion: v2
name: {{ .slug }}
description: HTTP service {{ .name }}
type: application
version: 0.1.0
appVersion: "0.1.0"
```

Файл `deploy/helm/values.yaml` задаёт значения чарта по умолчанию. Окружение, тег образа и хост Ingress в нём пустые, их передаёт CI параметрами `--set` при развёртывании:

```go-html-template
name: {{ .slug }}
system: {{ .system }}
port: {{ .port }}
environment: ""
image:
  repository: {{ .registry }}/{{ .slug }}
  tag: ""
ingress:
  host: ""
```

Файлы `deploy/helm/templates/*.yaml` используют синтаксис Helm `{{ .Values }}`. Чтобы портал не обрабатывал их как шаблон, добавьте путь в `.templateignore`:

```text
# Helm templates are copied as is.
deploy/helm/templates/**
```

### CI и Helm-чарт

Процесс «Развернуть микросервис на окружение» запускает pipeline проекта через API GitLab. CI проекта выполняет [контракт pipeline развёртывания](../home/processes/#контракт-pipeline-развёртывания): собирает образ коммита `VERSION_SHA` с тегом `VERSION_IMAGE_TAG` и выкатывает его в неймспейс окружения `ENVIRONMENT`. Если версия не задана, CI собирает коммит pipeline с тегом `$CI_COMMIT_SHORT_SHA`. По этому же контракту AI PDLC развёртывает выпуски и выполняет откат.

Для CI шаблона подготовьте:

- GitLab Runner с тегом из параметра «Runner tag», который запускает Docker-in-Docker в привилегированном режиме и может выполнять `helm upgrade` в неймспейсах окружений;
- маскированную переменную CI `REGISTRY_PASSWORD` с паролем пользователя хранилища образов в группе GitLab, где создаются проекты микросервисов;
- доступ кластера окружений к хранилищу образов для загрузки образа.

Файл `.gitlab-ci.yml`:

```go-html-template
stages:
  - test
  - build
  - deploy

variables:
  REGISTRY: {{ .registry }}
  REGISTRY_USER: {{ .registryUser }}
  IMAGE_NAME: {{ .registry }}/{{ .slug }}
  RELEASE_NAME: {{ .slug }}
  HELM_CHART_PATH: deploy/helm
  # Set by the deploy and delete processes of DDP.
  ACTION: ""
  ENVIRONMENT: ""
  INGRESS_HOST: ""
  VERSION_SHA: ""
  VERSION_IMAGE_TAG: ""

.runner:
  tags:
    - {{ .runnerTag }}

# Checks out the commit of the version and exports the tag of its image.
.version:
  variables:
    GIT_DEPTH: "0"
  before_script:
    - if { [ -n "$VERSION_SHA" ] && [ -z "$VERSION_IMAGE_TAG" ]; } || { [ -z "$VERSION_SHA" ] && [ -n "$VERSION_IMAGE_TAG" ]; }; then echo "VERSION_SHA and VERSION_IMAGE_TAG must be set together"; exit 1; fi
    - if [ -n "$VERSION_SHA" ]; then git checkout --detach "$VERSION_SHA"; fi
    - export IMAGE_TAG="${VERSION_IMAGE_TAG:-$CI_COMMIT_SHORT_SHA}"

# Runs in the pipelines of branches and merge requests, not in those of deploy and delete.
test:
  stage: test
  extends:
    - .runner
  image: golang:1.23-alpine
  script:
    - go test ./...
  rules:
    - if: $CI_PIPELINE_SOURCE == "api" && ($ACTION == "deploy" || $ACTION == "delete")
      when: never
    - when: on_success

build:
  stage: build
  extends:
    - .runner
    - .version
  image: docker:27
  services:
    - name: docker:27-dind
      alias: docker
  variables:
    DOCKER_HOST: tcp://docker:2375
    DOCKER_TLS_CERTDIR: ""
  before_script:
    - !reference [.version, before_script]
    - until docker info >/dev/null 2>&1; do sleep 1; done
    - echo "$REGISTRY_PASSWORD" | docker login "$REGISTRY" -u "$REGISTRY_USER" --password-stdin
  # An image is built once: a tag already in the registry is deployed as it is.
  script:
    - docker manifest inspect "$IMAGE_NAME:$IMAGE_TAG" >/dev/null 2>&1 || { docker build -t "$IMAGE_NAME:$IMAGE_TAG" . && docker push "$IMAGE_NAME:$IMAGE_TAG"; }
  rules:
    - if: $CI_PIPELINE_SOURCE == "api" && $ACTION == "deploy"

deploy:
  stage: deploy
  extends:
    - .runner
    - .version
  image:
    name: alpine/helm:3
    entrypoint: [""]
  script:
    - helm upgrade --install "$RELEASE_NAME" "$HELM_CHART_PATH"
      --namespace "$ENVIRONMENT"
      --set environment="$ENVIRONMENT"
      --set image.tag="$IMAGE_TAG"
      --set ingress.host="$INGRESS_HOST"
      --atomic --wait --timeout 5m
  rules:
    - if: $CI_PIPELINE_SOURCE == "api" && $ACTION == "deploy"
  needs:
    - build

delete:
  stage: deploy
  extends:
    - .runner
  image:
    name: alpine/helm:3
    entrypoint: [""]
  script:
    - helm uninstall "$RELEASE_NAME" --namespace "$ENVIRONMENT" --wait --timeout 5m
  rules:
    - if: $CI_PIPELINE_SOURCE == "api" && $ACTION == "delete"
  needs: []
```

В этом CI:

- `test` выполняется в pipeline веток и MR, потому что AI PDLC на стадии «Приёмка» ждёт pipeline MR. В pipeline развёртывания и удаления, которые запускает процесс, тестов нет;
- `GIT_DEPTH: "0"` загружает всю историю, чтобы CI мог перейти на коммит прошлого выпуска при откате;
- `build` собирает образ, только если тега ещё нет в хранилище: при откате выкатывается уже собранный образ прошлой версии;
- `deploy` берёт чарт из того же коммита, что и образ, а `--wait` завершает pipeline только после выката;
- `build`, `deploy` и `delete` выполняются только в pipeline с источником `api`, которые запускает процесс. Если CI отбрасывает такие pipeline, процесс развёртывания не сможет их запустить.

В файле `deploy/helm/templates/deployment.yaml` лейблы `ddp.deckhouse.io/*` связывают развёртывание в каталоге с микросервисом и системой, а лейбл окружения включает его в синхронизацию. DDP читает тег образа у первого контейнера, поэтому контейнер приложения стоит в списке первым:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Values.name }}
  labels:
    ddp.deckhouse.io/system: {{ .Values.system | quote }}
    ddp.deckhouse.io/microservice: {{ .Values.name | quote }}
    ddp.deckhouse.io/environment: {{ .Values.environment | quote }}
spec:
  replicas: 1
  selector:
    matchLabels:
      app: {{ .Values.name }}
  template:
    metadata:
      labels:
        app: {{ .Values.name }}
    spec:
      containers:
        - name: {{ .Values.name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - name: http
              containerPort: {{ .Values.port }}
          readinessProbe:
            tcpSocket:
              port: http
```

Файл `deploy/helm/templates/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Values.name }}
spec:
  selector:
    app: {{ .Values.name }}
  ports:
    - name: http
      port: 80
      targetPort: http
```

Файл `deploy/helm/templates/ingress.yaml` создаёт Ingress, когда процесс передал хост `INGRESS_HOST`. Ingress получает те же лейблы, что и развёртывание:

```yaml
{{- if .Values.ingress.host }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ .Values.name }}
  labels:
    ddp.deckhouse.io/system: {{ .Values.system | quote }}
    ddp.deckhouse.io/microservice: {{ .Values.name | quote }}
    ddp.deckhouse.io/environment: {{ .Values.environment | quote }}
spec:
  rules:
    - host: {{ .Values.ingress.host }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ .Values.name }}
                port:
                  name: http
{{- end }}
```

## Проверка пакета

Проверьте пакет утилитой `ddp-template`:

```shell
ddp-template lint ./go-service
```

Команда проверяет манифест, схему параметров, `.templateignore`, списки путей обновления и выполняет пробную отрисовку. Код завершения `0` означает, что ошибок нет.

Чтобы посмотреть результат отрисовки, создайте файл `test-values.yaml` с тестовыми значениями и отрисуйте пакет:

```yaml
slug: billing-api
name: Billing API
system: billing
port: 8080
registry: registry.example.com
registryUser: ci-pusher
runnerTag: docker
```

```shell
ddp-template render ./go-service --values ./test-values.yaml --output ./render-out
```

В директории `./render-out` появятся файлы репозитория: `cmd/billing-api/main.go`, `go.mod` с `module billing-api`, `.gitlab-ci.yml` с `IMAGE_NAME: registry.example.com/billing-api` и неизменённые Helm-шаблоны.

## Публикация

Опубликуйте версию `1.0.0` в хранилище образов:

```shell
export DDP_TEMPLATE_REGISTRY_TOKEN=<REGISTRY_TOKEN>
ddp-template publish ./go-service --version 1.0.0 \
  --registry registry.example.com \
  --repository-prefix ddp-templates
```

Где `<REGISTRY_TOKEN>` — токен хранилища образов с правами на запись.

Команда выводит JSON с полями `templateId`, `version`, `ociRef` и `sha256`. Опубликованную версию перезаписать нельзя: для изменений публикуйте новую версию.

## Синхронизация

Портал загружает версию при следующей синхронизации реестра шаблонов. Чтобы загрузить версию сразу:

1. Перейдите в раздел «Администрирование» → «Интеграции» → «Шаблоны» → «Запуски синхронизации».
1. Нажмите «Синхронизировать» и дождитесь статуса «Успех».
1. На вкладке «Шаблоны» найдите `go-service` версии `1.0.0` и убедитесь, что у неё статус «доступна» и тег «последняя».

Если поле «Идентификаторы репозиториев» подключения заполнено, добавьте в него `go-service` перед синхронизацией.

Если у версии статус «некорректна», причина указана в колонке «Причина статуса». Исправьте пакет и опубликуйте версию `1.0.1`.

## Привязка процессов

Привяжите к шаблону процессы в правилах маппинга главной:

1. Перейдите в раздел «Администрирование» → «Справочники» → «Правила маппинга» и откройте набор по умолчанию.
1. На вкладке «Маппинг каталога» раскройте «Микросервисы» → «Действия по шаблонам» и нажмите «Добавить шаблон».
1. Выберите шаблон `go-service` и процессы действий:
   - «Создать микросервис» — «Создать микросервис из шаблона»;
   - «Развернуть микросервис на окружение» — «Развернуть микросервис на окружение»;
   - «Удалить микросервис с окружения» — «Удалить микросервис с окружения»;
   - «Обновить микросервис из шаблона» — «Обновить микросервис из шаблона».
1. Нажмите «Сохранить».

## Проверка результата

Создайте микросервис из шаблона:

1. Откройте главную → «Микросервисы» и нажмите «Новый микросервис».
1. На шаге «Шаблон» выберите шаблон «Go service» и нажмите «Далее».
1. На шаге «Микросервис» заполните название `Billing API`, выберите систему и пространство GitLab и нажмите «Далее».
1. На шаге «Параметры» проверьте, что отображаются только поля «HTTP port», «Image registry», «Registry user» и «Runner tag». Укажите хранилище образов, его пользователя и тег Runner и нажмите «Создать микросервис».
1. В окне «Запустить процесс» нажмите «Запустить» и дождитесь завершения процесса.

Шаблон работает, если выполнены условия:

- в GitLab создан проект `billing-api` с файлами `cmd/billing-api/main.go` и `.ddp/template.lock.yaml`;
- в lock-файле указаны `templateId: go-service` и `templateVersion: 1.0.0`;
- в заголовке страницы микросервиса на главной отображаются шаблон `go-service` и его версия `1.0.0`.

Выпуск следующей версии шаблона и обновление микросервисов описаны в примере [«Выпуск новой версии шаблона и обновление микросервисов»](template-release-update/).
