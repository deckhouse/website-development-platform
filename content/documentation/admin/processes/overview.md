---
title: Overview
weight: 10
description: Creating and running processes — diagram elements, parameters, store, and execution management.
---

Processes are an automation mechanism for complex business scenarios. They let you build visual diagrams of action execution with conditional logic, parallel execution, and error handling.

## Key concepts

### Process elements

A process consists of elements of the following types:

* **Start**: The process entry point.
* **Action**: Runs a specific action.
* **AI agent**: Sends a task to an AI agent and writes its answer to the process store.
* **Call process**: Starts another process and waits for its outcome and outputs.
* **Decision**: Asks users a question with answer options and writes the decision to the store.
* **Exclusive gateway**: Conditional branching.
* **Parallel gateway**: Joins several process branches into one.
* **Loop**: Repeats part of the process a fixed number of times or iterates over a JSON array from the store.
* **Template**: Evaluates a Go template and writes the result to the process store.
* **Datasource**: Synchronizes datasources and waits for the synchronization to finish.
* **Timer**: Pauses until a specified point in time.
* **Note**: A text block.
* **Error**: Immediately stops the process with the `Failed` status.
* **End**: Completes the process.

## Creating a process

### Basic information

To create a process, go to **Self-service** → **Processes** and click **Create**.

Fill in the following fields:

* **Name**: The process name, from 3 to 64 characters.
* **Description**: A detailed description of the process purpose.
* **Resource**: One or more resources whose entities the process can run for. A process without resources does not run. A run for an entity of another resource, including a run through the API and the portal MCP server, is rejected with the `422` error. An automation with a process that is not bound to the resources of the entities it runs the process for cannot be saved, and automatic updates from a template skip microservices whose resource the update process is not bound to.
* **Owner**: The user responsible for the process.
* **Owning team**: The team responsible for the process.
* **Tags**: Tags used to categorize the process.
* **Icon**: The icon displayed in the interface.

### Process configuration

The process is configured in the visual editor on the **Configuration** tab.

{{< alert level="info" >}}
The **Configuration**, **Properties**, **Outputs**, and **Launch** tabs are available when you create a process. The diagram of a new process starts with connected **Start** and **End** elements: a process is saved only with a connected diagram.
{{< /alert >}}

#### Adding elements

To add elements to the diagram:

1. Add an element by selecting its type in the editor panel. Elements are grouped in the panel by purpose: **Flow** (**Start**, **End**, **Error**), **Work** (**Action**, **AI agent**, **Call process**, **Decision**, **Template**, **Datasource**), **Branching** (gateways), **Time** (**Timer**, **Loop**), and **Markup** (**Note**).
1. Configure the element parameters in the side panel (action, conditions, and others).
1. Connect the elements to each other.

#### Element types

##### Action

Each task runs a specific action created earlier in **Self-service** → **Actions**.

If an action requires approval, approval is requested on every execution of the task: on every loop iteration and after the process is retried.

The **Timeout (seconds)** field sets how long to wait for the action to finish. If the field is empty, the wait lasts 60 minutes. When the time is up, the action is canceled and the task gets the `Timeout` status.

