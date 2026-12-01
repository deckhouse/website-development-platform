---
title: Interface
description: DDP sections, the top bar and the search for catalog entities.
weight: 20
---

The Deckhouse Development Portal (DDP, portal) interface brings together the sections for working with projects:

- **Home**: Developer page. It contains the start page with tasks for the assistant and agents, AI PDLC applications, workspaces with an AI agent and an IDE, AI providers, teams, systems, microservices, environments, deployments and resource ordering, as well as your permissions, credentials and API tokens.
- **Catalog**: Service catalog for viewing resources, entities and relations and for running actions and workflows.

Users with the corresponding permissions also see the portal configuration sections in the top bar:

- **Self-service**: Data sources, actions, webhooks, automations, workflows, dashboards and widgets.
- **AI**: Agents, MCP, workspace templates, skills, AI PDLC cycle settings and usage statistics.
- **Administration**: Teams, users, access policies, credentials, reference data, system alerts, audit logs and the license.

These sections are described [in the administrator guide](../admin/overview/).

## Top bar

The right side of the portal top bar contains the following buttons:

- **AI Assistant**: Opens the [AI assistant](ai-assistant/#using-the-ai-assistant) window. On a workspace page, the chat is embedded in the page, so the button is unavailable.
- **My Activities**: Opens a panel with the runs of your actions and processes. While your processes are running, the button icon is replaced with an indicator, and the **Processes** tab shows the number of running processes.

## Global search

The **Search** field at the top of the **Catalog** sidebar finds entities across the whole portal.

### Limitations

Search has the following limitations:

- The maximum query length is 255 characters.
- Search works only for entities. Resources, teams and other portal objects are not included in the results.
