---
title: Process store
description: Update rules, nested paths, write operations, loop context, and viewing the store during a process run.
weight: 20
params:
  relatedLinks:
    - title: "Processes overview"
      url: ../overview/
    - title: "Updating the process store from actions"
      url: ../../actions/overview/#process-store-update
    - title: "Templating: process store"
      url: ../../../user/templating/#process-store
---

The process store is a JSON object shared by one process run. Tasks use it to pass data to each other: identifiers, arrays for loop iteration, intermediate results, and generated texts.

Writing is done **only by rules** in the configuration of actions and **Template** elements, and by the elements that write their result under a specified key: **AI agent** writes the [agent result](overview/#agent-result), **Decision** writes the user answer, and **Call process** writes the [outcome and outputs of the child run](overview/#call-result). Reading is done through Go templates `{{ .store.<PATH> }}` in the request body, gateway conditions, and other fields that support templating.

## Data model

- **One store per run**: Each process instance has its own store; it is kept between steps and available when viewing the run. A forced retry of the process clears the store.
- **Nested paths**: Keys are specified as dot-paths without a leading dot: `notification.module_name`, `ctx.job.id`. Intermediate objects are created automatically. The **Template** and **AI agent** elements write values in the same way: the `notification.summary` key adds to the `notification` object and does not create a key with a dot in its name.
- **Occupied path**: If a path goes through a value that is not an object, for example, the `notification.module_name.short` key when `notification.module_name` holds a string, the **Template** and **AI agent** elements fail with the `write store key` error.
- **Array indices**: A path can refer to an array item: `items[0].status`, `branches[2].name`. An index is from 0 to 10000. The path syntax in the **Target** field is checked when the action is saved: an invalid path is rejected with the error "Invalid target: use dot-separated keys, with array indices in brackets up to 10000 (e.g. items[2].name)". The path in the **Output store key** fields of the **Template** and **AI agent** elements is checked when the process is started: a process with an invalid path does not start. The path in the **Result store key** field of the **Call process** element is checked when the process is saved.
- **Value types**: Depending on the operation, strings, numbers, objects, and JSON arrays get to the store. The **Set string** and **Append string** operations always work with strings; operations with the JSON suffix store the parsed structure.

{{< alert level="info" >}}
The `_loop` service key is filled by the process engine while a loop is running. Do not write to `_loop` with action rules; use it only for reading in templates.
{{< /alert >}}

## Store update rules

Rules are configured in the action on the **Update** tab in the **Updating process store** section. They run **after the action completes successfully**, **in list order**. Each subsequent rule sees the changes made by the previous rules of the same action.

In the process task configuration, the rules are shown in read-only mode; to change them, open the action from the task side panel.

### Rule fields

| Field | Required | Description |
| ---- | -------------- | -------- |
| When | No | Go template. An empty value means the rule always runs. After rendering, the result must be `true`, `false`, `1`, or `0`; otherwise, the rule is skipped |
| Operation | Yes | How the value at the **Target** path is changed |
| Target | Yes | Dot-path in the store without a leading dot |
| Source | Yes* | Go template of the value. Not used for the **Delete** operation |

### Operations

| Operation | Result |
| -------- | --------- |
| Set string | Replaces the value at the path with the text string from the source; JSON is not parsed |
| Set JSON | Replaces the value with the parsed JSON (object, array, number, boolean) from the source template |
| Append string | Appends text to the existing string at the path; if the key does not exist, a string is created. Not applicable to numbers and arrays |
| Append JSON | Adds one JSON item to the array at the path; if the array does not exist, an empty array is created |
| Merge JSON (shallow) | Merges the JSON object from the source with the object at the path: top-level keys are overwritten, nested objects are replaced entirely |
| Delete | Deletes the key at the path |

For the **Set JSON**, **Append JSON**, and **Merge JSON** operations, the source must render valid JSON: pass the value through `toJSON`, for example, `{{ toJSON .response.items }}`. If the source is a single path, such as `{{ .response.items }}`, the portal substitutes the value at this path without serialization.

### Rule examples

**Save an identifier from the action response:**

| When | Operation | Target | Source |
| ------- | -------- | ---- | -------- |
| | Set string | `deploy.job_id` | `{{ .response.id }}` |

**Write an array for a subsequent loop:**

| When | Operation | Target | Source |
| ------- | -------- | ---- | -------- |
| | Set JSON | `notification.engagements` | `{{ toJSON .response.engagements }}` |

**Append a string to a log:**

| When | Operation | Target | Source |
| ------- | -------- | ---- | -------- |
| | Append string | `run.log` | `step {{ .store._loop.index }}: ok\n` |

**Update only part of an object:**

| When | Operation | Target | Source |
| ------- | -------- | ---- | -------- |
| | Merge JSON (shallow) | `meta` | `{{ toJSON (dict "status" "ready" "updated_by" .entity.slug) }}` |

**Run a rule only on the first loop iteration:**

| When | Operation | Target | Source |
| ------- | -------- | ---- | -------- |
| `{{ .store._loop.first }}` | Set string | `run.started_at` | `{{ now }}` |

**Delete a temporary key after use:**

| When | Operation | Target | Source |
| ------- | -------- | ---- | -------- |
| | Delete | `temp.payload` | |

### Saving related entities

To pass the result of the [RelatedEntities](../actions/overview/#related-entities) action parameter to subsequent tasks, turn on **Enable process store update** and add a rule.
For a parameter with the `related` identifier, set:

| When | Operation | Target | Source |
| --- | --- | --- | --- |
| — | Set JSON | `relations.related` | `{{ toJson .property.related }}` |

After the action succeeds, an array of objects is available in `.store.relations.related`,
including the case of a single entity. Subsequent tasks can read its fields or use the array
as a loop collection. The entity and store update rules get the same snapshot as the action templates.

### Loop context panel

The action rule editor has the **Loop context** panel: it shows the loop context keys (`_loop.item`, `_loop.index`, and others). Click a key to insert it into a rule.

## Reading from the store

In process templates, use:

```go-text-template
{{ .store.<PATH> }}
```

For nested fields, the path matches the **Target** in the write rules:

```go-text-template
{{ .store.notification.module_name }}
```

Read an array item with the `index` function:

```go-text-template
{{ (index .store.items 0).id }}
```

An index in square brackets, such as `items[0].id`, works only in write paths, for example, in the **Target** field of write rules. In a Go template, such a path fails the step.

Process launch parameters are available in a separate context:

```go-text-template
{{ .process.<PARAMETER_IDENTIFIER> }}
```

For details on templating contexts, see [Templating](../../user/templating/).

{{< alert level="warning" >}}
If a key is not in the store (the action has not run yet, the rule did not fire, or the condition was false), the `{{ .store.<PATH> }}` template fails the step. Make sure the preceding tasks have written the required data.
{{< /alert >}}

## Loop context `_loop`

While the loop body is running, the `_loop` object is available in the store:

| Key | Description |
| ---- | -------- |
| `_loop.item` | Current collection item (the **Foreach collection** mode) or the iteration number starting from 1 (the **Fixed count** mode) |
| `_loop.index` | Iteration index starting from 0 |
| `_loop.total` | Total number of iterations |
| `_loop.first` | `true` on the first iteration |
| `_loop.last` | `true` on the last iteration |
| `_loop.parent` | Context of the parent loop for nested loops |
| `_loop.loop_element_uuid` | UUID of the **Loop** element |

Examples in templates:

```go-text-template
{{ .store._loop.item.name }}
{{ .store._loop.item.scan_type }}
{{ .store._loop.index }}
```

In exclusive gateway conditions inside a loop:

```go-text-template
{{ eq .store._loop.item.branch .store.current_branch_tag }}
```

## Looping over a collection from the store

The **Loop** element supports two modes (the **Loop mode** field):

1. **Fixed count**: The body runs a specified number of times (1–10000). `_loop.item` holds the iteration number (1, 2, 3…).
1. **Foreach collection**: When the process enters the loop, the **Collection template** Go template is evaluated; each item of the resulting **JSON array** is one iteration. The array can contain up to 10,000 items.

### Collection template

The recommended option is a path to an array already written to the store by a previous task:

```go-text-template
{{ .store.notification.engagements }}
```

An alternative is to build the array in the template:

```go-text-template
{{ toJSON .store.modules }}
```

**Edge cases:**

- An empty array or a missing key means 0 iterations and following the **Exit** connection; a warning appears in the process log.
- A string that holds a JSON array, for example, the result of a **Set string** rule with the `{{ toJSON .response.items }}` source, is parsed as an array.
- A value at the path that is not a JSON array causes a validation or loop execution error.

### Scenario: iterating over a list from an API

1. **Task** "Get engagements": a **Set JSON** rule, target `notification.engagements`, source `{{ toJSON .response.engagements }}`.
1. **Loop** in the **Foreach collection** mode, collection template `{{ .store.notification.engagements }}`.
1. **Task** in the loop body: use `{{ .store._loop.item.id }}` and `{{ .store._loop.item.name }}` in the request body.
1. **Exclusive gateway** in the body: a condition on an item field, for example, the left value `{{ .store._loop.item.status }}` and the right value `active`.
1. **Exit** connection: continuation after all items are processed.

## The Template element

The **Template** element evaluates a Go template when the process passes it and writes a **string** to the store. JSON in the result is not parsed: the text is stored as is.

| Field | Description |
| ---- | -------- |
| Template body | Go template; `{{ .store.* }}` and `{{ .process.* }}` are available and, inside a loop, `{{ .store._loop.* }}` |
| Output store key | Destination dot-path, for example, `rendered_message` or `notification.summary` |
| Format hint | Hint used when viewing the run (`text`, `markdown`, `html`, `json`); does not affect the write |

Example body:

```go-text-template
## Report for {{ .store._loop.item.name }}

Status: {{ .store._loop.item.status }}
Owner: {{ .store._loop.item.owner }}
```

Subsequent tasks read the result through `{{ .store.rendered_message }}` or the corresponding path.

## Exchanging data between processes

Each run has its own store: a child run created by the [Call process element](overview/#call-process) does not see the store of the parent run, and the parent run does not see the store of the child run.

Data is passed as follows:

- To the child run: through the **Process properties** and **Launch context** fields of the step, for example, `{{ .store.build.version }}`. The child run reads them as `{{ .process.<PARAMETER_IDENTIFIER> }}` and `{{ .context.<KEY> }}`.
- From the child run: through [process outputs](overview/#process-outputs). The step writes them under the key from the **Result store key** field, and subsequent steps read them as `{{ .store.<KEY>.outputs.<OUTPUT_IDENTIFIER> }}`.

## Viewing the store during execution

On the process run visualization screen, open the **Store** tab:

- **Tree**: Navigation through nested keys; the type and value of the selected node are shown on the right.
- **JSON**: The full store contents in JSON format.

You can copy a value and refresh the data. The store contents together with the run description and the log are downloaded with the **Download diagnostics** button in the process run window.

The task side panel on the run diagram shows the **Process store update rules** of the selected action. Compare them with the actual store contents to find a rule that did not fire.

## Process log and debugging

The visualization panel provides:

- **Process run log**: Collapsed under the diagram by default and expanded with the **Show log** button; also available to the left of the diagram and in a separate window. For details, see [Process log](overview/#process-log).
- **Download diagnostics**: A JSON file with the run description, the store contents, and the full log.
- Messages about an empty loop collection and skipped store rules.

If a template error occurs or a rule with a JSON operation gets invalid JSON, this rule can be skipped (with a warning in the log), and the other rules of the same action continue to run.
