---
title: AI assistant
description: Connecting an AI provider, selecting an agent, and working with chats, tools, and workspaces.
---

The AI assistant is a chat built into Deckhouse Development Portal. It answers questions about the portal, analyzes catalog data, and performs tasks using Model Context Protocol (MCP) tools.

Questions in the AI assistant are answered by an AI agent. By default, the platform agent is selected; it is deployed together with the portal.
The agent accesses the language model through the user's AI provider.

To work with the AI assistant, select an available agent. If the agent list is empty, contact the portal administrator.

## Connecting an AI provider

An AI provider is a connection to a language model. A provider is required for the platform agent and for external agents that are allowed to proxy models through the portal, as well as for [workspaces](workspaces/) and AI PDLC.

Providers are configured on the home page, in the **AI Providers** section of the **AI tools** group. The page consists of the following blocks:

- **My connections**: Your providers with their name, connection source, and model.
- **Connect from a template**: Templates prepared by the administrator that you have not connected yet.

Connect a provider from a template or configure it manually with the **Own provider** button. While you have no providers, the same connection block is displayed on the **Start** page of the home page.

If the administrator has granted you access to an AI provider template with a shared token, the provider from this template is already listed in **My connections** with the **Shared key** label.
Such a provider cannot be connected manually, changed, or deleted.

### Connecting from a template

To connect a provider from a template:

1. Open **Home** → **AI Providers**.
1. In the **Connect from a template** block, click **Connect** on the template card. If only one template is available, its form is already open.
1. In the **Token** field, paste your token for the provider API.
1. In the **Model** field, keep the default model of the template or specify another one. If the template restricts the model list, select a model from the list.
1. Click **Connect**.

