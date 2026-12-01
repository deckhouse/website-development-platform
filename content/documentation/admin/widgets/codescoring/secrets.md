---
title: CodeScoring. Secrets
description: Project secret findings and scan controls from CodeScoring
weight: 30
---

The widget displays a table of secrets detected in a project by CodeScoring and lets you start and cancel secret scanning.

To start a scan, click **Start scan**. In the launch window, select a branch or tag from the project settings in CodeScoring, or keep the **Do not specify a branch** value.

If the list of branches and tags fails to load, the widget still shows the scan results and the warning "Branches and tags could not be loaded. Scan results are available." The **Retry loading branches** button loads the list again.

## Configuration

| Name       | Required | Description                | Default value |
| ---------- | -------- | -------------------------- | ------------- |
| URL        | Yes      | CodeScoring URL            | —             |
| Project ID | Yes      | Project ID in CodeScoring  | —             |

## Authentication

Authentication is described in [External services](../../external-services/#codescoring).
