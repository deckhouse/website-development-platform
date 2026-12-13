---
title: MCP management
description: Connecting upstream MCP servers, custom MCP tools, and MCP collections for the AI assistant and external MCP clients.
---

Use the **AI** → **MCP** section to configure tools that the AI assistant and the [built-in MCP server](../mcp-server/) can call on behalf of a user.

Access to the **AI** section is controlled by the global `view:ai-page` permission. Configuration of MCP servers, tools, and collections is controlled by separate global `read:` and `edit:` permissions. For access permissions, refer to the [role model](../../admin/security/rbac/#global-permissions).

## Overview

| Subsection | Purpose |
|------------|---------|
| **Catalog** | View all available tools. Opens by default |
| **MCP servers** | Connect upstream MCP servers and synchronize their tool catalogs |
| **MCP collections** | Group tools and control user access |
| **MCP tools** | Custom MCP tools without an upstream MCP server |

The AI assistant displays tools of the following types:

- `internal`: Built-in portal tools, described in the [MCP server documentation](../mcp-server/).
- `external`: Tools retrieved from a connected upstream MCP server.
- `custom`: Custom MCP tools.

Any tool, including `internal` ones, is available only through an enabled MCP collection that the user can use. Permissions for the action on a portal object are checked separately when the tool is called.

## MCP servers

Connect an upstream MCP server to import its tools into the portal catalog.

1. Go to **AI** → **MCP** → **MCP servers**.
1. Click **Connect MCP server**.
1. At the top of the window, turn on the **Enable** toggle.
1. On the **Main information** tab, specify **Name**, **Identifier**, **Description**, **Owner**, and **Owning team**.
1. On the **Authorization** tab:
   1. Select a **Transport**: `HTTP` or `SSE`.
   1. Specify the **URL** of the upstream MCP server.
   1. If necessary, add **Headers** and **Credentials** for authorization.
1. Click **Save**.

After saving, open the server card and click **Synchronize** to load the tool catalog. On the **Tools** tab, enable the required tools and set **Tags** if necessary. Add the tools to a collection to give users and agents access to them.

To prepare a connection without giving access to its tools, save the server with the **Enable** toggle turned off. The server stays disabled after creation; its tools become available for calls only after you enable it and grant access through collections.

### Accounts

To synchronize the catalog and check availability, select a **System account** and fill in its credentials used in the headers. The system account is required for these operations even if the server does not require authorization.

By default, tool calls use the credentials of the calling user. To always access the server with the credentials of a specific user, turn on **Select account for calls** and fill in **Account for calls**. The synchronization system account by itself does not change the credentials used for calls.

### Automatic synchronization

On the **Authorization** tab, turn on **Periodic synchronization**, set the **Launch frequency** in the cron format, and select the system account. Without automatic synchronization, update the catalog with the **Synchronize** button.

The catalog is replaced only after the full tool list is received successfully. A failed synchronization keeps the last successful catalog and shows **Catalog is stale: the last sync failed**. Changes to the tool list on the external server take effect after a successful synchronization.

### Availability check and errors

The **Check availability** button checks the connection to the server but does not update the catalog. The connection state and the catalog freshness are shown separately:

| State | What to check |
| --- | --- |
| **Unknown** | Run an availability check or a synchronization |
| **Working** | The last request succeeded; check the catalog synchronization time separately |
| **Unstable**, **Unreachable** | Network, URL, TLS, availability of the external server |
| **Error** | Credentials of the selected accounts, settings, and responses of the MCP server |
| **Catalog has not been synced yet** | Run the first successful synchronization |

If the system account or the account for calls is blocked or not selected, change the server settings. After fixing the credentials, check the operation with the fixed account: a successful call with the personal credentials of another user does not clear the error of the configured account.

Authorization errors of personal credentials concern the calling user and do not mean that the server is unavailable to everyone. After a network error, check the result of a modifying operation in the external system before retrying it.

## MCP tools

Create a custom MCP tool that the AI assistant calls directly, without an upstream MCP server.

1. Go to **AI** → **MCP** → **MCP tools**.
1. Click **Add tool**.
1. At the top of the window, turn on the **Enable** toggle.
1. On the **Main information** tab, specify **Name**, **Description**, **Owner**, **Owning team**, and **Tags**.
1. On the **Arguments** tab:
   1. Define the **Input schema** (`JSON Schema` with the `object` root type).
   1. If necessary, specify **Path mapping**: a `JSON` object that maps argument names to `{placeholder}` segments in the executor URL.
   1. If necessary, specify **Query mapping**: a `JSON` object that maps argument names to URL query parameter names.
   1. If necessary, specify **Body mapping**: a `JSON` object that maps argument names to JSON request body field names.
1. On the **Authorization** tab, specify the executor endpoint **URL**, **HTTP method**, **Headers**, and **Credentials**. If necessary, turn on **Select account for calls** to use the credentials of the selected user instead of the calling user. The URL can contain `{placeholder}` segments for path parameters and credential placeholders, for example, `{{ .credentials.tenant_id }}`.
1. Click **Save**.

Save the tool with the **Enable** toggle turned off if it cannot be used yet. The disabled state is kept on creation; to call the tool, enable it and add it to an available collection.

Example. The input schema defines the `space_id` argument, the executor URL is `https://api.example.com/v1/spaces/{spaceId}/boards`, and the path mapping is `{"space_id": "spaceId"}`. When the tool is called with `space_id=42`, the request is sent to `https://api.example.com/v1/spaces/42/boards`.

Arguments are passed to the executor endpoint as follows:

- Path mapping and query mapping apply to all HTTP methods. Only the arguments listed in **Query mapping** are added to the URL as query parameters.
- For `GET` and `DELETE`, the request body is not sent. Arguments that are not listed in **Path mapping** or **Query mapping** are not passed.
- For `POST`, `PUT`, and `PATCH`, the JSON request body is built from **Body mapping**. If the mapping is empty, the body contains all tool arguments, including the path and query arguments. If the mapping is set, the body contains only the arguments listed in it.

## MCP collections

An MCP collection groups tools and determines which of them are available to a user and an agent. It can contain individual tools, whole MCP servers, and whole portal tool groups.

### Creating a collection

To prepare a fixed set of catalog reading tools:

1. Open **AI** → **MCP** → **MCP collections** and click **Create collection**.
1. Fill in the name, identifier, description, owner, and team.
1. Check that **Enabled** is selected in the **Enable** field.
1. On the **Tools** tab, in the **Add to the collection** field, find and select the individual tools `get_resources` and `get_resource_entities`.
1. Click **Save**.
1. In the collection menu, select **Edit role bindings** and assign users or teams a role with `use:mcp-collection`, for example, from the "MCP collection user" preset.

The user can call these tools [from an MCP client](mcp-server/#connecting-to-the-mcp-server) with their own API token. For an agent, also [connect the collection to the agent](#integration-with-the-ai-assistant-and-mcp-server). Permissions to read catalog resources and entities are granted separately.

### Whole groups and servers

In **Add to the collection**, you can select **Whole portal groups**, for example, **Catalog**, **Catalog explorer**, or **Curated**, or **Whole MCP servers**. New tools of the selected source join the collection automatically after a portal update or a server synchronization.

**Catalog explorer** is intended for searching, counting, and grouping entities, traversing relations, and diagnosing processes. For its tools and call examples, refer to [Catalog tools](mcp-server/#catalog-tools). **Curated** contains specialized tools with the `curated_` prefix, including process runs, skill reading, and workspace preparation.

Review the contents, exclude the tools you do not need, and save. Excluding a tool from one collection does not revoke the access granted by another collection.

If the set must stay fixed, add individual tools. Groups can include operations that change and delete data; check their contents before granting access.

### Access and enabling

A disabled collection does not provide tools. Collection ownership and membership in its team grant permissions when the `owner-is-admin` setting is enabled; access for other users is defined by roles. The super administrator has access to all collections.

## Catalog

The **Catalog** section shows all tools available to the current user based on MCP collections and access permissions. The section is read-only. Edit tools on the **MCP servers**, **MCP tools**, and **MCP collections** pages.

## Integration with the AI assistant and MCP server

To give tools to an agent:

1. Open the agent for editing in **AI** → **Agents** → **Catalog**.
1. On the **Tools and skills** tab, select **MCP collections** and save.
1. Make sure that the launching user is allowed to use the required tools through the collections available to them.
1. Grant the user the right to use the agent and the required permissions on portal objects.
1. Start a new conversation or task and check the tool call.

The tool set of a run is the intersection of the tools of the agent collections and the tools available to the launching user. The user can get the same tool through another collection; the collection itself does not have to match.

Without collections, the agent works without MCP tools. This rule applies to the platform agent and external agents in the assistant, in the widget, and in a process. For an agent from a source, the collections are defined by the source.

An [external MCP client](mcp-server/) uses the collections of its user; it does not need to be bound to an agent. A [workspace](workspaces/) calls MCP on behalf of its owner and uses the owner's access to tools.

## Configuration after an update

When switching to the collection model, the former "MCP tools" lists of agents and sources are not transferred. Before the update, save the lists, then create the corresponding collections, grant users access, and assign the collections to agents and sources.
