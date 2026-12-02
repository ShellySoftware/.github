<div align="center">

<img src="assets/logo.png" width="88" height="88" alt="Shelly">

# Shelly

**A home server you set up and run from one desktop app.**

Files, photos, backups and your own apps — on a computer you own, without the terminal.

[**Download**](https://github.com/ShellySoftware/shelly/releases/latest) · [App](https://github.com/ShellySoftware/shelly) · [SDK](https://github.com/ShellySoftware/shelly-sdk)

<br>

<picture>
	<source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.png">
	<img src="assets/overview-light.png" alt="The Shelly app" width="100%">
</picture>

</div>

<br>

### What Shelly does

- 🖥️ **Installs itself.** Point the app at any Ubuntu or Debian computer — Shelly sets up Docker, ZFS and the core over SSH.
- 🗂️ **Keeps your files.** Disks in a ZFS pool, restore points every hour, encrypted cloud copies and previews of almost any file.
- 🧩 **Runs your apps.** Small projects in TypeScript or Python with a page, an API, jobs and a database — isolated, unprivileged and limited to the permissions you allow.
- 💻 **Comes with an editor.** TypeScript checks, Ruff for Python, a project map, Git, a terminal and one-click deploy, right in the app.
- 🔒 **Updates safely.** The app and the server core are released separately and every update is signed.

### Repositories

| | |
| --- | --- |
| [**shelly**](https://github.com/ShellySoftware/shelly) | The desktop app for Windows, macOS and Linux — Tauri, React, TypeScript. Releases of the app and the server core live here. |
| [**shelly-sdk**](https://github.com/ShellySoftware/shelly-sdk) | The SDK for projects that run on Shelly, in TypeScript (`@shelly/sdk`) and Python (`shelly`) — HTTP routes, SQLite, jobs, settings, files, devices and live updates. |

<sub>The app and the SDK are MIT-licensed. The server core ships as signed builds under the Shelly Core License, free to use on your own computers.</sub>