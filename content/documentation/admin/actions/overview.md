---
title: Overview
description: Action configuration in Deckhouse Development Portal (DDP) — requests, form, entity updates, security, and authorization.
weight: 10
---

Actions are a Deckhouse Development Portal mechanism for running operations in external infrastructure systems and services. For example, actions can:

- create projects, variables, branches, tags, releases, and merge requests in [GitLab](../gitlab/);
- create resources in [Kubernetes](../kubernetes/) and retrieve them;
- create secrets in [Deckhouse Stronghold and HashiCorp Vault](../vault/), as well as clients in [Keycloak](../keycloak/);
- create projects in [SonarQube](../sonarqube/), products and engagements in [DefectDojo](../defectdojo/), projects in [CodeScoring](../codescoring/), and repositories, roles, users, and privileges in [Nexus Repository](../nexus/);
- create topics and ACLs in [Apache Kafka](../kafka/);
- perform helper actions for debugging and controlling process execution (for example, [Debug](../debug/) and [Wait](../wait/)).

An action can be bound to one or more resources. After that, it can be run for any entity of these resources.

An action used in process tasks cannot be deleted: the portal returns the `409` error with the list of such processes. To delete the action, first remove it from the tasks of these processes.

## Action configuration

### Basic information

When creating or editing an action, specify the basic information:

| Field | Required | Description |
| ----------------- | -------- | -------------------------------------------------------------------------------------------- |
| Name | Yes | Arbitrary action name |
| Identifier | Yes | Action identifier. Generated automatically from the name |
| Resource | No | One or more resources for which the action is available to run |
| Icon | No | Icon displayed on the action card |
| Owner | No | User account responsible for the action configuration and operation |
| Owning team | No | Team responsible for the action configuration and operation |
| Tags | No | Tags used to classify and search for actions |
| Description | No | Description in Markdown. Displayed when running the action or a process that contains the action |

### Request configuration

#### Action type

An action can be of the following types:

- **BuiltIn** (built-in): The action execution logic is defined within the portal. For built-in actions, select one of the preconfigured backends.
- **Webhook**: The action execution logic is fully configured by the user.

#### Restart parameters

If an action fails, the portal can retry it automatically. Configure retries in the **Restart parameters** section:

| Field | Description |
| -------------- | ----------------------------------------------------------------------------------------------------------------- |
| Max retries | How many times to retry execution after a failure. `0` means one attempt without retries |
| Base delay (s) | Delay in seconds before the first retry. The pause doubles before each subsequent attempt (exponential backoff) |

#### Request body format

For webhook actions, you can choose the format used to send the request body:

- JSON (default): The request body is sent in JSON format with the `Content-Type: application/json` header.
- **Form URL Encoded**: The request body is sent in the `application/x-www-form-urlencoded` format.

{{< alert level="info" >}}
When **Form URL Encoded** is selected, the request body must contain only flat key-value pairs. Nested structures and arrays are not supported in this format.
{{< /alert >}}

If the request body is empty, the webhook sends the request without a body and without the `Content-Type` header. This is how `GET` and `DELETE` requests are configured.

A webhook action succeeds only if the external system returns a `2xx` response code. The portal follows a redirect with the `Location` header itself and checks the code of the final response. A `3xx` response without a redirect, `4xx`, and `5xx` fail the action.

If the external system returns an error response code, the response body is saved in the action response: JSON as an object, anything else in the `raw_body` field. The action error text has the form `unexpected status code: <CODE>, response: <RESPONSE_BODY>`; the response body is truncated to 8192 bytes.

Example:

```yaml
token: {{ .credentials.token }}
```

#### Verbose logging

For webhook actions, the **Verbose logging** option is available. It enables detailed logging of the HTTP request and response:

- request URL;
- HTTP method;
- HTTP headers (including tokens);
- request body;
- response status code;
- response HTTP headers;
- response body.

When the option is enabled, all this data is written to the action run log. When the option is disabled, logging works in the standard mode.

