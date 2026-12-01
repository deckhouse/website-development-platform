---
title: Overview
description: Contents of the Deckhouse Development Portal administrator guide.
weight: 10
---

The administrator guide of Deckhouse Development Portal (DDP) describes how to install the portal and configure its mechanisms: data sources, actions, processes, widgets, health checks, and others. The guide is part of the operational documentation for the product.

The following guides cover configuring new scenarios:

- Configuring AI PDLC: the change cycle, the checkpoint policy, and releases along the environment chain.
- Preparing workspaces: connections, network, storage, and limits.
- Creating a template: an OpenTofu project, parameters, publishing, and activation.
- Files and scripts, and images, Ingress, and storage: examples of changing the starter template.
- AI agents and skills: agent tools and instructions.

## Configuration sections

The portal mechanisms are configured in the sections of the top bar:

| Section | Purpose |
| --- | --- |
| "Self-service" | Data sources, actions, webhooks, automations, workflows, dashboards, and widgets |
| "AI" | Agents, MCP, workspace templates, skills, and usage statistics |
| "Administration" | Teams, users, access policies, credentials, reference data including home page links, system alerts, audit logs, and the license |

Access to these sections requires the corresponding [permissions](security/rbac/).

## AI section

The "AI" section opens on the agent catalog. Settings and logs are grouped in the sidebar:

| Group | Menu items |
| --- | --- |
| "Agents" | "Catalog", "Agent sources", "Provider templates" |
| "MCP" | "Catalog", "MCP servers", "MCP collections", "MCP tools" |
| "Workspaces" | "Workspaces", "Workspace templates", "Template sources" |
| "Skills" | "Skills", "Skill sources" |
| "AI PDLC" | "Cycle settings" |
| "Usage" | "Audit", "Statistics" |

The agent catalog shows the source of the language model: "DDP model" means that the agent works through the AI provider of the user who starts it, and "Agent model" means that the external agent uses its own connection to the model. The platform agent always uses the DDP model.
