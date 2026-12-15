---
title: Role model
description: Roles, permissions, role bindings, object ownership, and access control in Deckhouse Development Portal.
weight: 20
---

The Deckhouse Development Portal (DDP, portal) role model defines which actions users can perform in the portal and which objects they can access. The model controls access to the API and web interface at both the portal and individual object levels.

The role model is implemented in DDP Backend and uses a PostgreSQL database to store roles, permissions, and their relationships.

## Role model components

The role model consists of the following components:

- "Permission": corresponds to a specific action in DDP.
- "Role": combines a set of permissions.
- "Role binding": associates a role with users or teams.

Each DDP object has its own permissions, roles, and role bindings. Global roles, permissions, and role bindings allow operations at the portal level.

{{< alert level="info" >}}
Without the required permissions, a user cannot perform operations in the portal. The system checks permissions for every operation.
{{< /alert >}}

## Object types and permissions

### Global permissions

Global permissions apply across the portal and grant access to all objects of a specific type.

Resources:

- `create:resources` — create resources.
- `read:resources` — view resources.
- `update:resources` — edit resources.
- `update:resources-order` — change the order and grouping of resources in the catalog.
- `delete:resources` — delete resources.

Resource relations:

- `create:resource-relations` — create relations between resources.
- `read:resource-relations` — view relations between resources.
- `update:resource-relations` — edit relations between resources.
- `delete:resource-relations` — delete relations between resources.

Entities:

- `create:entities` — create entities.
- `read:entities` — view entities.
- `update:entities` — edit entities.
- `delete:entities` — delete entities.

Data sources:

- `create:datasources` — create data sources.
- `read:datasources` — view data sources.
- `update:datasources` — edit data sources.
- `sync:datasources` — synchronize data sources.
- `delete:datasources` — delete data sources.

Actions:

- `create:actions` — create actions.
- `read:actions` — view actions.
- `update:actions` — edit actions.
- `run:actions` — run actions.
- `delete:actions` — delete actions.

Automations:

- `create:automations` — create automations.
- `read:automations` — view automations.
- `update:automations` — edit automations.
- `delete:automations` — delete automations.

Workflows:

- `create:workflows` — create workflows.
- `read:workflows` — view workflows.
- `update:workflows` — edit workflows.
- `delete:workflows` — delete workflows.

Webhooks:

- `create:webhooks` — create webhooks.
- `read:webhooks` — view webhooks.
- `update:webhooks` — edit webhooks.
- `delete:webhooks` — delete webhooks.

Widgets:

- `create:widgets` — create widgets.
- `read:widgets` — view widgets.
- `update:widgets` — edit widgets.
- `run:widget-actions` — run widget actions.
- `delete:widgets` — delete widgets.

Dashboards:

- `create:dashboards` — create dashboards.
- `read:dashboards` — view dashboards.
- `update:dashboards` — edit dashboards.
- `delete:dashboards` — delete dashboards.
- `create:page-dashboards` — add dashboards to the "Administration", "Catalog", and "Self-service" pages.
- `delete:page-dashboards` — remove dashboards from the "Administration", "Catalog", and "Self-service" pages.

MCP:

- `read:mcp-servers` — view connected MCP servers.
- `edit:mcp-servers` — connect, edit, synchronize the catalog of, and delete MCP servers.
- `read:mcp-collections` — view MCP collections.
- `edit:mcp-collections` — create, edit, and delete MCP collections.
- `read:mcp-tools` — view custom MCP tools.
- `edit:mcp-tools` — create, edit, and delete custom MCP tools.

AI agents and skills:

- `use:ai-agents` — use available agents in the chat, widget, and process.
- `read:ai-agents`, `edit:ai-agents` — view and manage agent connections and agent sources.
- `read:ai-agent-runs`, `cancel:ai-agent-runs` — view and stop the agent runs of all users. A user views and stops their own runs without these permissions.
- `read:mcp-tool-calls` — view the MCP tool calls of all users. A user sees their own calls without this permission.
- `read:ai-provider-templates`, `edit:ai-provider-templates`, `use:ai-provider-templates` — view, manage, and use AI provider templates.
- `read:agent-skills`, `edit:agent-skills` — view and manage skills.
- `read:agent-skill-sources`, `edit:agent-skill-sources` — view and manage skill sources.
- `read:ai-statistics` — view overall AI usage statistics.

