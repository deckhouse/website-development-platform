---
title: Workspaces
description: Creating a workspace with an IDE and an AI agent, working with a repository, system packages and the system reset, the project start script, stopping, aborting operations, updating and diagnostics.
weight: 55
---

A workspace is a personal IDE and an OpenCode AI agent in Kubernetes. The agent reads and changes files, runs commands and responds in the workspace chat or in the AI assistant. The IDE and the chat work with the same files; after the workspace stops, the data is kept on a persistent volume.

A workspace is created from a template that defines the repository, the tools and the launch parameters. If the template allows it, a workspace can be created with a repository or with an empty working directory.

## Your workspaces

Open **Home** → **AI tools** → **Workspaces**. The section shows your workspaces.

Find a workspace by name or repository and select a status filter: **All**, **Running**, **Stopped**, **In progress** or **Need attention**. The card shows the status, the repository and the current operation. **Open** opens the page with the agent chat; **IDE** opens the editor. While an operation runs, the card shows the [**Abort**](#aborting-an-operation) button. The usage of the configured limits is shown above the list.

The list also shows the workspaces that a process step created on your behalf for a single agent task. The portal deletes them after the task or the process run finishes.

## Creating a workspace

Before you create a workspace, connect an [AI provider](ai-assistant/#connecting-an-ai-provider). If the template uses personal credentials, fill in the credentials for its Kubernetes and Git connections on the home page, in **My access** → **Credentials**.

To create a workspace from the home page:

1. Open **Home** → **AI tools** → **Workspaces** and click **Create**.
1. In the **Template** step, select a template card and click **Next**. The search filters templates by name and description.
1. In the **Parameters and launch** step, enter a **Name** and check the template version. For a regular launch, use the active published version.
1. If the template allows selecting a repository, fill in **Repository URL** and, if needed, **Branch or tag**. An empty branch means the default branch of the repository. The URL must use HTTPS and belong to the Git connection of the template.
1. If needed, select **Resource of the entity** and **Catalog entity**. The binding is set at creation; the processes of the entity need it to run tasks in this workspace.
1. Fill in the required template parameters and select **AI provider** and **Lifetime**. Check the summary on the right and click **Create**.
1. Wait for the **Running** status. After creation, the workspace page opens; while the operation runs, it shows the log, and after the start, the agent chat.

If there are no templates or the create button is unavailable, contact the portal administrator.

## Workspace page

Click **Open** on the card to open the workspace page. The agent chat is in the center. The buttons in the header open the IDE and the apps, start and stop the workspace and, while an operation runs, abort it. The **More** menu contains **Update version**, [**Reset system…**](#system-reset), **Retry operation** after a failed operation and [**Delete**](#deleting-a-workspace).

**Details** opens a side panel with the **Operations**, **Diagnostics** and **Apps and ports** tabs. Use them to check how the template was applied, the pod state and the app publications. The chat stays on the page while the panel is open.

If the workspace is stopped, start it to continue the chat. If an operation fails, use **Show log**, fix the cause and click **Retry operation**. Only the workspace owner can use the agent chat.

## Working in the IDE

Open the card of a running workspace and click **Open IDE**. Allow the browser to open a new tab.

The IDE opens on a separate HTTPS domain. The portal checks the sign-in; to sign in again after the session expires, click **Open IDE**. The working directory of the standard template is `/workspace/code`.

In the IDE terminal, the `opencode` command connects to the same agent that responds in the portal chat. File changes are visible in the IDE and in the chat. To save the result in Git, review the changes, create a commit and push it to the repository.

## Workspace apps

On the workspace page, click **Details** → **Apps and ports**. The tab shows the template apps and the published ports. In the starter template, the **Terminal** app opens a command line in the browser with access to the workspace files. The terminal is intended for the workspace owner.

To open an app, click **Open** on its card. The **Running** indicator means that the port is listening in the pod; check the readiness of the app itself after you open it. After you start a server, click **Refresh** to reload the port state.

### Publishing a port

To preview a web app, publish its port:

1. Start an HTTP server in the IDE, in the web terminal or through the agent. It must be available at `127.0.0.1` inside the pod. Publishing supports HTTP and WebSocket.
1. Open **Details** → **Apps and ports** and click **Publish port**. You can also click **Publish** next to the port in the **Ports listening in the Pod** block.
1. Fill in **Name**, **Port** and **Access level**. The template limits the allowed levels.
1. Confirm the publication and open the resulting address. If needed, copy it with **Copy the address**.

The workspace owner can publish ports. Publishing creates a route; start the app server yourself. For a server that checks the `Host` header, allow the external host of the published port.

In the starter template, the address looks like `https://p1-ddp-ws-<WORKSPACE_SUFFIX>.<IDE_DOMAIN>`. Here `<WORKSPACE_SUFFIX>` is eight hexadecimal characters of the workspace UUID, and `<IDE_DOMAIN>` is the domain set in `local.ide_domain`. The template defines the number of available addresses; the starter template has eight. If all reserved addresses are taken, unpublish a port you no longer need. If the template reserves no addresses (`app_slots = 0`), the template settings must be changed to publish a port. A port already used by a template app is not published again.

### Access through a link

Before you share a link, select the **Access level**:

| Level | Who can open |
| --- | --- |
| **Owner only** | Workspace owner |
| **DDP users** | Any user signed in to the portal who is not blocked |
| **Public** | Any visitor without signing in to the portal |

Access to an app through a link does not grant access to the workspace card, the IDE or the chat. Keep web terminals available only to the owner: commands get access to the owner's files and tokens inside the pod.

Change the level of a published port in its row. To close the address and free the slot, click **Unpublish** and confirm. The server inside the pod keeps running. Route changes are applied in about 15 seconds.

Stopping the workspace makes its apps unavailable; after the start, the published addresses are used again. If **The current template version does not reserve this address** appears after a template update, unpublish the port and publish it to a free address.

## Giving the agent a task in the chat

To have the agent change the project:

1. Click **Open** on the workspace card on the home page. For an existing AI assistant chat, use **Attach a workspace**.
1. Make sure that the chat shows the attached workspace.
1. Send a task with the expected result, for example:

   ```text
   Examine the project, add a /healthz check and a test for it. Run the related tests and show the changed files. Do not create a commit.
   ```

1. Review the response, the commands run and the file changes.

A workspace runs one task at a time. Further messages wait in a queue. Stopping the response interrupts the current task; the workspace itself keeps running.

The confirmation mode defines whether the agent performs actions automatically or asks for permission. In the mode with confirmations, answer the request in the chat; a saved permission for a repeated action can be revoked. The details are in the workspace chat guide.

## Stopping and lifetime

To stop a workspace, click **Stop** and confirm. The IDE and the current task are interrupted; the files and the state on the persistent volume are kept.

**Lifetime** is set from 1 to 720 hours. When it expires, the portal stops the workspace automatically and [retries a failed stop itself](#retries-of-portal-operations). Stopped workspaces do not count towards the limit of running workspaces; their persistent volumes keep using storage.

To continue, click **Start**. At start, the standard template keeps the existing Git working copy and does not clone the repository again. Get the changes from the remote repository with regular Git commands.

## Aborting an operation

An operation that creates, starts, stops, updates, resets the system of or deletes a workspace can be aborted if it takes too long or was started by mistake. For example, creation waits for a pod that does not start because of a script error.

To abort an operation:

1. Click **Abort** in the header of the workspace page, on the workspace card or next to the current operation on the **Operations** tab.
1. Confirm the action.
1. Wait for the operation to finish. While it stops, **Aborting…** is shown instead of the status.

An operation in the queue is aborted at once, an operation waiting for the pod within a few seconds. If OpenTofu is running, the portal stops its Job, and OpenTofu saves its state before it exits; aborting can take about two minutes. If OpenTofu finishes before it is stopped, its result is applied.

The aborted operation gets the **Aborted** status and the **Aborted by** mark with the user name, and the workspace gets the **Failed** status. The Kubernetes objects already created are kept. Then select **More** → **Retry operation** or [delete the workspace](#deleting-a-workspace).

Aborting requires the same permission as stopping the workspace.

## Updating the template

Publishing a new active template version does not update existing workspaces automatically.

To apply a new version:

1. Stop the workspace.
1. Open **More** → **Update version**.
1. Check the selected version and the parameters. If the active published template version is newer than the current one, the form offers it right away. The current draft stays selected if it is available to the user. If needed, select another available version. The form marks new, removed and changed values.
1. Confirm the update and check its result on the **Operations** tab. Switching to another version is available without changing the parameter values.
1. After a successful update, start the workspace.

The update also applies the workspace and gate images of the current portal version. A start after a stop does not change the images. The update does not change the [system packages](#system-packages) on the volume.

The data on persistent volumes is kept. A template change that deletes or replaces an existing persistent volume is rejected. Files managed by the template can be overwritten at the next start. Before the update, save the changes you need in Git.

## System packages

Ubuntu packages are installed with `sudo apt-get install` in the terminal, in the IDE or by the agent. Before the first install, run `sudo apt-get update`: the package lists are empty after the workspace is created and after a [system reset](#system-reset). For example:

```shell
sudo apt-get update
sudo apt-get install -y postgresql-client
```

The `apt-get install` command without `sudo` fails.

The system directories `/usr`, `/etc`, `/var`, `/opt` and `/root` are stored on the persistent volume of the workspace. An installed package stays after a stop and a start and is available to the agent, the terminal and the IDE.

The administrator turns on root privileges in the workspace in the template. Without them, `sudo` runs the command through fakeroot: `apt-get` and `dpkg` work, while services that switch to another user, ports below 1024 and programs that need real root do not.

An update of the portal or of the [template](#updating-the-template) does not change the packages on the volume. To update them, run `sudo apt-get upgrade` or reset the system.

## System reset

A reset creates the system directories of the workspace again from the image. Installed packages and changes to system files are lost. The repository code, including uncommitted changes, and the home directory stay. Install the packages the project always needs in the [repository start script](#project-tools): it also runs after a reset.

To reset the system:

1. On the workspace page, open **More** → **Reset system…**. The action is also available in the row menu of the workspace list and in the workspace window.
1. In the **System reset** window, click **Reset system**.
1. Wait for the operation to finish on the **Operations** tab. While it runs, the workspace has the **System reset** status.

A stopped workspace stays stopped, and the system is created again at the next start. A running workspace restarts at once, and the current agent task is interrupted. The reset of a running workspace finishes when the workspace is ready again.

The reset is available for a created workspace without a running operation and requires the same permission as an update. If the template version of the workspace does not support the reset, the portal responds with "The template version of this workspace does not support a system reset. Update the workspace to a template version with the system on the volume".

If the reset fails or is aborted, the system is reset at the next update of the workspace. To reset it now, select **More** → **Retry operation**.

If the administrator turns root on or off in the template, the workspace does not start until its system is reset. The **Diagnostics** tab shows the reason and the **Reset system…** button.

## Project tools

A template can run a start script from the repository at every pod start. In the starter template, it is `.ddp/workspace/start.sh`; the administrator sets the path in the template, and in the workspace it is available in the `DDP_REPOSITORY_START_SCRIPT` environment variable. The script installs the tools the project needs, such as a compiler or a linter. If the repository has no such file, the workspace starts without it.

The script runs in the `bootstrap` container before the agent, the terminal and the IDE start, from the root of the working copy, as the user of the workspace. Its run time is limited by `DDP_REPOSITORY_START_TIMEOUT` in seconds, 300 in the starter template. When you write the script, take the following conditions into account:

- Install system packages with `sudo apt-get install` as described in [System packages](#system-packages). Install other tools into `$HOME/.local` and create links to their commands in `$HOME/.local/bin`: this directory is the first in `PATH` of the agent, the terminal and the IDE.
- Variables exported by the script are not passed to other containers.
- The script runs at every start. Check whether the required version is installed so that it is not downloaded again.
- Put temporary files into `TMPDIR`: this directory on the persistent volume is cleared before every start.
- Processes the script leaves in the background exit together with the `bootstrap` container.
- The script output is visible to everyone who can view the workspace. Do not print tokens and passwords.

The following script installs a system package if it is not installed yet:

```bash
#!/bin/bash
set -euo pipefail
if ! command -v psql >/dev/null; then
  sudo apt-get update
  sudo apt-get install -y postgresql-client
fi
```

The following script installs Go from the official archive once for each version:

```bash
#!/bin/bash
set -euo pipefail
version=1.27.4
sha256=7226736c2339719cda28fbf3a54d71aa63bcefe376e98cef00034268dab24840
target="$HOME/.local/go-$version"
if [ ! -x "$target/bin/go" ]; then
  archive="$(mktemp)"
  curl -fsSL -o "$archive" "https://go.dev/dl/go$version.linux-amd64.tar.gz"
  echo "$sha256  $archive" | sha256sum -c -
  rm -rf "$target.tmp"
  mkdir -p "$target.tmp"
  tar -xzf "$archive" -C "$target.tmp" --strip-components=1
  mv "$target.tmp" "$target"
  rm -f "$archive"
fi
mkdir -p "$HOME/.local/bin"
ln -sfn "$target/bin/go" "$target/bin/gofmt" "$HOME/.local/bin/"
```

A non-zero exit code or a timeout stops the start: the pod stays in the `Init:Error` state, and the reason is shown in the `bootstrap` container log on the **Diagnostics** tab. The create or start operation keeps waiting for the pod until its own timeout; to stop waiting, [abort it](#aborting-an-operation). The output of the last run is also saved to `$DDP_STATE_DIR/.ddp/repository-start.log`, and the exit code to `$DDP_STATE_DIR/.ddp/repository-start.status`.

The script is read from the working copy on the volume: from the current branch, including uncommitted changes. The portal does not fetch changes from the remote repository, so a fix pushed to the repository does not reach a workspace that does not start because of the script. Before a restart, test the changed script in the terminal from the repository root:

```shell
mkdir -p "$DDP_STATE_DIR/tmp" && TMPDIR="$DDP_STATE_DIR/tmp" bash "$DDP_REPOSITORY_START_SCRIPT"
```

If the workspace no longer starts because of the script, recreate it or ask the administrator to turn off the script in the template.

## Diagnostics

On the workspace page, click **Details** and find the last failed operation. Use the matching tab:

| Tab | What to check |
| --- | --- |
| **Operations** | OpenTofu output during creation, start, update, system reset or deletion |
| **Diagnostics** | State of the operation processor and the agent channel, StatefulSet, pod, containers and persistent volumes, Kubernetes events, current and previous container logs |

Look for task execution errors in the agent chat.

### Operation in the queue

Workspace operations are run by the operation processor, the mechanism of the DDP backend that works off their queue. While an operation waits in the queue, it shows **Queued since <time>**. If the processor cannot take the operation, the operation shows the reason instead:

| Message | Action |
| --- | --- |
| **Workspaces are not configured on the backend: nobody will run the operation. Abort it** | Abort the operation and contact the DDP administrator |
| **The operation processor has made no pass over the queue since <time>. Contact a DDP administrator** | Send the time from the message to the administrator |
| **The operation processor has failed to work off the queue since <time>. Contact a DDP administrator** | Send the time from the message to the administrator. The administrator sees the error text of the processor on the **Diagnostics** tab |
| **The operation processor has not reached the queue since <time>…** | Send the time from the message to the administrator: polling the running operations takes the whole pass of the processor |
| **Another backend instance works off the queue but has not taken the operation since <time>. Contact a DDP administrator** | Send the time from the message to the administrator |

A one-off error of the processor disappears with the next successful pass over the queue, in a few seconds.

The **Operation processor** block on the **Diagnostics** tab shows the state of the processor and the time and outcome of its last pass. A DDP administrator also sees the error text in it and the workspaces whose operations the processor did not manage to poll.

If workspaces are not configured on the backend, start, stop, update, deletion with the resources and retry of an operation are refused with the error **Workspaces are not configured on the backend. Contact the DDP administrator**.

Common causes and actions:

| Symptom | Action |
| --- | --- |
| The repository cannot be cloned | Check the URL and the Git token of the account the template uses |
| The pod cannot pull an image | Send the error message from the diagnostics to the administrator |
| A persistent volume is not ready | Send the storage connection error message to the administrator |
| The `bootstrap` container fails | Read its log. Check the repository and the credentials; report template errors to the administrator |
| The `bootstrap` log shows an error of the repository start script | Fix the script as described in [Project tools](#project-tools) |
| "Root was turned on or off in the template, and the workspace system was created in the previous mode…" | [Reset the system](#system-reset) with the **Reset system…** button next to the message |
| "The template now sets a different user, and this workspace was created for the previous one, so it cannot run with the new one…" | Stop the workspace and update it to a template version with the previous user, or create a new workspace. A system reset does not change the user |
| "A directory of the previous system, created with root, is left on the volume…" | The workspace works. To free space on the volume, save the changes to the repository and create the workspace anew |
| The **Unavailable** status, and **Agent channel** shows **Not connected** | Send the message from the diagnostics to the administrator: the workspace gate does not connect to the portal |
| An operation takes too long | [Abort the operation](#aborting-an-operation) and check its output and the diagnostics |
| The IDE does not open while the pod is running | Click **Open IDE** again. If the error persists, send the address and the browser message to the administrator |
| The limit of running workspaces is reached | Stop a workspace you do not need or ask the administrator to change the limit |

After you fix the cause, click **Retry operation**.

## Deleting a workspace

Before you delete a workspace, push the changes you need to Git or copy the files from the IDE.

To delete a workspace:

1. On the workspace page, open **More** → **Delete**. The **Delete** action is also in the row menu of the workspace list and in the workspace window.
1. In the **Delete the workspace "<name>"** window, choose how to delete it:
   - **Delete with the resources in the cluster** removes the workspace objects in Kubernetes and the persistent data. This option is selected by default.
   - **Delete from DDP only**: the workspace gets the **Deleted** status, and its objects stay in Kubernetes; remove them in the cluster manually. Choose this option when the cluster is unreachable or the deletion does not go through.
1. Click **Delete**.

**Delete from DDP only** is available to a DDP administrator: it requires the global permission to delete workspaces and access to the administration page. Other users see the option disabled with the caption **Available to a DDP administrator**. If workspaces are not configured on the backend, **Delete with the resources in the cluster** is disabled, and **Delete from DDP only** is selected.

Stop a workspace for a break in work; delete it to free the resources for good.

A workspace can be deleted while another operation runs. The deletion window names the operation that will be aborted. The portal aborts that operation and starts the deletion after it finishes. Until then, the workspace page shows **The workspace will be deleted once the operation stops**. An operation in the queue is aborted at once, and the deletion waits in the queue. If the operation processor does not take operations from the queue, the deletion window warns: **The deletion with the resources will wait in the queue**, and names the [reason of the wait](#operation-in-the-queue). Deletion from DDP only breaks off the running operation without waiting.

A deletion that the portal requested itself, for example the deletion of the workspace of a process step after the step ends, is [retried by the portal](#retries-of-portal-operations) if it fails.

## Retries of portal operations

The portal retries a failed deletion or stop itself if the portal, not a user, requested it. For example, it stops a workspace when its lifetime expires and deletes the workspace of a process step after the step ends. A user retries a failed operation of their own with **More** → **Retry operation**.

Attempts are counted in series. A series is the failed operations of one kind that the portal requested one after another; any other operation of the workspace starts a new series. A series has at most five attempts including the first operation: the next one starts no earlier than 1, 5, 15, and 60 minutes after the previous failed attempt ends. Each attempt is a separate operation on the **Operations** tab: the list shows **system** for it, and the operation details show **requested by the system**.

The portal does not retry an operation if, after the failure, a user started, updated, or deleted the workspace, aborted the operation or retried it, or an administrator deleted the workspace from DDP only.

A line at the failed operation shows the state of the retry:

- **The system will retry the deletion no earlier than HH:MM, attempt N of M** or **The system will retry the stop no earlier than HH:MM, attempt N of M**: the local time, the number of the next attempt, and the attempt limit of the series.
- **The system no longer retries the deletion** or **The system no longer retries the stop**: the attempts of the series are used up.

The line is shown under the error message on the workspace page and at the selected operation on the **Operations** tab of the **Details** panel. The workspace window opened in **AI** → **Workspaces** and from an AI assistant chat shows it too. The workspace list and the cards on the home page do not show it. While a retry is pending, an open page refreshes itself and shows the new attempt without a reload.

After the fifth failed attempt, the workspace keeps the **Failed** status, and no notification is sent. An administrator finds it in the workspace list, fixes the cause, and clicks **Retry operation**. An administrator can [delete from DDP only](#deleting-a-workspace) a workspace that failed to be deleted.
