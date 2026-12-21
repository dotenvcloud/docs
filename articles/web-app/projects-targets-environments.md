---
title: Projects, Targets & Environments
slug: projects-targets-environments
order: 3
description: Create and organize the DotEnv hierarchy — projects, their targets, and the environments where secrets live.
tags: [web-app, projects, targets, environments, hierarchy]
---

# Projects, Targets & Environments

Below the organization, DotEnv organizes your secrets into three nested levels:
**Project → Target → Environment**. You build this structure from the **Projects** area of the
dashboard (`/dashboard/projects`).

## Projects

A **project** represents one application or service. Each project has a name and a **slug** (a
short, URL-safe identifier used by the CLI and SDKs).

### Create a project

1. Go to **Projects** (`/dashboard/projects`).
2. Click **Create project** (`/dashboard/projects/create`).
3. Enter a name (the slug is derived from it) and save.

> Project creation is subject to your plan's project limit. If you have reached the limit you
> will be prompted to upgrade. See [Billing & Plans](billing-and-plans).

### Manage a project

Open a project (`/dashboard/projects/{project}`) to see its targets and settings. From there you
can:

- **Edit** the project (`/edit`) — including its name and the **Secret versioning** toggle.
  See [Secret Versioning](secret-versioning).
- **Delete** the project (`/delete`) — this moves the project, with its targets, environments, and
  secrets, to the [trash](#trash).

## Targets

A **target** is a deployment context inside a project. Use targets to separate, for example, a
**backend** service from a **web** front end, or to split by region. Each target has a name and
a slug.

### Create a target

1. Open a project.
2. Choose **Create target** (`/dashboard/projects/{project}/targets/create`).
3. Enter a name and save.

You can **edit** or **delete** a target from its page
(`/dashboard/projects/{project}/targets/{target}`). Deleting a target moves it, with its
environments, to the [trash](#trash).

## Environments

An **environment** is where secrets actually live. Typical environments are **production**,
**staging**, **development**, and **local**, but you are free to create your own.

### Environment status

Every environment has a **status**, which controls how it is labeled and color-coded:

- **Production** (highlighted as the highest-risk context)
- **Staging**
- **Development**
- **Local**
- **Custom** — pick "custom" and type your own status; it is automatically slugified
  (lowercased, spaces become hyphens).

There is also an **Is production** flag you can set when creating or editing an environment.
Marking an environment as production signals that it holds live, sensitive values and should be
treated with extra care.

### Create an environment

1. Open a target.
2. Choose **Create environment**
   (`/dashboard/projects/{project}/targets/{target}/environments/create`).
3. Enter a name, pick a status (or a custom one), optionally add a description, set the
   **Is production** flag if appropriate, and save.

You can **edit** or **delete** an environment from its page. Deleting an environment moves it to
the [trash](#trash).

## Trash

Deleting a project, target, or environment (from the dashboard or the API) moves it, and
everything under it, to the organization's trash. Its name and slug are free immediately.

Open **Trash** in the sidebar (`/dashboard/organizations/trash`) to see everything deleted in the
organization. Each project page also has a **Trash** section for that project's targets and
environments.

- **Restore** brings back exactly what was deleted together. It is refused, with a message, if a
  live item with the same name exists, if the parent is still in the trash, or if it would exceed
  your plan's limits.
- If the project's client-side key was rotated while an item was in the trash, its
  client-encrypted secrets are still encrypted with the old key. The item restores, with a
  warning naming that key version; those secrets only decrypt with that key.
- **Delete forever** removes one item permanently.
- **Empty trash** removes everything in the organization's trash permanently. It requires the
  `project:delete` permission.

Restore and delete forever need the same permission as deleting that item. Restoring is
available in the dashboard only; there are no API or CLI trash endpoints yet.

To have the trash cleaned automatically, see [Trash auto-delete](organizations#trash-auto-delete).

## How the pieces fit together

Once your hierarchy exists, you add and edit the actual variables in the
[Multi-Level Secret Editor](managing-secrets), which lets you pick a
project → target → environment and edit secrets at all three levels with overrides cascading
down. The structure you build here is also exactly what you reference from the CLI and SDKs
(by organization, project slug, target slug, and environment slug).

## Tips for organizing

- Keep **project-level** secrets for values shared everywhere (e.g. a third-party API base URL).
- Use **target-level** secrets for values that differ between deployment contexts.
- Reserve **environment-level** secrets for values that change per environment (e.g. the
  production database URL vs. the local one).
- This mirrors the most-specific-wins merge, so you only override what truly differs.