Workspaces:

- `create:workspaces`, `read:workspaces` — create and view workspaces.
- `update:workspaces` — start and update workspaces, reset their system and open the IDE.
- `cancel:workspaces` — stop workspaces and abort operations.
- `delete:workspaces` — delete workspaces, including during another operation.
- `create:workspace-templates`, `read:workspace-templates`, `edit:workspace-templates`, `use:workspace-templates` — create, view, edit, and use templates.
- `read:workspace-template-sources`, `edit:workspace-template-sources` — view and manage template sources.
- `read:workspace-policy`, `edit:workspace-policy` — view and change installation limits.

External services:

- `create:external-services` — create external services.
- `read:external-services` — view external services.
- `update:external-services` — edit external services.
- `delete:external-services` — delete external services.

Trusted certificates:

- `create:trusted-certificates` — add trusted certificates.
- `read:trusted-certificates` — view trusted certificates.
- `update:trusted-certificates` — edit trusted certificates.
- `delete:trusted-certificates` — delete trusted certificates.

Processes:

- `create:processes` — create processes.
- `read:processes` — view processes.
- `update:processes` — edit processes.
- `delete:processes` — delete processes.
- `control:processes` — run, pause, resume, stop, retry, and delete process instances for entities.

The ["Call process"](../processes/overview/#call-conditions) step runs a process on behalf of the initiator of the parent run: the initiator needs `control:processes` globally, on the resource of the called process entity, or on the entity itself. A permission on the called process itself is not required. The "AI agent" step with a [new workspace for the duration of the step](../processes/overview/#step-in-a-workspace) requires the initiator to have the global `create:workspaces` permission and the right to use the workspace template.

Teams:

- `create:teams` — create teams.
- `update:teams` — edit teams.
- `delete:teams` — delete teams.
- `update:team-variables` — edit team variables.
- `edit:team-filter-rules` — configure group filtering rules during synchronization from Dex.

Datasets:

- `read:seeds` — view datasets.
- `apply:seeds` — apply datasets, run the initial setup wizard, and use the initial setup banner on the home page.
- `delete:seeds` — delete datasets.

Home page mapping rules:

- `create:home-mapping-sets` — create home page mapping sets.
- `update:home-mapping-sets` — edit home page mapping sets, select the default set, and configure mappings from the resource page.
- `delete:home-mapping-sets` — delete home page mapping sets.

Microservice templates:

- `read:template-packs` — view template versions: the microservice creation gallery and new template version notifications.
- `edit:template-packs` — deprecate, restore, and delete template versions.
- `read:template-registries` — view template registry connections, settings, and synchronization runs.
- `edit:template-registries` — edit template registry connections and settings, and run synchronization.

Tags:

- `create:tags` — create tags.
- `update:tags` — edit tags.
- `delete:tags` — delete tags.

Global variables:

- `create:global-variables` — create global variable sets.
- `update:global-variables` — edit global variable sets.
- `delete:global-variables` — delete global variable sets.

All users can view global variables.

System alerts:

- `create:system-alerts` — create system alerts.
- `read:system-alerts` — view system alerts.
- `update:system-alerts` — edit system alerts.
- `delete:system-alerts` — delete system alerts.

Icons:

- `create:icons` — create icons.
- `delete:icons` — delete icons.

User credential types:

- `edit:user-access-credentials-types` — create, edit, and delete credential types; configure the Vault integration, including viewing and changing the configuration and testing the connection.
- `rotate:encryption-key` — rotate the encryption key. For details, see [Encryption key rotation](encryption-key-rotation/).

Users:

- `edit:users` — create, block, unblock, and delete users, manage AI providers of service accounts, and view AI providers of all users. You cannot delete or block your own account, even as a super administrator.
- `create:users` — the permission is listed among the role permissions, but the portal does not check it. Creating users requires `edit:users`.
- `impersonate:users` — start and end user impersonation. For details, see [Impersonation](impersonation/).

Roles and role bindings:

- `edit:roles` — create, edit, and delete roles.
- `edit:role-bindings` — create, edit, and delete role bindings for any object.

Audit logs:

- `read:audit-logs` — view audit logs and export them to CSV. For details, see [Audit logs](audit-logs/).

License:

- `update:product-license` — view the license status, install and replace the license key, select the resources used to count services, and receive license status warnings.

{{< alert level="info" >}}
The `update:team-variables` permission allows users to edit variables only for teams of which they are members. Even a super administrator cannot change variables for a team to which they do not belong.
{{< /alert >}}

#### Page view permissions

Permissions with the `view:` prefix control access to sections of the portal interface:

- `view:admin-page` — access the "Administration" section.
- `view:self-service-page` — access the "Self-service" section.
- `view:ai-page` — access the "AI" section. To work with the AI assistant, a user needs access to at least one enabled agent through `use:ai-agents`, `use:ai-agent`, or ownership when `owner-is-admin` is enabled.

{{< alert level="info" >}}
Without the corresponding `view:` permission, a user cannot see a section in the navigation menu even if they have other permissions for objects in that section.
{{< /alert >}}

### Object-level permissions

Each object type has permissions that apply only to a specific object.

For resources:

- `read:resource` — view a specific resource.
- `update:resource` — edit a specific resource.
- `delete:resource` — delete a specific resource.
- `create:entities` — create resource entities.
- `read:entities` — view resource entities.
- `update:entities` — edit resource entities.
- `delete:entities` — delete resource entities.
- `run:actions` — run actions for resource entities.
- `control:processes` — control processes for resource entities.
- `edit:role-bindings` — edit role bindings for the resource.

For entities:

- `read:entity` — view a specific entity.
- `update:entity` — edit a specific entity.
- `delete:entity` — delete a specific entity.
- `run:actions` — run actions for the entity.
- `control:processes` — control processes for the entity.
- `edit:role-bindings` — edit role bindings for the entity.

For actions, automations, data sources, workflows, webhooks, widgets, dashboards, and processes:

- `read:[object-type]` — view the object, for example, `read:action`.
- `update:[object-type]` — edit the object.
- `delete:[object-type]` — delete the object.
- `edit:role-bindings` — edit role bindings for the object.

Some object types have additional permissions:

- `run:action` — run a specific action.
- `sync:datasource` — synchronize a specific data source.
- `run:widget-action` — run actions of a specific widget.

#### AI PDLC

AI PDLC changes use the global permissions `read:pdlc-changes`, `create:pdlc-changes`, `cancel:pdlc-changes`, and `delete:pdlc-changes`. For an individual change, `read:pdlc-change`, `cancel:pdlc-change`, and `delete:pdlc-change` are available.

The author gets access to their change as its owner when the `owner-is-admin` setting is enabled. The addressee of a decision can read the related change and its specification, and the addressee of a release decision can read the release page. Access to a change does not open the author's chat and IDE.

Creating a change also requires `read:entities`, `create:workspaces`, `use:workspace-templates`, and `use:ai-agents`. These permissions, together with `create:pdlc-changes`, are included in the global role "Пользователи AI PDLC" created by the "AI PDLC" dataset. To view applications, releases, and metrics, the right to read the application entity is sufficient.

The "Cycle settings" page and the AI PDLC policy are controlled by global permissions:

- `read:pdlc-policy` — view cycle settings, slot bindings, and policy rules.
- `edit:pdlc-policy` — change cycle settings, the AI PDLC control account, slot executors, slot bindings, and policy rules.

Opening the page also requires `view:ai-page`. Rolling back a release requires `control:processes` on the application. The permissions of the AI PDLC control account, slot executors, and other participants are described in the "Access" section of the AI PDLC setup guide.

#### MCP collections

The following permissions apply to a specific MCP collection:

- `read:mcp-collection` — view the collection.
- `edit:mcp-collection` — edit and delete the collection.
- `use:mcp-collection` — call collection tools in the AI assistant, in agent runs, and through the portal MCP server.
- `edit:role-bindings` — edit role bindings for the collection.

The global `use:mcp-collections` permission allows using all collections. For an object role with the right to use a collection, use the "MCP collection user" preset.

A specific MCP server uses `read:mcp-server`, `edit:mcp-server`, and `edit:role-bindings`; a custom MCP tool uses `read:mcp-tool`, `edit:mcp-tool`, and `edit:role-bindings`. Access to calling their tools is granted only through collections.

#### AI provider templates

A specific template uses `read:ai-provider-template`, `edit:ai-provider-template`, `use:ai-provider-template`, and `edit:role-bindings`. The global `use:ai-provider-templates` permission allows using templates at the installation level. For an object role with the right to use a template, use the "Provider template user" preset.

#### AI agents

A specific connection uses `read:ai-agent`, `edit:ai-agent`, `use:ai-agent`, and `edit:role-bindings`. An agent source uses `read:ai-agent-source`, `edit:ai-agent-source`, and `edit:role-bindings`.

Using an agent is not limited to its owner: grant `use:ai-agent` to the required users or teams through a role binding, for example, with a role created from the "Agent user" preset. Ownership and membership in the owner team grant permissions when the `owner-is-admin` setting is enabled.

#### Agent skills

A skill uses `read:agent-skill`, `edit:agent-skill`, and `edit:role-bindings`. A skill source uses `read:agent-skill-source`, `edit:agent-skill-source`, and `edit:role-bindings`.

A skill assigned to an agent does not grant additional permissions. Reading a skill during a run requires the `curated_get_skill` tool, available through the MCP collections of the agent and of the user who starts the run.

#### Workspaces and templates

The following permissions can be granted on an individual object:

| Object | Permissions |
| --- | --- |
| Workspace | `read:workspace`, `update:workspace`, `cancel:workspace`, `delete:workspace`, `edit:role-bindings` |
| Template | `read:workspace-template`, `edit:workspace-template`, `use:workspace-template`, `edit:role-bindings` |
| Template source | `read:workspace-template-source`, `edit:workspace-template-source`, `edit:role-bindings` |

`update:workspace` allows starting and updating the workspace, resetting its system and opening the IDE, `cancel:workspace` allows stopping it and aborting an operation, and `delete:workspace` allows deleting it, including during another operation. Deleting a workspace from DDP only, without deleting its objects in Kubernetes, requires the global `delete:workspaces` and `view:admin-page` permissions. Retrying an operation also checks the permission for that operation type. Creating a workspace always requires the global `create:workspaces` permission and the right to use the selected template.

Your own workspaces are available on the home page without `view:ai-page`. This permission is required to open the "AI" section with its settings and the shared workspace table.

Attaching a workspace to a chat and running process tasks require the user's own workspace. A process also requires the workspace to be bound to its entity.

Publishing ports, changing their access level, and unpublishing them are available to the owner with the right to update the workspace. The same restriction applies to opening apps with the "Owner only" access level. Apps with the "DDP users" access level are available to any signed-in user who is not blocked, and "Public" apps are available without signing in; opening these links does not require permissions on the workspace card. The template limits the allowed port publication level.

For other objects (actions, automations, processes, webhooks, widgets, dashboards, external services, and so on):

- `read:[object-type]` — view the object.
- `update:[object-type]` — edit the object.
- `delete:[object-type]` — delete the object.
- `edit:role-bindings` — edit role bindings for the object.

### Action run records

Permissions on an action run record are checked against the object it belongs to: the entity, its resource, or the action. The super administrator and global permissions work as usual.

| Operation | Process record | Record of an action run for an entity | Record of an action run without an entity |
| --- | --- | --- | --- |
| Viewing the record and seeing it in the list | `read:entities` globally or on the resource, `read:entity`, entity ownership | `read:entities` globally or on the resource, `read:entity`, entity ownership | `read:actions` globally, `read:action` on the action |
| Canceling, rerunning, and deleting | `control:processes` globally, on the resource, or on the entity | `run:actions` globally, on the resource, or on the entity | `run:actions` globally, `run:action` on the action |

The run initiator and approvers always see the record, for example, in the "My Activities" panel, but they can manage it only with the permissions from the table. Only a user from the list of [approvers](../actions/overview/#approval) can approve a run, and only the initiator can delete a temporary response.

Without the required permission, the record management buttons are inactive.

## Permission check hierarchy

Before checking permissions, DDP Backend verifies that the objects in the request path belong to each other: the entity belongs to the specified resource, and the process run belongs to the specified entity and resource. Otherwise, the request is rejected with the `404` code, including for a super administrator. As a result, a permission on one resource, such as `control:processes`, does not apply to entities and process runs of another resource.

The role model is hierarchical. When processing a request, DDP Backend checks access rights in a specific order. For example, to determine whether a user can edit a specific entity, the backend performs the following checks:

### 1. Super administrator

- Check whether the user is a super administrator. If so, no further checks are performed.

### 2. Global roles

- Read the user's group membership from the JWT.
- Find global roles for the user and their groups through global role bindings.
- Check permissions in the global roles. If any global role bound to the user or their team contains `update:entities`, the user can edit any entity in DDP, and no further checks are performed.

### 3. Resource roles

- Find resource roles for the user and their groups through role bindings for the specific resource.
- Check permissions in the resource roles. If any resource role bound to the user or their team contains `update:entities`, the user can edit any entity of that resource, and no further checks are performed.

### 4. Entity roles

- Find entity roles for the user and their groups through role bindings for the specific entity.
- Check permissions in the entity roles. If any entity role bound to the user or their team contains `update:entity`, the user can edit that entity.

### 5. Object ownership when ownerIsAdmin is enabled

- Check whether the user owns the object.
- Check whether the user belongs to the team that owns the object.
- If the user owns the object or belongs to its owner team, grant the user all administrator permissions for the object.

If the required permission is not found at any level, the action is denied.

{{< alert level="info" >}}
Ownership is checked only when `ownerIsAdmin` is enabled in the portal configuration. For details, see [Object ownership](#object-ownership).
{{< /alert >}}

## Object ownership

Object ownership allows users and teams to own specific system objects and automatically receive all administrator permissions for those objects.

An object owner is a user or team assigned as the owner of a specific object.

### Effect of ownership on access rights

When `ownerIsAdmin` is enabled, an object owner receives all administrator permissions for that object. The owner can:

- View, edit, and delete the object.
- Manage role bindings and access for other users.
- Perform any action available to an object administrator.

### OwnerAsAdmin option

The `ownerIsAdmin` option controls access rights for object owners.

- "Enabled (`true`)": object owners receive full administrator permissions for their objects.
- "Disabled (`false`)": object owners receive no automatic permissions; roles alone control access.

{{< alert level="info" >}}
A portal administrator must configure `ownerIsAdmin` in the configuration file. The option is disabled by default.
{{< /alert >}}

### Automatic owner assignment on creation

When a user creates an object, such as an action, data source, widget, or resource, the portal automatically assigns the current user as its owner. The owner can be reassigned, or the object can be created without an owner.

### Ownership examples

#### Resource ownership

When a user creates a resource, they automatically become its owner. If `ownerIsAdmin` is enabled, the user receives all administrator permissions for that resource, including:

- Managing resource entities.
- Configuring role bindings.
- Editing and deleting the resource.

#### Entity ownership

When a user creates an entity, they become its owner and can:

- View and edit the entity.
- Manage role bindings for the entity.
- Delete the entity.

#### Owner team

If a team owns an object and `ownerIsAdmin` is enabled, all team members receive administrator permissions for the object.

## Default role

The portal allows one global role to be set as the default. Its permissions apply to all authenticated users. Configure the default role under "Administration" → "Access" → "RBAC" by using the switch in the "Roles" table on the "Global" tab.

Only a global role can be set as the default.

## Teams

Teams group users and allow roles to be assigned collectively. A user can belong to multiple teams, and their permissions are combined from all teams of which they are a member.

{{< alert level="info" >}}
Teams and team membership are synchronized from the external authentication system, Dex, each time a user signs in. You can also create, edit, and delete teams in the web interface under "Administration" → "Access" → "Teams" with the `create:teams`, `update:teams`, and `delete:teams` permissions. Team membership changed manually is overwritten from Dex the next time the user signs in.
{{< /alert >}}

## Configuring roles and managing access

### Creating a role

1. Go to "Administration" → "Access" → "RBAC".
1. Select the tab for the scope of the role:
    - "Global" — global permissions.
    - "Resources" — resource-level permissions.
    - "Entities" — entity-level permissions.
    - "Actions" — action-level permissions.
    - Other object types.
1. Click "Create role".
1. Complete the form:
    - "Name" — role name.
    - "Description" — role purpose.
    - "Permissions" — select the required permissions.
1. Click "Save".

### Assigning a role to users

1. Open the "Role bindings" table:
    - For a global role, go to "Administration" → "Access" → "RBAC" and select the "Global" tab.
    - For a role on an object, select "Edit role bindings" in the object menu.
1. Click "Create role binding".
1. Complete the form:
    - "Name" — role binding name.
    - "Description" — role binding purpose.
    - "Role" — select the role.
1. Click "Save".
1. In the role binding row, click the button for adding users or the button for adding teams, select who the role is assigned to, and click "Save".

### Configuring the default role

1. Go to "Administration" → "Access" → "RBAC".
1. Select the "Global" tab.
1. In the "Roles" table, find the role to set as the default.
1. Enable the switch in the "Default role" column.

{{< alert level="info" >}}
Only a global role can be the default.
{{< /alert >}}

### Editing roles

1. Go to "Administration" → "Access" → "RBAC".
1. Select the tab for the scope of the role.
1. In the row of the required role, click the edit button.
1. Make the required changes:
    - Change the name or description.
    - Add or remove permissions.
1. Click "Save".

### Editing role bindings

1. Open the "Role bindings" table as when [assigning a role](#assigning-a-role-to-users).
1. In the row of the required role binding, click one of the buttons:
    - The edit button to change the name, description, or role.
    - The button for adding users to add or remove users.
    - The button for adding teams to add or remove teams.
1. Make the changes and click "Save".

### Deleting roles and bindings

1. Open the table with the required role or binding:
    - For a role, go to "Administration" → "Access" → "RBAC" and select the tab for the scope of the role.
    - For a binding, open the "Role bindings" table as when [assigning a role](#assigning-a-role-to-users).
1. In the row of the role or binding, click the delete button.
1. Enter the name of the role or binding and click "Delete".

{{< alert level="info" >}}
A role that has bindings cannot be deleted: delete its bindings first.
{{< /alert >}}

### Viewing permissions for a user or team

#### For a user

1. Go to "Administration" → "Access" → "Users".
1. In the target user's row, click "View user permissions".
1. In the "User permissions" dialog, review:
    - "Global permissions" — the user's global permissions.
    - "Permissions for ..." — object-level permissions, one block per object. Each block shows the object type, the object name, and the role binding that grants the permissions.

   To filter the permissions, use the "Search" field.

#### For a team

1. Go to "Administration" → "Access" → "Teams".
1. In the target team's row, click "View team permissions".
1. In the "Team permissions" dialog, review:
    - "Global permissions" — the team's global permissions.
    - "Permissions for ..." — object-level permissions, one block per object. Each block shows the object type, the object name, and the role binding that grants the permissions.

   To filter the permissions, use the "Search" field.

{{< alert level="info" >}}
Team membership is synchronized from the external authentication system, Dex.
{{< /alert >}}

### Role presets

The portal provides role presets for common access scenarios.

#### Global presets

##### "Admin" preset

- Type: `Global`.
- Permissions: all global permissions.
- Purpose: system administrators.

##### "Viewer" preset

- Type: `Global`.
- Permissions:
  - `read:actions`, `read:automations`, `read:dashboards`.
  - `read:datasources`, `read:entities`, `read:external-services`.
  - `read:processes`, `read:resource-relations`, `read:resources`.
  - `read:seeds`, `read:system-alerts`, `read:template-packs`, `read:trusted-certificates`, `read:webhooks`.
  - `read:ai-provider-templates`, `read:agent-skills`, `read:agent-skill-sources`.
  - `read:widgets`, `read:workflows`.
  - `read:mcp-collections`, `read:mcp-servers`, `read:mcp-tools`.
  - `read:audit-logs`, `view:admin-page`, `view:ai-page`, `view:self-service-page`.
- Purpose: users with read-only access.

##### "Developer" preset

- Type: `Global`.
- Permissions:
  - `read:actions`, `read:dashboards`, `read:external-services`.
  - `read:processes`, `read:template-packs`, `read:widgets`, `read:workflows`.
  - `run:actions`, `run:widget-actions`, `control:processes`.
  - `update:team-variables`.
- Purpose: developers who need to view information and run actions but do not need to create, edit, or delete objects. Developers see only entities to which role bindings at the resource or entity level grant them access.

The "Developer" preset also includes `view:ai-page`, `use:ai-agents`, viewing agents, AI provider templates, and MCP, `create:workspaces`, `read:workspace-templates`, and `use:workspace-templates`. Access to your own workspaces is granted through ownership when `owner-is-admin` is enabled, and a user sees their own agent runs and MCP tool calls without permissions. Global permissions for the workspaces, agent runs, and MCP calls of all users are not included in the preset. MCP tools and the use of AI providers from templates are granted separately.

##### "Platform engineer" preset

- Type: `Global`.
- Permissions:
  - Catalog: all permissions for resources, resource relations, and entities, including `update:resources-order`.
  - "Self-service" page: `view:self-service-page` and all permissions for actions, automations, dashboards, data sources, webhooks, workflows, processes, and widgets, including `run:actions`, `sync:datasources`, `control:processes`, `run:widget-actions`, `create:page-dashboards`, and `delete:page-dashboards`.
  - `update:team-variables`.
  - "AI" page: the permissions of "Developer"; managing agents, agent sources, and AI provider templates; using AI provider templates and MCP collections; reading and editing MCP, skills, and skill sources; overall AI statistics; viewing, starting, stopping, updating, and deleting workspaces; viewing and stopping the agent runs and viewing the MCP calls of all users.

Creating and editing workspace templates and managing template sources and installation limits are granted separately. Existing roles are not updated when the preset changes: check their actual permissions.

The preset is intended for engineers who configure the portal.

#### Process presets

##### "Process admin" preset

- Type: `Processes`.
- Permissions: `delete:process`, `edit:role-bindings`, `read:process`, `update:process`.
- Purpose: process administrators.

##### "Process viewer" preset

- Type: `Processes`.
- Permissions: `read:process`.
- Purpose: users with permission to view processes.

#### Resource presets

##### "Resource admin" preset

- Type: `Resources`.
- Permissions: all resource permissions.
- Purpose: administrators of specific resources.

#### Using presets

1. Go to "Administration" → "Access" → "RBAC".
1. Select the tab for the scope of the role.
1. Click "Create role".
1. Under "Presets", click the required preset: it replaces the selected permissions.
1. Configure the role:
    - Specify the name and, if necessary, the description.
    - Add or remove permissions.
1. Click "Save".

### Role configuration examples

#### "System administrator" role

- Type: `Global`.
- Permissions: all global permissions. Use the "Admin" preset.
- Assignment: super administrators.

#### "Resource administrator" role

- Type: `Resources`.
- Permissions: all resource permissions. Use the "Resource admin" preset.
- Assignment: a specific resource and the "Administrators" team.

#### "Process operator" role

- Type: `Processes`.
- Permissions: `delete:process`, `edit:role-bindings`, `read:process`, `update:process`. Use the "Process admin" preset.
- Assignment: the "Process operators" team.

## Best practices

### Creating roles

1. Determine the access level: decide whether you need a global role or a role for a specific object.
1. Select the required permissions according to the principle of least privilege.
1. Create the role in the corresponding administration section.
1. Assign the role to users or teams through role bindings.

### Managing access

1. Use teams to manage access for groups.
1. Use default roles to grant basic permissions to all users.
1. Follow the hierarchy: use global roles for broad access and object roles for specific access.
1. Regularly review assigned roles and bindings.

### Security

1. Apply the principle of least privilege: grant only the required permissions.
1. Audit regularly: review assigned roles and their use.
1. Use teams instead of individual assignments to simplify management.
1. Document roles with descriptions that explain their purpose.
