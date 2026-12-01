---
title: MCP server
description: Connecting external AI clients to Deckhouse Development Portal and using built-in and collection tools over MCP.
---

{{< alert level="warning" >}}
The MCP server is a Preview feature. The set of tools and the API may change in future releases without backward compatibility.
{{< /alert >}}

The MCP server is a Deckhouse Development Portal component that implements the Model Context Protocol (MCP) and lets external AI clients, such as LM Studio, Claude Desktop, and others, interact with the portal.
The server uses JSON-RPC 2.0 and provides tools for working with portal resources and proxying requests to external infrastructure services.

MCP is an open protocol for connecting AI models to external systems. For details about the protocol, refer to the [official MCP website](https://modelcontextprotocol.io/).

{{< alert level="info" >}}
All tools of the portal and of connected servers are available [through the MCP collections](../mcp-management/#mcp-collections) that the user has access to. MCP servers, custom MCP tools, and collections are configured in [MCP management](../mcp-management/).
{{< /alert >}}

## Available tools

Portal tools include API operations and specialized tools with the `curated_` prefix. Any tool must be included in an MCP collection available to the user. Tools of the `external` type become available [after the MCP server catalog is synchronized](../mcp-management/#mcp-servers) and [the tools are added to an MCP collection](../mcp-management/#mcp-collections). Tools of the `custom` type are [created manually](../mcp-management/#mcp-tools) in the **MCP tools** subsection and become available after they are added to an MCP collection.

### Tool names

In an MCP client, use the name from `tools/list`. The platform agent and the OpenCode agent of a workspace show the same tools to the model with the additional `ddp_` prefix. When configuring a collection, select the name without this prefix:

| Purpose | MCP client and collection catalog | Name for the agent model |
| --- | --- | --- |
| API operation | `get_resources` | `ddp_get_resources` |
| Catalog explorer | `query_catalog` | `ddp_query_catalog` |
| Specialized process run | `curated_run_process` | `ddp_curated_run_process` |
| Skill reading | `curated_get_skill` | `ddp_curated_get_skill` |

The names below are the names for an MCP client and the collection catalog. In instructions for the platform agent, add `ddp_`; an external agent can define its own representation of names for the model.

Tools of connected MCP servers are named `<server identifier>__<tool name on the server>`, for example, `docs__search` for the `search` tool of the server with the `docs` identifier. A double underscore in the tool name on the server is replaced with a single one.

### API operation tools

API operation tools are created from the published operations of the portal REST API: the tool name matches the operation identifier, for example, `get_resources` and `get_resource_entities`. **AI** → **MCP** → **Catalog** shows the tool names, their descriptions, and the corresponding HTTP methods and API paths. Click a tool name to open the schema of its arguments.

The tools are organized into groups. A group can be added to an MCP collection as a whole:

| Group | Tools |
| --- | --- |
| **Catalog** | Catalog resources, entities, properties, relations, and tags |
| **Catalog explorer** | Entity search and counting, catalog schema, relations, process runs, and run checks. For details, refer to [Catalog tools](#catalog-tools) |
| **Actions** | Actions, execution records, approvals, cancellation, and retries |
| **Processes and automations** | Processes and their elements, process runs, workflows, and automations |
| **AI agents** | AI providers and their templates, agent sources and external agents, agent runs, chat history, and usage statistics |
| **AI skills** | Skills with drafts and versions, skill sources |
| **MCP** | MCP servers, custom tools, collections, the tool catalog, and the call history |
| **Workspaces** | Workspaces and their templates, lifecycle, IDE access, binding to chats, and diagnostics |
| **Configuration and templates** | Catalog configuration, datasets, packs and template registries, mappings, and global variables |
| **Data sources and integrations** | Data sources, imported records, synchronization, external services, and webhooks |
| **Portal interface** | Dashboards, widgets and their data, icons, home page mappings, and visibility settings |
| **Users and teams** | Users, teams, team members, team variables, and filtering rules |
| **Access and security** | Roles and role bindings, permission checks, API tokens, credentials, trusted certificates, and encryption keys |
| **Diagnostics** | Resource health, events, system alerts, and audit logs |
| **Curated** | Specialized tools with the `curated_` prefix, described below |

A new API operation automatically appears in its group and in all collections where the group is added as a whole.

The tool arguments are described in `inputSchema` of the `tools/list` response. For example, `run_process` is an API operation, and `curated_run_process` is a specialized tool with the parameters described below. Their arguments differ.

Argument names can differ from REST API parameter names: for example, `filters[status]` is passed as `filters_status`, and `uuids[]` as `uuids`. Use the names from `inputSchema`; the portal converts them into API parameters when the tool is called.

The result of an operation tool contains the HTTP status, the content type, the encoding, and the response body. For example:

```json
{
  "status": 200,
  "contentType": "application/json; charset=utf-8",
  "encoding": "json",
  "body": []
}
```

For JSON, the body is passed as JSON. Other formats use `encoding: "base64"`. A failed call returns an MCP result with `isError: true`; **Catalog explorer** errors also explain how to fix the request.

### Catalog tools

Tools of the **Catalog explorer** group search and count entities, get the property schema and the relation graph, analyze process runs, and check whether a process is ready to run. All these tools only read data; the readiness check does not run the process.

Results and counters are limited to the data available to the user. If at least one entity is visible, the tools also show the schema of its resource for property queries. Relation traversal does not pass through unavailable entities.

The collection catalog and external MCP clients use the following names. For the platform agent model and OpenCode, `ddp_` is added to them, for example, `ddp_query_catalog`:

| Tool | Purpose |
| --- | --- |
| `describe_me` | Current user, teams, roles, permissions, time, and time zone |
| `get_catalog_schema` | Visible resources, properties, and relation types; with `resource`, details of one resource |
| `search_catalog` | Search for resources, teams, and entities by words |
| `query_catalog` | Filtering, counting, and grouping of entities |
| `get_entity_summary` | Entity card with properties, checks, relations, and recent runs |
| `get_entity_relation_graph` | Relation traversal with depth and path from the source entity |
| `list_process_runs` | Search, counting, and grouping of process runs |
| `get_process_run` | Run diagnostics based on the events of the current attempt: errors, approvals, retries, and timers |
| `find_operations` | Processes and actions that are available for reading and bound to the entity resource |
| `check_process_readiness` | Check of the process launch parameters and conditions without running it |

The description and exact arguments are available in **AI** → **MCP** → **Catalog** and in `inputSchema` of the `tools/list` response.

The following examples show the `params` object for `tools/call`. To pass an API request body, use the `body` argument. First call `get_catalog_schema` to find out the existing identifiers of resources, properties, and relations. Replace the `services` and `language` identifiers in the example with the values of your installation.

#### Entities of my teams

The request groups the services of the current user's teams by programming language:

```json
{
  "name": "query_catalog",
  "arguments": {
    "body": {
      "resource": "services",
      "where": {"field": "team", "op": "in", "value": {"context": "myTeams"}},
      "groupBy": "properties.language"
    }
  }
}
```

`{"context":"myTeams"}` substitutes the teams of the calling user. To filter by owner, use `{"context":"me"}`. `countOnly: true` returns the number of entities without the list; `groupBy` returns groups with their counters. In a grouped response, `total` is the number of groups and `entities` is the number of found entities.

To select by several conditions, combine them in `where.and` or `where.or`. The `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `contains`, `containsAny`, `isEmpty`, `isNotEmpty`, and `between` comparisons are available; the set depends on the field type. Access to `properties.<PROPERTY_SLUG>` requires the `resource` parameter.

#### Failed runs from yesterday

The request selects runs with the `Failed` status for the previous calendar day in the Moscow time zone:

```json
{
  "name": "list_process_runs",
  "arguments": {
    "body": {
      "status": ["Failed"],
      "team": {"context": "myTeams"},
      "since": {"calendar": "day", "offset": -1},
      "timezone": "Europe/Moscow",
      "limit": 20
    }
  }
}
```

For a sliding period, use `since: {"last":"24h"}`. `countOnly: true` returns the number of runs; `groupBy` groups them by `status`, `process`, `initiator`, `entity`, or `day`. These two modes cannot be combined. For diagnostics, pass the UUID of the found run to `get_process_run` as `run_uuid`.

In the chat, the portal passes the browser time zone. An external MCP client sets `timezone` explicitly; without it, UTC is used. An unknown time zone makes the request fail.

#### Checking before running a process

Before running a process, use the following sequence:

1. Find the entity with `search_catalog` and get the available operations with `find_operations`.
1. Pass the resource, entity, and process UUIDs to `check_process_readiness`. In `body`, specify the launch values: `selectedProperties`, `actions`, `context`, `skippedElementUuids`, and `agentProviderRefs` when they are needed.
1. Check `ready`, `blockers`, and `approvalRequired`. The check returns the first blocker; fix it following the hint and call the tool again. Default values are not substituted here.
1. To run the process, call the `run_process` API operation or the specialized `curated_run_process` tool with its own argument schema separately.

The check requires `control:processes` globally, on the resource, or on the entity. An operation that can be read is not necessarily available for running. The state can change between the check and the run, so the final result is determined by the run response.

#### Limits and incomplete responses

When working with lists, take into account the response size and the request limits:

- `limit` is `20` by default, with a maximum of `500`. If `hasMore: true`, continue with `offset` increased by `returned`. If the response size is limited, there can be fewer rows than requested.
- For the relation graph, `depth` is set from `1` to `5`. If `truncated: true`, follow `hints`: specify the relation type, the depth, or the limit. The graph does not support `offset`.
- The `where` tree allows up to four nesting levels and 20 conditions. If the request is too complex, narrow the selection or the relation traversal depth.
- The `get_entity_summary` card shortens long descriptions and values. To get the full field, use `query_catalog` with `fields` and a filter by UUID.
- Run diagnostics marks missing facts in `unknown`. A missing next retry time or step event cannot be treated as a confirmation of an error.

When the tool rejects a request, it returns `isError: true` with the reason and a hint. Fix the specified argument, clarify an ambiguous reference, or reduce the request.

### curated_get_external_data

Sends an HTTP request to an external service with the user's credentials.

Parameters:

| Name                       | Type   | Required | Description                                                            |
|----------------------------|--------|----------|------------------------------------------------------------------------|
| `external_service_uuid`    | String | Yes      | External service UUID                                                  |
| `query`                    | String | Yes      | Request description, for example, "get the pipelines of project 123"   |
| `api_path`                 | String | Yes      | API path with request parameters, for example, pagination              |
| `method`                   | String | No       | HTTP method. Default: `GET`                                            |
| `body`                     | String | No       | Request body for POST, PUT, or PATCH (JSON string)                     |

Credentials and headers are taken from the external service settings in the portal.

Returns: The result of the HTTP request to the external service.

Example:

```text
Get a list of projects from the external GitLab service
```

---

### curated_get_processes

Gets a list of processes with their launch parameters.

Parameters:

| Name | Type | Required | Description |
|---|---|---|---|
| `include_step_properties` | Boolean | No | Also return the process tasks that accept their own action parameter values. Disabled by default |

Returns: For each process, the UUID, identifier, name, description, resources, launch parameters (`properties`), declared [process outputs](../admin/processes/overview/#process-outputs) (`outputs`: identifier, name, description, type, and whether the output is required), and the launch context paths that the process reads (`contextPaths`). With `include_step_properties`, it also returns the process tasks with action parameters (`steps`). The `contextPathsComplete` field shows whether action bodies were taken into account when collecting the paths; before preparing a run, request `include_step_properties: true`. The schema of process elements is not returned.

Example:

```text
Get a list of processes
```

---

### curated_get_service_templates

Gets microservice templates from the template registry.

Parameters:

| Name | Type | Required | Description |
|---|---|---|---|
| `include_all_versions` | Boolean | No | Return all synchronized template versions. By default, only the current version is returned |

Returns: For each template, `templateId`, `version`, `source`, the name, description, language, the current version flag, and the template parameters (`values`). The `templateId`, `version`, and `source` values are passed to the launch context of the microservice creation process as `context.template`.

Example:

```text
Get a list of service templates
```

---

### curated_run_process

Runs a process for an entity.

Parameters:

| Name | Type | Required | Description |
|---|---|---|---|
| `process_uuid` | String | Yes | Process UUID |
| `entity_uuid` | String | Yes | UUID of an entity of the resource that the process is bound to |
| `properties` | Object | Yes | Process launch parameters: parameter identifier → value. Parameters that are not passed get their default values. If there is nothing to set, pass `{}` |
| `context` | Object | No | [Launch context](../admin/processes/overview/#launch-context), available in process templates as `.context` |
| `action_properties` | Object | No | Values of task action parameters: task UUID → "parameter identifier → value" object. Task UUIDs and parameters are returned by `curated_get_processes` with `include_step_properties` |
| `skipped_element_uuids` | Array | No | UUIDs of **AI agent** and **Template** elements that are skipped in this run |
| `agent_provider_refs` | Object | No | AI providers for **AI agent** elements: element UUID → provider name |

Returns: A run message and the UUID of the created process run (`instanceUUID`).

The number of concurrent runs of a process on one entity is limited by the [process setting](../admin/processes/overview/#concurrent-runs); by default, one run. A run over the limit is rejected. `find_operations` shows the limit and the number of active runs.
Read the run result with `curated_get_process_instance`.
The run requires the `control:processes` permission at the portal, resource, or entity level.

Example:

```text
Run the "Deploy" process for the "api-gateway" entity with version 1.4.0
```

---

### curated_get_process_instance

Gets one process run with its result and store.

Parameters:

| Name | Type | Required | Description |
|---|---|---|---|
| `entity_uuid` | String | Yes | Entity UUID |
| `instance_uuid` | String | Yes | Process run UUID from `get_entity_process_history` or from the `curated_run_process` response |
| `wait_seconds` | Number | No | Number of seconds to wait for the run to finish, up to 45. Without the parameter, the response is returned immediately |

Returns: The run status, time, active elements, result, and the [process store](../admin/processes/store/). For the `Failed`, `Timeout`, and `Partially Completed` statuses, the response contains the `failureReason` field: the element where the error occurred, the final message, and the last log lines of this element.

The run result is passed in the following fields:

- `outputs`: Values of the process outputs: output identifier → value. The field is filled in after the run finishes: with the `Completed` status, all declared outputs; with another final status, only the computed ones. If the result is empty, the field is absent; determine whether the run has finished by its status.
- `outputErrors`: Violations of the output declaration that made the run finish with the `Failed` status: the output identifier, the code (`missing`, `render_failed`, `type_mismatch`, or `too_large`), and the message.
- `parent`: The parent run if the run was started by a process call step of another process: the UUIDs of the run, entity, and process, the process name, the step, and the `wait` or `detached` mode.
- `pendingDecisions`: Decision steps that the run is waiting for: the question, options, and recipients.

Example:

```text
Show the result of the process instance 3fa85f64-5717-4562-b3fc-2c963f66afa6
```

### Skills

Skill reading tools pass instructions and additional files:

| Tool | Arguments | Result |
| --- | --- | --- |
| `curated_list_skills` | Optional string `q` | Skills available to the user with descriptions and latest versions |
| `curated_get_skill` | Required `name`, optional `version` | `SKILL.md` text, version, and file list |
| `curated_get_skill_file` | Required `name` and `path`, optional `version` | Text of an additional file |

In a regular MCP client, a version is selected by its label; without a label, the latest active version is used. In an agent run, access is limited to the skills assigned to the agent and their pinned versions. `curated_get_skill_file` does not read binary files and files larger than 1 MiB.

### Workspaces

The tools let you prepare a [workspace](workspaces/) from a chat:

| Tool | Arguments | Result |
| --- | --- | --- |
| `curated_get_workspace_templates` | None | Available templates with an active version, repository settings, and parameters |
| `curated_create_workspace` | Required `template_uuid`, `name`, `ttl_hours`; optional `provider`, `repository_url`, `base_ref`, `entity_uuid`, `parameters` | State of the created workspace; the operation runs asynchronously |
| `curated_get_workspace` | Required `workspace_uuid`, optional `wait_seconds` up to 45 | Status, readiness, last error, and active operation |
| `curated_attach_workspace` | Required `workspace_uuid` | Attaching the workspace to the current chat |

You can omit `provider` when a suitable provider is already set in the chat context. When calling the tool outside such a context, specify it explicitly. `parameters` is an object with the values of template variables; `ttl_hours` is an integer from 1 to 720.

`curated_attach_workspace` works only in the context of an agent that answers in a portal chat. Use the following sequence: get the templates, create a workspace, wait until it is ready, and attach it to the chat.

## Connecting to the MCP server

An MCP client connects to the `https://<DOMAIN>/api/v2/mcp` endpoint and passes the portal API token in the `Authorization: Bearer <API_TOKEN>` header.

To create an API token:

1. Open **Home** → **API tokens** in the **My access** group.
1. Click **Create token**.
1. Fill in **Identifier**, for example, `claude-code`, select **Validity**, and create the token.
1. Copy the token value: you cannot view it again after you close the window.

The client gets the tools from the MCP collections that you can use and calls them with your permissions. If the tool list is empty, ask the administrator to grant you access to a collection.

### Claude Code

To connect Claude Code to the portal MCP server, run the following command in a terminal:

```shell
claude mcp add --transport http ddp https://<DOMAIN>/api/v2/mcp --header "Authorization: Bearer <API_TOKEN>"
```

Where:

- `<DOMAIN>` is the portal domain;
- `<API_TOKEN>` is the portal API token.

To check the connection, run the `/mcp` command in Claude Code: the `ddp` server must be connected, and its tool list must contain the tools of your collections.

### Codex

Codex connects to the portal MCP server using the description in `~/.codex/config.toml`. The token is passed through an environment variable:

1. Add the MCP server to `~/.codex/config.toml`:

   ```toml
   [mcp_servers.ddp]
   url = "https://<DOMAIN>/api/v2/mcp"
   bearer_token_env_var = "DDP_API_TOKEN"
   ```

1. Set the token in the environment variable of the environment that runs Codex:

   ```shell
   export DDP_API_TOKEN="<API_TOKEN>"
   ```

1. Restart Codex.

### LM Studio

LM Studio 0.3.17 and later supports remote MCP servers. Servers are added in the `mcp.json` file.

To connect LM Studio to the portal MCP server:

1. Create a portal API token as described in [Connecting to the MCP server](#connecting-to-the-mcp-server).
1. In LM Studio, open the **Program** tab in the right sidebar and select **Install** → **Edit mcp.json**.
1. Add the portal MCP server to the `mcpServers` object:

   ```json
   {
     "mcpServers": {
       "ddp": {
         "url": "https://<DOMAIN>/api/v2/mcp",
         "headers": {
           "Authorization": "Bearer <API_TOKEN>"
         }
       }
     }
   }
   ```

   Where:

   - `<DOMAIN>` is the portal domain;
   - `<API_TOKEN>` is the portal API token.

1. Save the file.

After connecting, the model can call the built-in tools listed in [Available tools](#available-tools) and the tools from the MCP collections available to you. All calls are made with your access permissions.

### Connecting other MCP clients

The MCP server accepts JSON-RPC 2.0 requests over HTTP. To connect a client, use the following parameters:

- Endpoint URL: `https://<DOMAIN>/api/v2/mcp`, where `<DOMAIN>` is the portal domain.
- HTTP method: `POST`.
- Authentication: the `Authorization: Bearer <API_TOKEN>` header, where `<API_TOKEN>` is your portal API token from the **API tokens** section of the home page.

The server supports the following JSON-RPC methods:

- `initialize`: Returns the server information and the `2024-11-05` protocol version.
- `ping`: Checks the server availability and returns an empty result.
- `tools/list`: Returns the list of tools available to the user.
- `tools/call`: Calls a tool.

Other methods return the `-32601` (`Method not found`) error.

### MCP server request example

HTTP headers:

```text
Authorization: Bearer <API_TOKEN>
Content-Type: application/json
```

Request body:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "get_resource_entities",
    "arguments": {
      "resource_uuid": "<RESOURCE_UUID>"
    }
  }
}
```

### MCP server response example

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\"status\":200,\"contentType\":\"application/json; charset=utf-8\",\"encoding\":\"json\",\"body\":{\"response\":[],\"error\":null}}"
      }
    ]
  }
}
```

## Security

Authentication:

- Every MCP server request must be authenticated with an API token from the **API tokens** section of the home page. Pass the token in the `Authorization: Bearer <API_TOKEN>` header.
- Access permissions match the permissions of your user in the portal.

Access permissions:

- Tools work with the same permissions as the user.
- `curated_run_process`, `curated_create_workspace`, `curated_attach_workspace`, and modifying API operations perform actions on behalf of the user. `curated_get_external_data` can also send `POST`, `PUT`, `PATCH`, or `DELETE` to an external service.
- If you have no access to a resource, the tool returns an access error.
- Data is filtered according to your RBAC permissions.

## Troubleshooting

### Cannot connect to the server

If you cannot connect to the server:

- Verify that the URL is correct and ends with `/api/v2/mcp`.
- Verify that the API token is valid.
- Verify that the portal is accessible from your computer.
- Check the firewall and proxy settings.

### Authentication error

If authentication fails:

- Verify the token format.
- Verify that the token has not expired or been revoked. On the home page, in the **API tokens** section, a valid token has the **Active** or **Expiring** state, and an expired token has the **Expired** state; a revoked token is not listed.
- Verify that you use the `Authorization: Bearer <API_TOKEN>` header.

### Tool returns an access error

If a tool returns an access error:

- Verify that your user has permission to access the requested resource.
- Verify the resource name or identifier.
- Ask the portal administrator to verify your access permissions.

### No data returned

If no data is returned:

- Verify the request parameters.
- Verify that the resource exists and contains entities.
- Check the portal logs for detailed error information.