Before saving, the portal checks the token: it sends one short Chat Completions request to the provider with the selected model and the template URL and headers. While the check is in progress, the button shows **Checking the token…**. If the provider rejects the request, the error is displayed in the form and the provider is not saved. The error causes are listed in [Troubleshooting](#troubleshooting).

After a successful check, the **Provider "‹name›" is connected** message appears, and the provider appears in **My connections** with the **From template "‹template name›"** caption. The provider name matches the template name.

The **Connect** button is inactive for a template that you have no right to use; the button tooltip is **No right to use the template**. If there are no templates to connect, the reason is displayed instead of the cards: the administrator has not prepared templates, you have no access to them, or all available templates are already connected.

The provider URL, method, headers, and model context windows are taken from its template. To change the name, model, and token, use **More actions** → **Edit**; to keep the current token, leave the **Token** field empty.

### Default model

The model of a provider is your default model: chats and workspaces without a chosen model start with it. If the template defines a model list, switch the default model in the provider row in **My connections**, in the **Default model** field. Changing the default model does not affect chats and workspaces with a chosen model or agent runs already in progress.

The model of a single chat is chosen in the chat itself: in the [AI assistant](#selecting-an-agent-and-a-provider) and in the chat of a workspace.

### Own provider

To connect a provider with your own configuration:

1. Open **Home** → **AI Providers**.
1. Click **Own provider**.
1. In the **Create provider** window, fill in the fields as described in [Provider parameters](#provider-parameters).
1. Click **Save**.

A provider with your own configuration is saved without a token check. In **My connections**, it has the **Own provider** caption with the API address. To change or delete the provider, open the **More actions** menu in its row.

### Provider parameters

A custom provider configuration consists of the following fields:

| Field | Required | Description |
| --- | --- | --- |
| **Name** | Yes | Provider name. The provider is selected by this name in the chat and in the **AI agent** process element |
| **Model** | Yes | Model name, for example, `gpt-4o` |
| **Context window, tokens** | No | How many tokens the model holds. The workspace agent uses it to decide when to compact the history. Empty means the default value shown in the field |
| **URL** | Yes | Provider API URL, for example, `https://api.openai.com/v1/chat/completions` |
| **Method** | Yes | HTTP method of the request. For agents, use `POST` |
| **Headers** | No | HTTP headers of the request. The token is inserted in place of `{{ .token }}` |
| **Token** | No | Provider API token. It is stored encrypted and is not displayed after saving |
| **Response field** | No | Path to the model response text used when compressing the chat history, for example, `choices.0.message.content`. Agents read the response in the Chat Completions format |
| **Request body template** | No | JSON template for compressing the chat history and for additional parameters of agent requests. For the rules, refer to [Request template for agents](#request-template-for-agents) |

When saving, the portal validates the format of the provider URL. The URL must not contain a user name and password.

Agents access the model in the OpenAI Chat Completions format. Specify a compatible API and the `POST` method. The portal appends `/chat/completions` to the URL path unless the path already ends with this suffix; query parameters in the URL are kept.

### Request template for agents

In the **Request body template** field, you can set additional model parameters, such as `temperature` or `thinking`, if the provider supports them. These top-level fields are sent with every agent request; values from the template take precedence over the agent values.

The `messages`, `model`, `stream`, `stream_options`, `tools`, and `tool_choice` fields are built for the agent run and are not taken from the template. The model is defined by the selected AI provider.

Additional fields support the `{{.model}}` substitution. A field with `{{.prompt}}` or another unsupported substitution makes the provider unavailable to agents. To compress the chat history, the whole template is used with the `{{.prompt}}` and `{{.model}}` variables; for details, refer to [Sending context](#sending-context).

### Token in headers

The provider token is inserted into headers in place of the `{{ .token }}` expression:

```text
Authorization: Bearer {{ .token }}
```

The configured headers are sent both in agent requests and when compressing the chat history. For example, for a provider that uses `X-Api-Key` authorization, specify `X-Api-Key: {{ .token }}`.

If a token is set but no header uses it, the portal adds `Authorization: Bearer <TOKEN>`. If `Authorization` is already set in this case, the request is rejected. Specify `{{ .token }}` in the required header or delete the extra `Authorization` header.

### OpenAI provider example

Example of a provider configuration for the OpenAI API:

| Field | Value |
| --- | --- |
| **Name** | `ChatGPT` |
| **Model** | `gpt-4o` |
| **URL** | `https://api.openai.com/v1/chat/completions` |
| **Method** | `POST` |
| **Headers** | `Authorization: Bearer {{ .token }}` |
| **Token** | OpenAI API key |
| **Response field** | `choices.0.message.content` |

## Using the AI assistant

To open the **AI Assistant** window, click the button with the "AI Assistant" tooltip on the right side of the portal top bar. Drag the window by its header to move it and drag its edges and corners to resize it; the window position and size are saved in the browser.

When you close the window, the conversation is kept: reopening the window continues the same chat.

### Selecting an agent and a provider

In the **Agent** field at the top of the window, select the agent that answers questions. The list shows the platform agent and the external agents available to the user, marked **External**.
If the selected agent is disabled, deleted, or not available to the user, the **unavailable** label is displayed next to it.

The **Provider** field is displayed if the portal supplies the model to the agent: for the platform agent and for external agents that are allowed to proxy models through the portal.
For a template provider with a list of available models, a model selection field is displayed next to it. The chosen provider and model are remembered in the chat and apply to it only: the default model of the provider does not change. When you switch the provider, the chat returns to the default model of the new provider. An agent run works on the model chosen when it starts.

### Chats

Conversations are organized into chats. On the left, there is the chat list grouped by the **Today**, **Yesterday**, and **Earlier** dates, and the **New chat** button.

The list first shows the 20 latest chats, and the total number of chats is displayed above it, for example **Chats: 120**. The **Show more** button at the bottom of the list loads the next 20, and the list keeps its scroll position. Chats are ordered by the time of their last change, newest first. A renamed chat takes its place in this order at once, and so does a chat opened by a link, for example from the workspace list, even if it is not loaded yet. In both cases, the list scrolls to the chat. To select a chat with the keyboard, move to it with Tab and press Enter or Space.

A user without chats sees an empty list: the first question creates a chat. If the list fails to load, it shows the error reason and the **Retry** button.

Chats have the following settings:

1. The number of chats of a user is not limited, and chats are not deleted automatically, including the chats that process steps create.
1. Before the first message, a chat has a default name. After the first question, the name is generated from the question text; you can change it with **Rename**.
1. Deleting a chat together with its message history is irreversible.

To delete several chats at once:

1. Click **Select** above the chat list.
1. Select the chats or the **Select loaded** checkbox. The checkbox selects the loaded chats: to select the others, load them first with **Show more**. When all chats are loaded, the checkbox is named **Select all**.
1. Click **Delete selected (N)** at the bottom of the list and confirm the deletion.

The chats are deleted by the same rules as a single chat. A workspace chat where the agent is answering or has queued questions is skipped. The notification shows the number of deleted chats and the skipped chats with the reason. If an error interrupts the deletion, the notification also shows the number of chats that were not deleted and the reason. These chats stay selected: delete them again. The **Cancel** button exits the selection mode without deleting anything.

While the agent works on an answer, the waiting line under the question shows **Thinking…**. If the agent reports what it is doing, the line shows its latest progress message. This message is not part of the answer and is not saved in the history.

If the agent could not answer, the message shows **The agent could not answer**, the error reason, and the **Retry** button. The part of the answer received before the error is saved in the history. If additional information is available, the **Details** button expands the error message and the UUID of the agent run.

### Sending context

The **Pass context** toggle is set separately for each chat:

1. **Enabled**: The request includes the conversation context of this chat.
1. **Disabled**: Only the current message is sent. This uses fewer tokens, but the chat has no "memory".

With context enabled and a long history, earlier messages are not sent in full every time: recent messages are sent in full, and the earlier part is compressed into a summary by a separate request to the same provider.
This request uses the **Request body template** and **Response field** provider fields.

{{< alert level="warning" >}}
Sending context increases token usage when interacting with the model.
{{< /alert >}}

### MCP tools

The agent calls portal tools to get data or perform an action. The available tools are configured by the administrator. The agent uses them with the user's permissions; if a tool you need is unavailable, contact the administrator.

The **Tools** button in the assistant window opens the list of tools with their type (`internal`, `external`, or `custom`), number of arguments, and a request example. The **Insert into input** button inserts the example into the input field.

Tool calls are displayed in the agent answer with the **Calling**, **Called**, **Failed**, or **Cancelled** status, the duration, arguments, and error text.

Built-in tools (`internal`) and their parameters are described in the [MCP server reference](../mcp-server/).

### Questions about the catalog and processes

If the administrator has given the agent catalog tools, ask questions about entities, relations, and process runs. For example:

```text
Which services belong to my teams? Group them by programming language
and show the count in each group. Use the properties from the catalog schema.
```

To analyze relations, specify the source entity and the direction of the dependency:

```text
Show the parents of the payments entity three levels up.
For each entity, show the relation path and the state of the checks.
```

To diagnose processes, specify the period and the expected level of detail:

```text
Find failed process runs from yesterday for the entities of my teams.
Show the step and the error reason of each run.
```

If a name is ambiguous, specify the resource or the entity UUID. The answer depends on how complete the catalog is and on the recorded process events. The run duration alone does not confirm that a process is stuck.

## Working with a project

For tasks with files, attach a [workspace](workspaces/) with the **Attach a workspace** button. In this mode, the OpenCode agent of the workspace answers; the IDE and the chat use the same working copy. Approval and queue settings are described in the workspace chat guide.

If the agent has the `curated_get_workspace_templates`, `curated_create_workspace`, `curated_get_workspace`, and `curated_attach_workspace` catalog tools, you can ask it to prepare a workspace directly from the chat. For example:

```text
Create a workspace from the team-development template for https://gitlab.example.com/team/service.git for 8 hours and attach it to this chat. After it starts, add a test for the /healthz handler.
```

The agent gets the template parameters, creates the workspace with the user's permissions, and attaches it when it is ready. If this scenario is unavailable, ask the administrator to grant the required tools and access to the template.

The **My usage** button opens your personal AI usage statistics.

## Troubleshooting

Common AI assistant errors:

| Message | Cause and solution |
| --- | --- |
| "No AI provider is configured for your account. Connect one in Home → AI Providers." | The user has no AI provider. Connect a provider as described in [Connecting an AI provider](#connecting-an-ai-provider) |
| "Select an AI provider" | The selected agent requires a provider. Select a provider in the **Provider** field |
| "Model "…" is not available in provider "…". Choose another model" | The selected model is no longer available in the provider. Choose another model for the chat |
| "You do not have permission to run this AI agent" | Select another available agent or contact the portal administrator |
| "The LLM provider rejected the API key. Check the provider token in Home → AI Providers." | The provider did not accept the token. Check the provider token and headers |
| "The LLM provider rate limit was exceeded. Try again later." | The provider limited the number of requests |
| "The AI provider settings cannot be used by the agent. See the details, then fix the provider settings or contact your administrator." | Expand **Details** and check the `POST` method, the authorization headers, and the substitutions in the request template |
| "The LLM provider rejected the request of the agent. See the details for the reason." | Expand **Details** and check the model or request parameter restrictions reported by the provider |
| "The answer of the LLM provider was cut off before it finished. Try again later." | The received part of the answer is saved. Repeat the request |

When contacting the administrator, provide the agent name, the error message, and the run UUID from **Details** if it is displayed.

Token check errors that occur when connecting a provider from a template are displayed in the connection form. The provider or the portal gives details in parentheses:

| Message | Cause and solution |
| --- | --- |
| "The provider did not accept the token (…)" | The provider returned `401` or `403`. Check the token and its permissions at the provider |
| "Model ‹model› is not available for this token (…)" | The provider rejected the request because of the model. Select another model or request access to it from the provider |
| "Model ‹model› was not found or the template address is wrong (…)" | The provider returned `404`. Check the model name; if the model is correct, report the template address to the administrator |
| "The token has used up its quota at the provider (…)" | The token has used up its quota at the provider. Top up the quota or use another token |
| "The provider did not respond, try again later (…)" | The provider is unavailable, did not respond within 20 seconds, or returned a `5xx` or `429` error. Connect again later |
| "Could not check the token: unexpected provider response (…)" | The provider did not respond in the Chat Completions format. Report the template settings to the administrator |
| "The template is not set up for Chat Completions requests: ask the administrator to fix it" | The template cannot be used with agents. Contact the administrator |