{{< alert level="warning" >}}
Enabling verbose logging can write sensitive information (tokens, passwords, and so on) to the logs. Use this option with caution and only when debugging requires it.
{{< /alert >}}

#### Request body

Each action sends an HTTP request to a built-in backend or to the webhook backend URL. The request usually includes a request body (`body`) that describes what exactly is sent. The request body is defined in YAML.

Parameter values from the user form can be substituted into the request body with [Go template](https://pkg.go.dev/text/template) templates.

Example:

```yaml
project_id: {{ .property.project_id }}
```

With this request body, the `{{ .property.project_id }}` expression is replaced with the value of the `project_id` parameter that the user entered in the action launch form.

For built-in actions, the **Request body** parameter is the action configuration, and an example of this configuration is available.

### Properties

#### Property settings

The **Properties** tab defines the parameters available when the action is launched. Parameter types are described in [Properties](../../user/properties/).

The following options are available for each parameter:

- **Editable**: Allows the parameter value to be changed when the action is launched. If the option is off, the value cannot be changed.
- **Required**: Requires a value when the action is launched.
- **Hidden**: The parameter is not shown in the user form when the action is launched.

Regular parameters can have a default value that is filled in the form at launch. A parameter of the RelatedEntities type gets its values from the entity relations.

An action accepts only the parameters declared in the user form. If a parameter that is not in the form is passed at launch, for example, from a process or through the API, the run fails with the `action "<slug>" does not declare property <name>` error.

{{< alert level="info" >}}
If a regular hidden or non-editable parameter is not filled in automatically, set a default value.
The user cannot change it when launching the action.
{{< /alert >}}

The parameter description is shown at action launch with the "info" icon button. Fill in the description: it explains the purpose of the parameter and reduces the risk of errors at launch.

Parameter values can use [Go template](https://pkg.go.dev/text/template) functions. For example, the `{{ .entity.name }}` expression in a parameter value means that the name of the entity the action runs for is substituted at launch.

#### Related entities

A parameter of the RelatedEntities type gets the data of directly related entities.
It is configured on the **Properties** tab and used in standalone runs,
in processes, and in workflows.

The following settings are available for the parameter:

- **Source entity resource**: The resource of the entity the action runs for.
- **Relation direction**: **Parents — action entity is the child** gets the parents,
  and **Children — action entity is the parent** gets the children.
- **Relation type**: The resource relation used to select entities.
- **Result count**: **Any** allows a collection, and **Exactly one entity** requires one object.
  With automatic filling, the number of matches after filtering is checked;
  with manual selection, the number of selected objects is checked.
- **Filter conditions**: Optional conditions for each related entity.
  **Combine conditions** defines whether all conditions or at least one must be met.

When created, the parameter is hidden, non-editable, and gets all matching entities automatically.
The **Editable** and **Hidden** options define how the parameter is filled:

| Editable | Hidden | Filling at launch |
| --- | --- | --- |
| Off | Any value | All matching entities are passed automatically; a value passed through the API is ignored |
| On | Off | The user selects one or more entities; the initial selection is empty |
| On | On | Without a passed value, all matching entities are used automatically; a selection passed through the API is checked and applied |

For manual selection, turn on **Editable** and turn off **Hidden**.
Even if one entity matches, select it in the launch form.
With **Any**, the **Required** option defines whether a selection is required;
with **Exactly one entity**, a selection is required.
For an automatic parameter, the **Required** option is off;
the **Exactly one entity** mode still requires exactly one match after filtering.

When passing an editable parameter through the API, specify a UUID string for **Exactly one entity**
or a UUID array for **Any**. For a hidden editable parameter, a missing key means
automatic filling, and an explicitly passed empty value means an empty selection.
Invalid, duplicate, unrelated, and filtered-out UUIDs are rejected.

In conditions, `.item` is the related entity, and `.entity` is the run entity.
To compare with input values, the following are available: regular parameters `.property`, workflow parameters
`.workflow`, process parameters `.process`, launch context `.context`, variables `.global` and `.team`,
and store `.store`. Conditions cannot refer to other RelatedEntities parameters,
credentials, or the action response.

For example, to filter by the `primary` boolean parameter, specify
`{{ .item.properties.primary }}` in the **Value to check** field and select the **True** operation.
To filter by the `environment` launch parameter, compare
`{{ .item.properties.environment }}` with `{{ .property.environment }}` for equality.

Click **Check source**, select the source entity, and click **Show related entities**.
The check shows the number of found and matching entities, the filtering result, and the JSON of each object.
It does not run the action and does not change entity parameters.
To check conditions with input values, expand **Advanced: input values for the check**.
For the `environment` example, set the context:

```json
{
  "property": {
    "environment": "production"
  }
}
```

These values are used only for the filtering check.

The result of a parameter with the `related` identifier is available in `.property.related` and is always an array,
including when one entity is selected. Each object contains the `slug`, `name`, `uuid`, and `properties` fields.
With manual selection, the order of the passed UUIDs is kept; an automatically obtained collection
is sorted by entity identifier and then by UUID.

To transfer the identifier and name of one related entity, select **Exactly one entity**.
On the **Update** tab, turn on the **Enable property update** switch and add rules:

| Source | Entity parameter |
| --- | --- |
| `{{ (index .property.related 0).slug }}` | `related_slug` |
| `{{ (index .property.related 0).name }}` | `related_name` |

The target parameters must be declared in the resource of the source entity.
The rules are applied after the action succeeds.
To write the entire collection as JSON text, use the `{{ .property.related | toJson }}` source.
To pass the array to subsequent tasks, configure [writing to the process store](../processes/store/#saving-related-entities).

Related entities are read with the permissions of the user who launched the action.
Access is checked before filtering: if at least one candidate is inaccessible, the action fails,
even if the conditions would exclude this entity.

The data is loaded before the action is executed. Its templates and the entity and store update rules
use one snapshot of the related data.
After approval, on the next loop pass, and on a forced retry of the step,
relations and permissions are checked again, and the collection is built from current data with the initial selection taken into account.
Automatic retries of the HTTP request use the snapshot of the current execution.

#### Property conditions

Parameters can be automatically hidden or shown in the user form depending on the value of a `Boolean` parameter. This is configured in the **Property conditions** section, where rules for showing or hiding the selected parameters are defined.

### Update

#### Templating contexts

All updates are performed only after the action completes successfully. The following templating contexts are available in Go templates:

| Context | Description | Example |
| ----------- | --------------------------------------------------------------------------- | ------------------------------------- |
| `.property` | Action parameters, including related entities | `{{ .property.repo }}` |
| `.response` | Parsed action response (JSON) | `{{ .response.id }}` |
| `.entity` | Parameters of the catalog entity the action runs for | `{{ .entity.slug }}` |
| `.workflow` | Workflow parameters | `{{ .workflow.branch }}` |
| `.process` | Process parameters | `{{ .process.releaseId }}` |
| `.global` | Global variables (variable set identifier, then key) | `{{ .global.myGroup.apiUrl }}` |
| `.team` | Variables of the team selected at launch | `{{ .team.token }}` |
| `.store` | Variables from the process store | `{{ .store.myKey }}` |
| `.context` | [Process launch context](../processes/overview/#launch-context), for example, data of the environment selected on the home page | `{{ .context.environment.slug }}` |

#### Entity parameter update

To enable parameter update, turn on the switch in the **Entity property updates** section header. The portal then applies the update rules and writes the values to the entity parameters.

| Field | Description |
| ------------------- | ------------------------------------------------------------------------- |
| Source | Go template of the value |
| Entity parameter | Identifier of the entity parameter in the catalog |

If the source renders an empty string, the rule is skipped, and the current value of the entity parameter does not change.

For example, when the "Create GitLab project" action is run, the response (`response`) contains the specification of the created project:

```json
{
  "id": "1",
  "...": "..."
}
```

To fill in the `repository_id` entity parameter right after the project is created in GitLab, specify the following in the update rules:

1. Source: `{{ .response.id }}`.
1. Entity parameter: `repository_id`.

#### Entity creation

To enable entity creation, turn on the switch in the **Creating entities** section header. The portal then automatically creates new entities in the selected resources by the specified rules. Rules are defined separately for each resource.

| Field | Description |
| ------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Owner is the run initiator | The user who launched the action becomes the owner of created entities. If the initiator is unknown (a run by an automation or a webhook), the user from the **Owner of created entities** field becomes the owner |
| Owner of created entities | Assigned as the owner of all entities the action creates in the catalog |
| Owning team of created entities | Assigned as the owning team of all entities the action creates in the catalog |
| Resource | Catalog resource the entity is created in: **Select** means a resource from the list, and **Resource from context** means a Go template of the resource UUID in the **Resource UUID template** field, for example, `{{ .context.microservice.resourceUuid }}` |
| Source (identifier) | Go template of the identifier of the entity being created |
| Source (name) | Go template of the name of the entity being created |
| Additional rules | Mapping of a Go template value to an entity parameter |

The identifier and name are required for each rule group. If the resource already has an entity with this identifier, creation is skipped.

In the **Resource from context** mode, one action creates entities in a resource that becomes known only at launch, for example, in the microservice resource passed in the [process launch context](../processes/overview/#launch-context). The template is evaluated with the same [templating contexts](#templating-contexts) as the other fields. In this mode, entity parameter identifiers in additional rules are entered manually. If the template does not return the UUID of an existing resource, the action run gets the `Update failed` status, and the error "Invalid resource of an entity creation rule: set either the resource or a template of its UUID; the template must give the UUID of an existing resource" is written to the run log.

For example, when the "Create GitLab project" action is run, the response can contain:

```json
{
  "id": "42",
  "name": "my-project",
  "...": "..."
}
```

To create an entity in the "GitLab projects" resource after the action succeeds, specify the following rules:

1. Resource: "GitLab projects".
1. Source (identifier): `{{ .response.id }}`.
1. Source (name): `{{ .response.name }}`.

If needed, add additional rules to fill in entity parameters, for example, map `{{ .response.path }}` to the `path` parameter.

#### Entity deletion

To enable entity deletion, turn on the switch in the **Deleting entities** section header. The portal then automatically deletes entities in the selected resources by the specified rules. Rules are defined separately for each resource.

| Field | Description |
| -------- | --------------------------------------------------------------------------- |
| Resource | Catalog resource that contains the entity to delete |
| Source | Go template of the entity identifier (for example, `{{ .response.id }}`) |

If the resource has no entity with the resulting identifier, deletion is skipped.

For example, when the "Delete GitLab project" action is run, the response can contain:

```json
{
  "id": "42",
  "...": "..."
}
```

To delete the entity in the "GitLab projects" resource after the action succeeds, specify the following rules:

1. Resource: "GitLab projects".
1. Source: `{{ .response.id }}`.

#### Entity relation creation

To enable relation creation, turn on the switch in the **Creating relations for the entity** section header. The portal then automatically creates new relations for the entity the action runs for by the specified rules.

Each rule relates the action entity to one entity on the other side. The action entity always becomes the second side of the relation. The **How to find the relation** field sets how the catalog relation is selected:

- **By catalog relation**: The relation is selected in the rule.
- **Relation between resources**: The portal takes the catalog relation between the resources of the two entities itself. Relations marked **Do not pick automatically** are skipped. If there is no matching relation or there are several, the action run fails with the names of both resources.

For the **By catalog relation** method, set the following fields:

| Field | Description |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Resource | Either of the two resources of the required relation: the selected resource loads the list of relations where it is the parent or the child |
| Relation | Resource relation in the catalog |
| Other side | **Parent** or **Child**: the role in the relation of the entity the rule finds |
| Entity identifier | Go template of the identifier of the other side entity in the catalog, for example, `{{ .response.group_slug }}` |

For the **Relation between resources** method, set **Other side** and the way to specify the entity in the **How to name it** field:

- **Entity UUID**: In the **Entity UUID (template)** field, set a Go template that returns the entity UUID, for example, `{{ .context.system.uuid }}`.
- **Resource and identifier**: Select **Resource of the other side** and set a Go template in the **Entity identifier** field.

A rule where the other side is set by none of these methods is not saved: the error "A rule names one side only: a relation and an identifier, a resource and an identifier, or an entity UUID" is shown.

#### Entity relation deletion

To enable relation deletion, turn on the switch in the **Deleting relations for the entity** section header. The portal then automatically deletes relations of the entity the action runs for by the specified rules.

The fields of a deletion rule are the same as the fields of a [relation creation](#entity-relation-creation) rule. For the **By catalog relation** method: if there is no matching relation, deletion is skipped. For the **Relation between resources** method: if there is no catalog relation between the resources or there are several, the action run fails with the names of both resources.

#### User credentials update

To enable credentials update, turn on the switch in the **Updating user credentials** section header. The action then automatically updates the user credentials according to the update rules.

| Field | Description |
| ------------------- | --------------------------------------- |
| Source | Go template of the value |
| Credentials type | Type of credentials to update |

For example, when running an action that returns a new API key in its response:

```json
{
  "apiKey": "new-api-key-12345",
  "...": "..."
}
```

To update the credentials, specify the following in the update rules:

1. Source: `{{ .response.apiKey }}`.
1. Credentials type: select the type of credentials to update.

By default, credentials are updated for the user who launched the action (the initiator).
To update the credentials of another user, enable the **Update credentials for specific user** option and select the user in the **User for credentials update** field.

#### Process store update

Rules from the **Updating process store** section apply only when the action runs as part of a process: after the action completes successfully, values are written to the run store by the specified rules, in list order.

| Field | Description |
| ----------- | -------------------------------------------------------------------------------------------------------------------- |
| When | Optional Go template; if empty, the rule always runs. Rendering result: `true`, `false`, `1`, or `0` |
| Operation | Set string, Set JSON, Append string, Append JSON, Merge JSON (shallow), Delete |
| Target | Dot-path in the store without a leading dot, for example, `deploy.job_id` or `notification.items` |
| Source | Go template of the value |

Other actions and process elements read the data through `{{ .store.<PATH> }}`. Inside a loop, the `{{ .store._loop.* }}` context is available in templates.

If there are no rules (the list is empty), nothing is written to the store when the action runs in a process.

For a detailed description of operations, rule examples, iterating over a collection, and viewing the store, see [Process store](../processes/store/).

#### Datasource synchronization

Datasource synchronization after an action brings the object that the action created or deleted in the external system into the catalog without waiting for the scheduled synchronization.

To enable synchronization, turn on the switch in the **Datasource synchronization** section header and select datasources in the **Datasources** field. Select the datasources that load the object created or deleted by the action into the catalog. If the switch is on, select at least one datasource.

Synchronization starts after the action succeeds and the update rules are applied. Synchronization runs in the background: the action does not wait for it to finish and does not fail if the synchronization fails. Deleted datasources are skipped.

To execute the next process step after the catalog is updated, add the [Datasource](../processes/overview/#datasource) element with the same datasources after the action. Select **Wait for the current sync** to wait for the run already requested, or **Fresh data is required** if the datasource must be read after the process enters this step.

### Security

#### Execution conditions

The action is executed only if the entity status matches one of the values selected in the status field. If no restrictions are set, this condition does not apply.

#### Masking action fields

For each action, you can enable masking of fields that can contain sensitive information.

If this option is enabled, the following is hidden in the action run records:

- values of all filled-in parameters;
- request body (`body`);
- response (`response`) generated as a result of execution.

#### Temporary response

For each action, you can enable the **Temporary response** option. It restricts access to the action execution result and hides it from other users.

If the option is enabled, after the action succeeds, the response:

- is saved as temporary and shown only to the user who launched the action;
- is removed from the regular response field so that other users cannot access it.

Other users see only the encrypted temporary response instead of the response content.

The action initiator can delete the temporary response manually.

{{< alert level="info" >}}
The temporary response is available only to the action initiator. Other users cannot view its content and cannot delete it.
{{< /alert >}}

#### Approval

You can enable mandatory approval for an action and set the number of approvers. In this case, the action does not run until the specified number of approvals is received from the specified users.

The current number of approvals and the list of users whose approval is expected are shown in the action run table of the corresponding entity.

If approval is required from a specific user, they get a notification in the web interface.

#### Approval notifications

When approval is enabled, you can enable notifications and specify the sending method. If sending to a URL is selected, specify the webhook address, optionally disable verification of the server TLS certificate, and add extra HTTP request headers.

### Authorization

#### Use external service

Select the external services the action can run for. If several external services are added, a specific one can be selected at launch.

#### URL and HTTP headers

Specify the address the request is sent to and the HTTP headers.

The webhook action URL supports Go templates, including `{{ if }}` conditions.

Headers support Go templates of the form `{{ .credentials.<CREDENTIALS_TYPE_IDENTIFIER> }}` for substituting user credentials.

#### Select account for execution

By default, external infrastructure services are accessed with the credentials of the user who launched the action. To run the action on behalf of a specific account, enable the **Select account for execution** option and select the account in the **Account for execution** field.

For actions launched as automation events, the account for execution is required.

#### Credentials

For built-in actions, the portal predefines the set of required credentials. Their identifiers are loaded when the built-in backend is selected. For each identifier, select the credentials type to use.

For webhook actions, credentials can be accessed in the request body with the `{{ .credentials.<CREDENTIALS_TYPE_IDENTIFIER> }}` construct.

#### HTTP method

For webhook actions, the HTTP method of the outgoing request is set. If the method is not set, `POST` is used.

## Action runs

### Action run records

Each action run creates a record that contains the initiator, the execution status, and a detailed log. Run records of each entity are available on the entity page on the **Actions** tab in the **Execution history** table. If the action requires approval, it is given on the same tab.

Above the table, the **What you can run** block shows the list of actions available for the entity and a search through the actions. Recently run actions and the status of their last run are also shown in the **Launch** block on the **Overview** tab.
Records in the table are grouped by status: **All**, **Active**, **Awaiting approval**, **Created**, **Successful**, **With problems**, **Canceled**, and **Skipped**. An expanded record row shows the latest log lines.

A run record can be deleted, or the action can be run again. Running again creates a new record. The permissions required to view, cancel, rerun, and delete records are described in the [Action run records](../security/rbac/#action-run-records) section of the role model.

### Run logging

For each action run, a record that contains the full execution log is created in the database.

The `actions.logging.enabled` module parameter controls whether run logs are output to `stdout`: with `true`, the logs are output; with `false` (default), they are not.
Set the parameter in the `settings` section of ModuleConfig `development-platform` or in the Deckhouse Platform web interface.

{{< alert level="info" >}}
Records with the full run log are created in the database regardless of the `actions.logging.enabled` value.
{{< /alert >}}

The minimum level of messages in the run log shown in the web interface is set by the `logger.executionLevel` module parameter. The default is `info`: messages of the `debug` level are not shown.

### Action run statuses

Each action run creates a record with a status. Possible statuses:

- `Created`: The record is created, but the action has not run yet.
- `Unapproved`: The action is waiting for approval.
- `Running`: The action is running.
- `Failed`: The action failed.
- `Update failed`: The action completed, but updating the entity parameters failed.
- `Success`: The action completed successfully.
- `Retrying`: The action failed, and a retry is in progress.
- `Warning`: The action completed, but some operations failed. For example, the CreateGitlabProjectVariables action could not create some of the variables.
- `Declined`: The action did not run because the entity status does not match the [execution conditions](#execution-conditions).
- `Skipped`: The action did not run because it is disabled in the process launch configuration, or the process completed successfully without reaching the task, for example, along another branch of an exclusive gateway.
- `Canceled`: The run was canceled by a user or because the process was stopped.
