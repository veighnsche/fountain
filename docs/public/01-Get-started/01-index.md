# Fountain handbook

Fountain is Forgejo with native extensions. Run it as your software forge, then install packaged applications that add their own pages, panels and backends without rebuilding the forge.

## What Fountain is

Fountain is a maintained fork of [Forgejo](https://forgejo.org/). It keeps everything Forgejo provides — Git hosting, issues, pull requests, organizations, permissions, Actions and the package registry — and adds a host for independently built extension packages.

Each Fountain release is based on a specific Forgejo release. Versions take the form `UPSTREAM-fountain.N`, for example `15.0.10-fountain.3`: the upstream Forgejo version followed by Fountain's own release number. Fountain is distributed under GPL-3.0-or-later, like Forgejo.

Forgejo's [documentation](https://forgejo.org/docs/latest/) remains the reference for the underlying forge: accounts, repositories, Actions, authentication sources and general administration. This handbook covers what Fountain adds and how to run it.

## What an extension adds

An extension is a package with a manifest, a backend executable and, optionally, browser modules. Fountain validates it, starts its backend and connects its contributions to the forge.

| Capability | What it gives you |
| --- | --- |
| Native pages | Pages at host-owned routes in the global, repository, user settings and site administration areas, rendered inside Forgejo's own layout and navigation, with declared subroutes. |
| Persistent panels | Browser components that keep their DOM, local state and live streams while people move between supported forge pages. A page and a panel can share one retained instance. |
| Extension backends | Separately built executables that the host starts, supervises and reaches over a private Unix socket, each with its own persistent data directory. |
| Host-checked identity and permissions | Every request carries the signed-in actor and, on repository pages, the repository and current permission. The host checks access before the extension sees a request. |
| Background collaboration | A separate authorization path for work without a browser: native snapshots and conditional issue, Git, pull request, review and merge operations with journaled, replay-safe results. |
| Package lifecycle | Local installation, verified catalog downloads, live enable and disable in site administration, required packages that gate readiness, and durable requested state. |

## Installing an extension does not rebuild the forge

Fountain never compiles extensions. You install a prebuilt package directory, or let Fountain download a pinned archive from a trusted catalog, and the host starts it. Replacing or removing a package leaves the Fountain executable, the database and the extension's private data in place.

## Fountain and Soda OS

Soda OS is a downstream product that builds on Fountain and ships its own extensions on top of it. Fountain runs on its own; its release image contains the forge and the extension host with no extensions preinstalled.

## Where to go next

| What you want to do | Start here | Continue with |
| --- | --- | --- |
| Understand the moving parts | [How Fountain extensions work](02-how-extensions-work.md) | [Extension trust model](../03-Manage-extensions/05-trust-model.md) |
| Run a forge | [Run Fountain in a container](../02-Run-Fountain/01-run-the-container.md) | [Fountain versions and upgrades](../02-Run-Fountain/03-versions-and-upgrades.md) |
| Run without containers | [Run the Fountain binary](../02-Run-Fountain/02-run-the-binary.md) | [Enable extensions](../03-Manage-extensions/01-enable-extensions.md) |
| Add an extension to your forge | [Enable extensions](../03-Manage-extensions/01-enable-extensions.md) | [Install and manage packages](../03-Manage-extensions/02-install-and-manage-packages.md) |
| Distribute extensions to many forges | [Verified extension catalog](../03-Manage-extensions/03-verified-catalog.md) | [Required packages](../03-Manage-extensions/04-required-packages.md) |
| Build an extension | [Package layout and manifest](../04-Build-an-extension/01-package-and-manifest.md) | [Pages and panels](../04-Build-an-extension/02-pages-and-panels.md) |
| Look up a setting | [Extension configuration reference](../05-Operate/01-configuration-reference.md) | [Native operation recovery](../05-Operate/02-native-operation-recovery.md) |