If the action did not start because of [execution conditions](../actions/overview/#execution-conditions), the task gets the `Declined` status and is handled as a failed task: if a connection to an exclusive gateway or a connection with a condition leaves the task, the process continues along the outgoing connections; otherwise, the process branch ends at this task.

If a user canceled the task action, the process branch ends at this task without following the outgoing connections, and the cancellation is taken into account in the [final process status](#process-statuses).

##### AI agent

The **AI agent** element sends a task to an AI agent, waits for its run to finish, and writes the result to the process store.
The agent is executed by the portal workers on behalf of the user who started the process.

The **Timeout (seconds)** field sets how long to wait for the agent run to finish. If the field is empty, the wait lasts 60 minutes. When the time is up, the agent run is interrupted and the step gets the `Timeout` status.

If the agent is unavailable when the step starts, for example, a local agent does not respond, the agent run fails immediately and the step is handled as an [agent error](#agent-error). To execute the step again, retry the process.

The following fields are set in the element configuration:

| Field | Required | Description |
| --- | --- | --- |
| **Executor** | Yes | **Agent** from the catalog or **Workspace** |
| **Workspace of the step** | For the **Workspace** executor | **Existing** or **New for the step**; for details, see [Step in a workspace](#step-in-a-workspace) |
| **Workspace** | For the **Existing** mode | Workspace UUID or a Go template, for example, `{{ .process.workspace_uuid }}` |
| **Agent** | For the **Agent** executor | Agent identifier. You can specify a Go template, for example, `{{ .process.agent_slug }}` |
| **Agent message** | Yes | Go template of the message the agent receives. The `.process`, `.store`, and `.context` roots are available |
| **Output store key** | Yes | Process store dot-path where the result is written, for example, `agent_result` or `analysis.plan`. Defaults to `agent_result` |
| **AI provider** | For agents whose model the portal supplies and for the **New for the step** mode | AI provider name. Required for the platform agent, for remote agents allowed to use the DDP model proxy, and for a new workspace of the step |

The AI provider is looked up by name among the providers of the user who started the process: a provider from a template with a shared token suits everyone allowed to use the template, and a personal provider suits only its owner.
If the provider is not set in the element, it can be selected when the process is started. Without a provider, the process does not start and returns the error "Set an AI provider on every local agent step before starting the process".

The agent gets the tools of the MCP collections assigned to it that the process initiator can use. Without collections, the agent works without MCP tools. A run requires the `use:ai-agents` permission or the `use:ai-agent` permission on the selected agent.

###### Step in a workspace

If **Workspace** is selected in the **Executor** field, the step sends the task to the chat of a workspace of the run initiator. The **Workspace of the step** field sets which workspace executes the step:

- **Existing**: The workspace from the **Workspace** field. It must belong to the run initiator and be bound to the process entity. The step runs on the workspace model, so the AI provider is not set in the step.
- **New for the step**: The workspace is created for the step on behalf of the run initiator and deleted when the step ends.

For the **New for the step** mode, set the following fields:

| Field | Required | Description |
| --- | --- | --- |
| **Workspace template** | Yes | Template the workspace is created from. Select it from the list or enter a Go template of the identifier |
| **Workspace name** | Yes | Go template of the name. The initiator finds the step chat in the chat list by this name |
| **Repository** | No | Go template of the repository URL. If the field is empty, the template repository is used. Another repository can be specified only if the template allows overriding it |
| **Branch** | No | Go template of the branch the repository is cloned on. Set only together with the repository. If the field is empty, the default branch is used |
| **AI provider** | Yes | AI provider of the new workspace. The provider is looked up by name among the providers of the run initiator |

The new workspace is created in the same way as a workspace the initiator creates themselves: with their permissions, installation limits, and credentials. The initiator needs the global `create:workspaces` permission and the right to use the selected template; otherwise, the step fails with the reason. The workspace is bound to the run entity.

If the limit of running workspaces is reached, the step waits until a slot is free. While the workspace is being created or is waiting for a slot, the step side panel shows "The agent run is not created yet: the workspace of the step is being prepared". This time counts toward the step timeout.

The workspace lifetime equals the step timeout rounded up to whole hours. The step timeout in the **New for the step** mode is no more than 720 hours: a process with a greater value is not saved.

The workspace is deleted within a minute after the agent turn ends, the process run completes or is deleted, or the workspace lifetime expires. The portal retries a failed deletion itself, up to five attempts including the first one, with pauses of 1, 5, 15, and 60 minutes; after the fifth failure, the workspace keeps the **Failed** status until an administrator acts, see [Retries of portal operations](../../user/workspaces/#retries-of-portal-operations). The step chat stays with the initiator: it shows what the agent did in the step. Each time the step is passed again, for example, on a new loop iteration, a new workspace is created.

###### Agent result

After the agent run finishes, the portal writes the following object to the store under the key from the **Output store key** field:

```json
{
  "type": "agent_run",
  "runUuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "agentSlug": "ddp-agent",
  "status": "succeeded",
  "answer": "Agent answer text",
  "finishedAt": "2026-10-09T10:15:00Z"
}
```

The `status` field takes the values `succeeded`, `failed`, or `cancelled`; on an error, the `error` field with the error text is added.
If the key already exists in the store, its value is overwritten.

Subsequent elements get the agent answer through the store, for example, `{{ .store.agent_result.answer }}`. A key with a dot is written as a nested object: the result under the `analysis.plan` key is read as `{{ .store.analysis.plan.answer }}`.

###### Agent error

If the agent run fails, the behavior depends on the element connections:

- If a connection to an exclusive gateway or a connection with a condition leaves the element, the portal writes the result with the `status` and `error` fields to the store and continues the process along the outgoing connections. To route the process to an error handling branch, check the `{{ eq .store.agent_result.status "succeeded" }}` condition in the gateway.
- Otherwise, the process branch ends at this element, and the error is taken into account in the final process status.

If a user stopped the agent run, the process branch ends at this element without following the outgoing connections, and the cancellation is taken into account in the [final process status](#process-statuses).

If the agent run could not be created, for example, the **Agent message** template refers to a key that is not in the store, the step ends in the same way, with the `Failed` status. The error reason is shown on the **Execution log** tab of the step side panel.

If the agent run succeeded but the result cannot be written at the path from the **Output store key** field, the step ends with the `Failed` status, and the process does not continue along the outgoing connections. The write is impossible when the path goes through a value that is not an object, for example, the `catalog.status.answer` key when `catalog.status` holds a string.

###### Repeated execution

Each time the element is passed again, for example, on a new loop iteration, the portal creates a new agent run.
Agent runs are shown in the AI agent run history with the **Process** trigger, and the agent answer and tool calls are shown in the element side panel on the run diagram.

##### Call process

The **Call process** element starts another process from the current run. The run it creates is called a child run, and the run it was created from is called a parent run.

The following fields are set in the element configuration:

| Field | Required | Description |
| --- | --- | --- |
| **Process** | Yes | Process the step starts. Select it from the list or click **Use a template** and enter a Go template that returns the process UUID |
| **Entity** | No | Entity the process runs for. If the field is empty, the entity of the current run is used. Select an entity from the resources the called process is bound to, or click **Use a template** and enter a Go template that returns the entity UUID, for example, `{{ .store.service.uuid }}` |
| **Mode** | Yes | **Wait for completion** or **Start and continue** |
| **Child run when waiting is interrupted** | For the **Wait for completion** mode | **Cancel** or **Leave running** |
| **Process properties** | No | Parameter values of the called process. Each value is text or a Go template over the data of the current run, for example, `{{ .store.build.version }}`. If the field is empty, the default value of the called process is used |
| **Launch context** | No | Go template that returns a JSON object. Steps of the child run read it through the `.context` root. If the field is empty, no context is passed |
| **Result store key** | No | Store dot-path without a leading dot where the outcome of the child run is written, for example, `deploy`. If the field is empty, the outcome is not saved |
| **Timeout (seconds)** | No | For the **Wait for completion** mode: how long to wait for the child run. If the field is empty or `0`, the wait is unlimited |

A property value is evaluated once over the data of the current run and passed as is: the child run does not evaluate template braces inside the resulting value. If the process is set by a template, properties are not set in the step: the child run gets the default values, and data is passed through **Launch context**. To pass the entire context of the current run, specify `{{ toJSON .context }}`.

For a process set by a template, the process existence is checked only when the step is executed. Take the process UUID from the responses of actions of the same process, not from an AI agent answer, the context, or entity parameters: a run started by an automation is executed on behalf of the super administrator, and the permission check always passes for it.

If the process is selected from the list, a result store key is set in the **Wait for completion** mode, and the process has [outputs](#process-outputs), the **Process outputs** block appears in the element side panel. It lists the outputs and the templates to read them, for example, `{{ .store.deploy.outputs.version }}`; a template can be copied.

###### Call modes

The mode defines whether the step waits for the child run:

- **Wait for completion**: The step is active until the child run finishes and gets a status based on its outcome.
- **Start and continue**: The step gets the `Completed` status right after the child run is created. The child run then executes independently: the parent run does not wait for its outcome and does not cancel it.

The step status in the **Wait for completion** mode depends on the outcome of the child run:

| Child run outcome | Step status |
| --- | --- |
| `Completed` | `Completed` |
| `Failed`, `Partially Completed`, or `Timeout` | `Failed` |
| `Canceled` | `Canceled` |
| Child run deleted | `Failed` |
| Step timeout expired | `Timeout` |

After `Failed` and `Timeout`, the process proceeds in the same way as after the [Action](#action) element: if a connection to an exclusive gateway or a connection with a condition leaves the step, the process continues along the outgoing connections; otherwise, the process branch ends at this step. After `Canceled`, the branch ends without following the outgoing connections. The step status is checked in a gateway with `{{ .prev_task.status }}`.

The time the parent run is paused counts toward the step timeout. Pausing the parent run does not pause the child run.

###### Interrupting the wait

The **Child run when waiting is interrupted** field sets what to do with the child run if the parent run stopped waiting for it:

- the step timeout expired;
- the parent run was stopped, deleted, or retried;
- the parent run finished before the step, for example, with an error in another branch;
- a parallel gateway canceled the step branch.

The **Cancel** option stops the child run together with its actions, AI agent runs, and its own child runs that also have **Cancel** selected in this field. The **Leave running** option lets the child run execute to the end. A run left running occupies the process on the entity: a new call of the same process for this entity is rejected by the [concurrent runs limit](#concurrent-runs).

###### Call result

If the **Result store key** field is set, the step writes an object under this key. For example, with the `deploy` key, subsequent steps read:

- `{{ .store.deploy.instanceUuid }}`: UUID of the child run;
- `{{ .store.deploy.status }}`: status of the child run when the step ends;
- `{{ .store.deploy.outputs.<IDENTIFIER> }}`: [output](#process-outputs) of the child run.

The store of the called process is not passed to the parent run: the called process declares a value the calling process needs as an output. If the child run finished with the `Completed` status, `outputs` contains all declared outputs. If it finished otherwise, `outputs` contains only the outputs that could be evaluated, or an empty object. A process without declared outputs returns an empty object. In the **Start and continue** mode, only `instanceUuid` is written.

If the child run could not be created, the step ends with the `Failed` status and writes nothing to the store. Therefore, check branching after the step with `{{ .prev_task.status }}`: the `{{ .store.deploy.status }}` template fails in this case.

The outputs of the child run are visible to everyone who can see the parent run.

###### Call conditions

A child run is created by the same rules as a [manual run](#manual-run):

- The initiator of the child run is the initiator of the parent run. They must have the [`control:processes`](../security/rbac/) permission globally, on the resource of the child run entity, or on the entity itself.
- The called process must be bound to the entity resource.
- The [concurrent runs limit](#concurrent-runs) of the called process must not be reached on the entity.
- Required parameters of the called process must get values, and action parameters are filled with default values.
- If the called process needs an AI provider of an agent step, the provider must be set in the step itself.

A run started by an automation calls processes only for its own entity. This rule also applies to the child runs of such a run. The call nesting depth is no more than 10.

If a condition is not met or the field templates could not be evaluated, the child run is not created, and the step gets the `Failed` status with the reason in the step log.

A process that calls itself or closes a call chain is not saved: the portal returns the error "Processes cannot call each other in a cycle" with the chain of process names. A process set by a template does not take part in this check. A step that passes a parameter the called process does not have cannot be saved either.

###### Viewing child runs

In the step side panel on the run diagram, the **Child run** field shows the called process, the entity, and the status of the child run. The **Open run** button opens the child run in the same window. The **Back to …** button with the parent process name returns to the parent run, and the breadcrumb above the window title shows the open runs.

The child run is shown in the run history of its entity and in the **My Activities** panel with the "from process …" mark and the name of the parent process. In the child run window, the "Started from:" line leads to the parent run. If the parent run is deleted, "Parent run was deleted" is shown.

##### Exclusive gateway

An exclusive gateway lets you configure process branching by conditions. By default, the status of the previous task is checked, and depending on it, execution follows the "success" or "failure" branch.

As conditions of an exclusive gateway, you can set either a check of the previous task status or a comparison of values from templates:

- To check the status of the previous task, use the `{{ .prev_task.status }}` construct. If several elements lead to the gateway, the status of the element after which the process reached the gateway is checked.
- To check a value from the store, use `{{ .store.<PATH> }}`, including nested keys: `{{ .store.notification.status }}`.
- Inside a loop, use the fields of the current item: `{{ .store._loop.item.scan_type }}`, and the `{{ .store._loop.first }}` and `{{ .store._loop.last }}` flags.

You can check several conditions and combine their results with the `AND` or `OR` operator.

Condition operations:

- `exists` and `not exists` check whether the key read by the left side of the condition exists. A key with an empty value exists.
- `empty` and `not empty` check whether the value of the left side is empty. A missing key is considered empty.
- For the `Number` type, the `==` and `!=` operations compare values as numbers: `42.0` equals `42`.

A process with a condition whose operation is not supported, for example, set through the API, is not saved.

If the condition template could not be evaluated, for example, it reads a key that is not in the store, the gateway gets the `Failed` status, and the run fails. The process log shows the gateway, the rule, and the template error. To check whether a key exists, use the `exists` operation.

If the condition check passes, the process follows the **True** branch (green); otherwise, it follows the **False** branch (red). The **True** and **False** ports can be placed on any side of the gateway; a connection can be moved to another port.

##### Parallel gateway

A parallel gateway joins several branches into one by the specified conditions.

In the parallel gateway configuration, you can set the waiting parameters:

- Wait for all incoming elements to complete before continuing execution.
- Wait for at least one incoming element to complete before continuing execution.

You can also set what counts as "completion":

- Only successful completion of the tasks entering the gateway.
- Transition of the incoming tasks to any final status (`Failed`, `Declined`, `Canceled`, `Skipped`, and so on).

When only successful completion is awaited, an incoming task that failed, was declined, or was canceled by a user immediately fails the gateway.

If the gateway waits for at least one incoming element, the other incoming branches continue to execute. The run completes after they reach the end.

The **Timeout (seconds)** field sets how long to wait for the incoming branches to finish. If the field is empty, the wait lasts 60 minutes. When the time is up, the gateway gets the `Timeout` status. The timeout is counted from the arrival of the first branch and does not restart after a portal restart.

If the gateway failed, either by the timeout or because an incoming task failed, was declined, or was canceled while only successful completion was awaited, the branches entering it are canceled together with their actions and AI agent runs, and the [Child run when waiting is interrupted](#interrupting-the-wait) setting is applied to the child runs of **Call process** steps. The other process branches continue to execute.

Parallel branches must converge only in a parallel gateway. If branches do not join, each of them must have its own **End** element. The branches of a parallel gateway and all outgoing connections of any other element, except an exclusive gateway and a loop, execute in parallel. A process is not saved if:

- parallel branches converge in an element that is not a parallel gateway;
- an element other than **Start**, **End**, **Error**, and **Note** has no outgoing connections.

The branches of an exclusive gateway can lead to a common element, and parallel branches can lead to a common **Error** element.

When saving, the portal also checks the diagram connectivity: a path from the **Start** element to the **End** element, the connections of loops and timers, and the settings of the **Loop**, **Timer**, **Template**, **AI agent**, and **Datasource** elements, for example, the number of iterations and the time zone. A process with an error in the diagram is not saved, and the reason is given in the error message. A run of a process saved with such an error earlier is rejected with the same reason; such a process can be saved only after the diagram is fixed.

A parallel gateway can also be used to split branches if it is connected after the **Exclusive gateway** or **Loop** elements, or as a helper element that makes the process diagram easier to read.

###### Joining branches in a loop

If a parallel gateway joins branches inside a loop or on a return path along a back connection, on each pass the gateway counts only the branches that finished on this pass. A branch that finished on a previous iteration does not count.

Therefore, each branch entering the gateway must reach it on each pass.
If a branch does not reach the gateway within the element timeout (60 minutes by default), the gateway fails with the `ParallelGateway Join timed out` error and the list of unfinished branches. The timeout is counted from the start of the current pass.

The `tasksCompleted` and `tasksCompletedAny` conditions of an exclusive gateway check whether a task completed at least once during the entire process run, not only on the current pass.

##### Loop

The **Loop** element repeats a process branch either a fixed number of times or for each item of a JSON array from the store. After all iterations are complete, the element connected to the loop exit is activated.

###### Loop mode

Two modes are available:

- **Fixed count**: The **Number of iterations** field, from 1 to 10000. On each iteration, `{{ .store._loop.item }}` holds the iteration number (1, 2, 3…).
- **Foreach collection**: The **Collection template** field, a Go template that must return a JSON array when the process enters the loop. Usually, it is the path to an array written by a previous task: `{{ .store.notification.engagements }}`. Each array item is one iteration; the current item is available as `{{ .store._loop.item }}`. The array can contain up to 10,000 items; a larger array fails the loop.

If the array is empty or the key is missing, the loop body is not executed, and the process immediately follows the **Exit** connection.

For details, see [Process store](store/#looping-over-a-collection-from-the-store).

###### Outgoing connections

Exactly two connections to different elements must leave the **Loop** element:

1. **Loop body**: The branch built from this port is executed on each iteration.
1. **Exit**: Execution continues along this branch after the last iteration.

The **Loop body** and **Exit** ports can be placed on any side of the element; a connection can be moved to another port.

###### Usage

Typical scenarios:

- re-checking the status of an external system with a fixed number of attempts;
- iterating over a list of objects from an API response: a task writes the array to the store, and a loop in the **Foreach collection** mode processes each item;
- nested loops: the parent context is available through `{{ .store._loop.parent }}`.

##### Template

The **Template** element evaluates a Go template without calling an additional action and writes the result to the store as a string.

Configure the following fields:

- **Template body**: Text with the `{{ .store.* }}` and `{{ .process.* }}` placeholders and, inside a loop, `{{ .store._loop.* }}`.
- **Output store key**: The destination dot-path, for example, `rendered_message` or `notification.summary`. A key with a dot is written as a nested object and read as `{{ .store.notification.summary }}`.
- **Format hint**: How to display the value when viewing the run (`text`, `markdown`, `html`, `json`); does not affect the store content.

If the template could not be evaluated or the result cannot be written at the path from the **Output store key** field, the element gets the `Failed` status, and the process fails.

For examples and limits, see [Process store](store/#the-template-element).

##### Datasource

The **Datasource** element starts synchronization of the selected datasources and continues the process when all synchronizations finish.

The following fields are set in the element configuration:

| Field | Required | Description |
| --- | --- | --- |
| **Datasources** | Yes | Datasources the step synchronizes |
| **If a datasource is already being synchronized** | Yes | What to do if a datasource already has a running or queued run |
| **Timeout (seconds)** | No | How long to wait for the synchronizations to finish. `0` means no limit |

The step requests synchronization of all selected datasources. Datasources of different resources can be synchronized at the same time, and datasources of one resource are synchronized one after another. If one datasource creates relations to the entities of another, place them in consecutive steps to set the synchronization order.

Options of the **If a datasource is already being synchronized** field:

- **Fresh data is required**: The step waits for a synchronization that starts reading the datasource after the process reached the step. The step joins a queued run or, if there is none, creates a new one. A synchronization that is already running does not count: the new run waits for it to finish.
- **Wait for the current sync**: The step joins the running run or, if there is none, a queued run. If there are no active runs, a new one is created.
- **Fail**: If at least one datasource has a running or queued run, the step immediately gets the `Failed` status and does not request synchronization of any datasource. If all datasources are free, a new run is created for each of them.

The step gets the `Completed` status if all synchronizations succeeded, and `Failed` if at least one of them failed. Even on a failure, the step waits for the other synchronizations within its timeout.

Deleting a datasource before the synchronization starts causes an error. If the synchronization is already running, it can succeed with the loaded configuration, and the step counts its result.

Then the process proceeds in the same way as after the [Action](#action) element: after a failure, it continues along the outgoing connections if a connection to an exclusive gateway or a connection with a condition leaves the step; otherwise, the process branch ends at this step. The step status is checked in a gateway with `{{ .prev_task.status }}`; the step writes nothing to the process store.

When the timeout expires, the step gets the `Timeout` status, and the synchronization continues. Stopping the process does not cancel the synchronizations already requested either.

Pausing the process and restarting the portal do not interrupt the wait: the step waits for the same synchronizations. The timeout keeps counting during the pause and portal downtime. After resuming, the step takes into account the actual finish time of the synchronizations: if they finished in time, the wait time that expired by the moment of resuming does not lead to `Timeout`.

When the step is passed again, for example, on a new loop iteration, and when the process is retried, the step requests the synchronizations again with the selected mode of handling a busy datasource.

On the run diagram, the **Sync runs** field in the step side panel shows the synchronization status of each datasource, and the **Log** button opens its log. The **Execution log** tab of the step shows which synchronization the step got for each datasource and how it ended.

Viewing synchronization statuses and logs requires the read permission on the corresponding datasource. Access to the entity the process runs for does not grant this permission by itself.

A process with a step without datasources or with a datasource that does not exist is not saved.

##### Timer

The **Timer** element pauses process execution until a specified point in time and then activates the next element.

While the process is waiting only for the timer to fire (there are no other active tasks), the run is set to the `Wait` status. A parallel gateway that waits only for branches with pending timers does not keep the run in the `Running` status either. The run visualization panel shows the banner "Waiting on timer — not before {ends} ({remaining})" with the estimated resumption time.

###### Outgoing connections

Exactly one connection to the next element must leave the **Timer** element. Connections are possible only through the left (input) and right (output) ports.

When the timer is passed again in the same run (for example, through a loop), the firing time is recalculated.

###### Schedule modes

In the timer configuration, select a **Schedule**:

- **Delay after this element starts**: A fixed pause from the moment the process reaches the timer. Set **Delay (seconds)** from 1 to 1,209,600 (14 days).
- **Custom schedule**: Firing at a specified calendar time in the selected time zone (IANA, for example, `Europe/Moscow`).

For the **Custom schedule** mode, specify a **Pattern**:

- **Specific weekday**: **Day of week**, **Time of day** (hour and minute), **Time zone**.
- **Specific day each month**: **Day of month** (1–31), **Time of day**, **Time zone**. If the month does not have that day, the last day of the month is used.
- **Every N days**: **Every N days** (1–365), **Time of day**, **Time zone**. The first firing is no earlier than N calendar days from the day the process reached the timer; when the element is entered again, the calculation is repeated.

**Time of day** is set in the selected time zone (the **Time zone** field) if it differs from the browser time zone.

###### Usage

Typical scenarios: a pause before re-checking the status of an external system, a delayed start of the next step, waiting for a maintenance window or a regular calendar slot.

##### Note

The **Note** element is intended for text explanations on the process diagram: it is not executed at runtime and is not connected to other elements.

In the note configuration, you can set:

- **Text**: Content with Markdown support.
- **Background color**: The background fill color.
- **Text color**: The text color.

A note is always positioned behind the other elements and can be used to visually highlight parts of the process. It is also the only element whose size can be changed.

##### Error

The **Error** element forcibly sets a running process to the `Failed` status: when this element is reached, execution of all process actions is interrupted.

No connections to subsequent elements may leave this element.

### Process parameters

The **Properties** tab configures process parameters that can be used in all actions of the process.

The configuration and use of process parameters are described in [Templating](../../user/templating/#process-parameters).

### Process outputs

Outputs are values a run returns to those who read its result: the [Call process](#call-result) step of the parent run and the user on the **Result** tab of the run window. Outputs are declared on the **Outputs** tab. If no outputs are declared, the run result is only its status.

To declare an output, click **Add output** and fill in the fields:

| Field | Required | Description |
| --- | --- | --- |
| **Name** | Yes | Output name, up to 255 characters |
| **Identifier** | Yes | Latin letters, digits, and `_`, not starting with a digit, up to 64 characters. Output identifiers of a process do not repeat |
| **Type** | Yes | **String**, **Number**, **Yes or no**, **Object**, or **Array** |
| **Required** | No | A successful run must get a value of the output |
| **Value** | Yes | Go template over the run data: `.store`, `.process`, `.context` |
| **Description** | No | Output description, up to 1024 characters |

A process whose output value template has a syntax error is not saved: the portal returns the error "The value template of output "…" has an error" with the output identifier and the template error text.

Output values are evaluated when the run finishes, by the declaration at the moment the run started: changing the process outputs does not affect ongoing runs. The template result is converted to the output type:

- **String**: Text as is.
- **Number**: A number, for example, `42` or `0.5`.
- **Yes or no**: `true` or `false`.
- **Object** and **Array**: A JSON object and a JSON array. Build them with the `toJSON` function, for example, `{{ toJSON .store.build.artifacts }}`.

An empty template result, including one of only spaces, means there is no value. A template that reads a missing store key fails. For a value that may be missing, use `{{ with index .store "version" }}{{ . }}{{ end }}`.

How outputs affect the run outcome:

- A run that is to finish with the `Completed` status checks the outputs against the declaration. If a required output got no value, a template failed, a value does not match the type, or the outputs together exceed 64 KiB, the run gets the `Failed` status with the `outputs do not match the declaration` message and the list of violations.
- A run that finished with another status keeps the outputs that could be evaluated. The other outputs, including required ones, are absent, and this is not an error.
- Retrying the process clears the outputs: they are evaluated again when the new pass finishes.

The outputs of a finished run are shown on the **Result** tab of the run window: the name, identifier, type, and value of each output. While the run is in progress, the tab shows "The result appears when the run ends". For a run that did not finish with the `Completed` status, "The run did not complete successfully. Showing the outputs that were obtained; there are no others" is shown. If the result does not match the declaration, "The result does not match the declared outputs" and the reason for each output are shown. The tab exists only for runs of a process that had declared outputs when the run started.

### Concurrent runs

The **Concurrent runs per entity** setting on the **Launch** tab sets how many unfinished process runs one entity can have:

- **One at a time**: A new run on the entity is rejected while the previous one is in progress. This option is selected for a new process.
- **Up to a set number**: One entity has no more runs than specified in the **Limit** field. The limit is an integer of at least 2.
- **No limit**: The number of runs on one entity is unlimited.

A run in any status except `Completed`, `Partially Completed`, `Failed`, `Timeout`, and `Canceled` is considered unfinished. The limit is checked on every run: manual, from an automation, from a [Call process step](#call-process), through the API, and through the portal MCP server. Changing the setting does not affect ongoing runs. If the limit is reduced below the number of ongoing runs, new runs are rejected until the number of ongoing runs drops below the limit.

A run over the limit is rejected with the `409` code. For the **One at a time** option, the error "Process already running or not completed" is shown; for the **Up to a set number** option, "The process has reached its limit of concurrent runs on this entity: N. Wait for one of them to finish".

The [launch context](#launch-context) is also configured on the **Launch** tab.

### Process store

The process store is a JSON object used to pass data between the steps of one run: identifiers, arrays, intermediate results, and texts from the **Template** element.

For a full description of write rules, operations, loop context, and example scenarios, see [Process store](store/).

In brief:

- **One store per run**: Each process instance has its own store; it can be viewed on the **Store** tab when visualizing the run.
- **Nested paths**: Keys are specified with dots: `notification.module_name`, `ctx.job.id`; array indices are supported: `items[0].status`.
- **Rule-based writes**: Data gets to the store after an action completes successfully or when the **Template**, **AI agent**, **Decision**, and **Call process** elements are passed. Operations for setting a string and JSON, appending, merging, and deleting are available, as well as a condition for each rule. Configuring rules in an action is described in [Process store update](../actions/overview/#process-store-update).
- **Reading**: Go templates `{{ .store.<PATH> }}` in action configuration and gateway conditions. The syntax is described in the [Process store](../../user/templating/#process-store) section of the "Templating" page.

If a key is not in the store, the `{{ .store.<PATH> }}` template fails the step.

### Deleting a process

A process selected in **Call process** steps of other processes cannot be deleted: the portal returns the `409` error "The process is called by: …" with the names of the calling processes. To delete the process, first remove it from the steps of those processes. Ongoing runs do not prevent deletion.

The **Create** button in the **Processes** section is inactive without the global `create:processes` permission, and the **Delete** item in the process card menu is inactive without the global `delete:processes` permission or the `delete:process` permission on this process.

## Running a process

### Manual run

To run a process manually:

1. Go to the entity to run the process for.
1. In the entity menu, select **Run process** or click **Run** next to the process in one of the blocks: **Launch** on the **Overview** tab or **What you can run** on the **Processes** tab.
1. Select the process in the list. If only one process is available, it is selected automatically and the list is not shown.
1. Fill in the process parameters.
1. Click **Run**.

After the run starts, the notification "Process "{name}" started" is shown.

In the **Launch** block on the entity **Overview** tab, the button depends on the [Concurrent runs](#concurrent-runs) setting:

- **One at a time**: While a process run is in progress, **Open** is shown instead of **Run**.
- **Up to a set number**: "N of M running" is shown next to the process, and when the limit is reached, the **Run** button is inactive with the hint "The limit of concurrent runs is reached: M".
- **No limit**: "N running" is shown next to the process, and the **Run** button is always available.

Processes that [run only with a launch context](#launch-context) are not shown on the entity page.

### Launch parameters

The **Run process** dialog opens in the simplified mode. It shows only the process parameters with the [Show in simplified form](../../user/properties/#configuration) flag and the required parameters that have no value. The other parameters keep their default values and are passed at launch.

Above the parameters, the hint "Showing important parameters: {important} of {total}" is shown. If there are no important parameters, "No important parameters" is shown, and if nothing needs to be filled in, the message "This process has no parameters to fill in — click "Run" to start it" is shown.

The **All process parameters** button switches the dialog to the full mode, and the **Important parameters only** button switches it back. The full mode has the following sections:

* **Common process properties**: Parameters defined in the process configuration.
* **Process team properties**: The team whose variables are used during execution.
* **Configuration**: The process diagram. Click a task to enable or disable its action and fill in its parameters.

For the **AI agent** and **Template** elements, the **Enable step** switch is available on the diagram: if it is off, the step is skipped in this run.
For **AI agent** elements whose model the portal supplies, the AI provider for this run is selected in the step side panel. If the provider is set neither in the configuration nor at launch, the error "Set an AI provider on agent steps whose model DDP supplies (click the step on the graph): {steps}" is shown.

The process description is shown under the title in a shortened form; the **more** link expands it.

A run is executed by the process diagram at the moment of launch: changing the process does not affect ongoing runs, their resumption, and retries. The new diagram applies to subsequent runs.

If a required process parameter is not filled in, clicking **Run** shows the error "Fill all required process properties". If a required field of an enabled task is not filled in, the dialog switches to the full mode with the error "Fill all required fields for all enabled tasks".

### Launch context

The launch context is a set of values that a portal section passes to the process at launch, for example, the environment and the system selected on the home page. The user does not enter the context, and it is not stored in the process configuration.

In process templates, the context is available through the `.context` root, for example, `{{ .context.environment.slug }}`. A process run from the catalog gets an empty context. A child run gets the context from the **Launch context** field of the [Call process step](#call-process).

The context composition depends on the home page scenario that starts the process.

If process steps read `.context`, turn on the **Runs only with a launch context** switch on the **Launch** tab. Such a process:

- is not shown on entity pages and in catalog launch lists;
- cannot be selected in automations;
- is started only by a portal screen or mechanism that passes the context, for example, the deploy button on the home page, the **Deployments** page, or AI PDLC, as well as by a Call process step, the API, and the portal MCP server with a passed context.

A run of such a process without a context is rejected with the error "This process requires a launch context and cannot be started directly". The switch is on for the microservice deploy and delete processes from the template registry dataset.

## Execution management

### Process statuses

The run status is shown as one of the following values:

* `Running`: The process is running.
* `Wait`: The process is waiting only for a timer to fire, including when a parallel gateway waits only for branches with pending timers.
* `Unapproved`: The process has no work left other than tasks waiting for action approval. While an **AI agent** step is running or a timer is waiting in a neighboring branch, the run stays in the `Running` or `Wait` status.
* `Paused`: Process execution is paused.
* `Resuming`: The run is being restored after a portal restart.
* `Completed`: All process branches finished, the process reached an **End** element, the [outputs](#process-outputs) match the declaration, and every error is handled: after a task, an **AI agent**, **Call process**, or **Datasource** step that failed, or a declined task, the branch was continued by an exclusive gateway or by a parallel gateway that accepts any final status.
* `Partially Completed`: The process reached at least one **End** element, but some branches stopped: on a task, an **AI agent**, **Call process**, or **Datasource** step that failed without handling, on a declined task without handling, on a step canceled by a user, or on a parallel gateway that failed. The status is set when no running steps are left in the run: while another branch is working, for example, waiting for approval, the run stays in the `Running`, `Unapproved`, or `Wait` status.
* `Failed`: The process finished with an error: no **End** element was reached, the process reached an **Error** element, an exclusive gateway condition could not be evaluated, or the run result does not match the output declaration.
* `Canceled`: A user stopped or canceled the run. A run that did not reach any **End** element also gets this status if its branches stopped only on steps canceled by a user.

### Management operations

Run management buttons are shown on the run card in the **My Activities** panel on the **Processes** tab. The set of buttons depends on the run status:

* **Retry process**: Starts the process again from the **Start** element by the diagram the run started with; the run timeline is kept, the process store is cleared, and action approval is requested again. A run in the `Running`, `Wait`, `Paused`, `Resuming`, or `Unapproved` status cannot be retried: stop it first. Retrying stops the running AI agent runs of the process.
* **Pause process**: Pauses a run in the `Running` status.
* **Resume process**: Resumes a run in the `Paused` status.
* **Cancel process**: Cancels a run in the `Running` or `Paused` status. The run gets the `Canceled` status.
* **Stop process**: Stops a run in another unfinished status, for example, `Wait` or `Unapproved`. The run gets the `Canceled` status.
* **Delete process**: Deletes a run in any status. An unfinished run is stopped first: its actions and AI agent runs are canceled.

Stopping, canceling, retrying, and deleting a parent run apply the [Child run when waiting is interrupted](#interrupting-the-wait) setting of **Call process** steps to its child runs. Child runs with the **Cancel** option are stopped, and the stop reason is written to their log. Permissions on the entities of child runs are not checked to stop them.

A child run awaited by a parent run step in the **Wait for completion** mode cannot be retried: the retry button is inactive, and the tooltip shows "Retry is unavailable: the parent process uses the result of this run." In this case, the API returns the `409` error. Retry the parent run instead. If the parent run is deleted, the child run is retried as a regular one. Deleting a child run awaited by a step ends this step with the `Failed` status.

The same operations are available in the **Run history** table on the entity **Processes** tab. There, canceling and stopping are performed by one button. The buttons for running processes and managing runs on this tab are inactive if the user does not have the [`control:processes`](../security/rbac/) permission globally, on the entity resource, or on the entity itself.

### State tracking

While the user has running processes, the **My Activities** panel icon in the portal top bar is replaced by an indicator. The **Processes** tab of the panel shows the number of running processes and the line "Processes running: {count}"; the list is updated when a process starts and finishes.

In the **Run history** table on the entity **Processes** tab, you can view:

* A list of all process runs for the entity.
* Detailed information about each run.
* Action execution logs.
* The status of each process element.
* The process execution timeline.
* The contents of the [process store](store/#viewing-the-store-during-execution) on the **Store** tab.
* The [run outputs](#process-outputs) on the **Result** tab.
* The relation to the parent and child runs of a [Call process step](#viewing-child-runs).

#### Timeline

The process run visualization panel has the **Timeline** tab that shows the process execution history: for each element that took part in the current run, the start and end times, duration, and state are shown.

The element state is shown by the bar color and the legend caption: **Completed**, **Completed after retry**, **Running**, **Waiting**, **Awaiting approval**, **Failed**, **Declined**, **Canceled**, or **Skipped**. **Declined** means a task whose action did not start because of [execution conditions](../actions/overview/#execution-conditions), and **Skipped** means a step disabled at launch.

While the run is in progress, unfinished elements extend to the **Now** mark. After the run finishes, an element that did not finish by itself, for example, a loop on whose iteration the process failed, ends at the moment the run finished and gets its final status.

#### Run diagram

While the run is in progress, the diagram is updated every 5 seconds. The element state is shown by a mark in the element corner: completed, completed after retry, failed, declined, canceled, running, waiting, skipped, or awaiting approval. For a finished run, the side panel of an element that did not finish by itself shows the final run status and its finish time.
A task awaiting approval can be approved with the **Approve** button right on the diagram. The button is active only for users from the list of action [approvers](../actions/overview/#approval).

The passed path is highlighted, and connections the process did not follow are shown in light gray. Elements passed on previous loop iterations are dimmed, and the loop shows "Iteration {current} of {total}".
If an element was executed several times, its side panel shows the log of each pass separately with the "Visit {n}" header.

#### Process log

A detailed execution log is available for each process run. On the run diagram, it is collapsed into the **Process run log** line; if the log has errors, their number "Errors: {count}" is shown next to it.

To view the log:

1. Click **Show log**. The log opens under the diagram or to the left of it, where it was opened last time.
1. To move the log to the left of the diagram or back, click **Dock log to the left** or **Dock log to bottom**.
1. To open the log in a full-screen window, click **Open log in a separate window**.
1. To collapse the log, click **Hide log**.

Whether the log is open or collapsed and its position are saved in the browser.

The **Download diagnostics** button in the process run window downloads a JSON file for analyzing the run. The `instance` field of the file holds the run description: status, elements, event history, and store contents. The `executionLog` field holds the full execution log line by line, without color markup.

The minimum message level in the log is set by the `logger.executionLevel` module parameter: `info` by default, and messages of the `debug` level are not shown. The parameter also applies to the logs of actions, datasource synchronizations, and health checks.

## Usage examples

### Creating a configured project

A typical process diagram:

1. **Start**: Starts the process.
1. **Action**: Creates a project in GitLab.
1. **Exclusive gateway**: Checks whether the creation succeeded.
1. **Action** (on success): Configures the project variables.
1. **Action** (on failure): Sends an error notification.
1. **End**: Completes the process.

### Deploying an application

A typical process diagram:

1. **Start**: Starts the deployment process.
1. **Parallel gateway**: Splits into branches.
1. **Action** (branch 1): Creates a namespace in Kubernetes.
1. **Action** (branch 2): Creates secrets in Vault.
1. **Parallel gateway**: Waits for both branches to finish.
1. **Action**: Deploys the application.
1. **End**: Completes the process.

## Limitations

The following limitations apply to processes:

* A **Loop** element in the **Fixed count** mode runs from 1 to 10,000 iterations.
* The collection of a **Loop** element in the **Foreach collection** mode can contain up to 10,000 items. A larger collection fails the loop.
* The **Delay (seconds)** field of a **Timer** element accepts values from 1 to 1,209,600 (14 days), and the **Every N days** field accepts values from 1 to 365.
* The body of a **Template** element is no more than 1 MiB.
* The call nesting depth of the **Call process** element is no more than 10.
* A process declares no more than 50 outputs. The outputs of one run together take no more than 64 KiB.
* The timeout of an **AI agent** step with a new workspace for the step is no more than 720 hours.
* The limit of concurrent process runs on an entity is set by the [Concurrent runs](#concurrent-runs) setting.
* A task that does not finish within the time set in the **Timeout (seconds)** field is interrupted and gets the `Timeout` status. If the field is empty, the wait lasts 60 minutes.
