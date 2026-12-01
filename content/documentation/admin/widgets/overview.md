---
title: Overview
description: Widget purpose, scopes, and configuration principles
weight: 10
---

Widgets are cards that visualize data stored in Deckhouse Development Portal (DDP) and information from infrastructure services. Unlike data sources, widgets retrieve information from infrastructure services when they are displayed in the interface.

Widgets can be added to dashboards. Dashboards can be linked to:

- static pages: **Catalog**, **Self-service**, **AI**, **Administration**, **RBPO**;
- entity cards.

Dashboards selected in the **Additional dashboard tabs** field of the microservice resource are also displayed as tabs on the microservice page on the **Home** page.

On screens narrower than 900 pixels, dashboard widgets in view mode are arranged in a single column. The saved widget layout does not change.

## Configuration

A widget configuration includes common parameters and fields specific to the widget type.

Widget configurations support [Go template](https://pkg.go.dev/text/template) syntax for templating during widget processing. For example:

* `{{ .entity.name }}` — substitutes the value of the entity's `name` parameter.
* `{{ .credentials.token }}` — substitutes credentials named `token`.
* `{{ .entity.properties.vcs_repository_id }}` — substitutes the value of the entity's `vcs_repository_id` parameter.

The **Scope** field sets the scope of each widget:

* **Global**: Entity parameters are not available in the widget configuration templates.
* **Resource**: Entity parameters are available in the widget configuration templates. Such widgets can only be attached to entity pages.

In the widget configuration, you can specify the account whose credentials the widget uses to interact with infrastructure systems and select the credentials type.

If no account is specified, the widget uses the credentials of the user currently working with the portal.

A widget retrieves data only through the external services linked to it in the configuration. If a widget has several external services, the switch on the widget card lists only these services. A data request through an unlinked external service fails with the error "The external service is not linked to this widget. Choose one of the services of the widget".
