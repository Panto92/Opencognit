<div align="center">

![OpenCognit: The ADE for your coding agents.](docs/img/banner.jpg)

# OpenCognit

**The ADE for your coding agents.**

Run Claude Code, Codex, Gemini CLI, Kimi and Hermes side by side, let one of them orchestrate the others, and have every result checked before it reaches your project. Locally, with the subscriptions you already have.

[![Latest release](https://img.shields.io/github/v/release/OpenCognitOS/opencognit-releases?color=d8b46a&label=release)](https://github.com/OpenCognitOS/opencognit-releases/releases/latest)
[![Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fopencognit.com%2Fstats.json&query=%24.downloads&label=downloads&color=d8b46a)](https://github.com/OpenCognitOS/opencognit-releases/releases)
[![Stars](https://img.shields.io/github/stars/Panto92/Opencognit?color=d8b46a)](https://github.com/Panto92/Opencognit/stargazers)
[![Discord](https://img.shields.io/badge/Discord-join%20us-5865F2?logo=discord&logoColor=white)](https://discord.gg/xASbhwdaS)
[![Website](https://img.shields.io/badge/website-opencognit.com-d8b46a)](https://opencognit.com)

**[⬇ Download for Linux](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-linux-x86_64.AppImage)** · **[⬇ Download for Windows](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-windows-setup.exe)** · [.deb](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-linux-amd64.deb) · [All releases](https://github.com/OpenCognitOS/opencognit-releases/releases) · [Deutsch](README.de.md)

**macOS** (Apple Silicon, beta) — in Terminal: `curl -fsSL https://opencognit.com/install.sh | sh`

⭐ **Like it? [Star OpenCognit on GitHub](https://github.com/Panto92/Opencognit)** — it helps others find it.


</div>

![Grid of agent sessions](docs/img/grid.jpg)

> **This repository used to host the open-source OpenCognit agent platform.** That project is discontinued. Its code stays available under the MIT license in the [`legacy`](../../tree/legacy) branch. OpenCognit continues as the desktop app described here, which is a commercial product and not open source. This repository is now its public home: releases, issues, and discussion.

## What it does

- **Many agents, one place.** Real PTY sessions for each CLI, in a focus view or a grid. Several logins per CLI (work and private) stay separate.
- **An orchestrator that hands out work.** One agent starts others, gives each a numbered task and its own set of files, and is told when they report back. Agents cannot write outside their files, and two open tasks cannot overlap.
- **Guardrails before anything runs.** Every shell command an agent wants to run is checked against your rules: block, ask you, or warn. Commits are scanned for secrets first.
- **See what is happening.** A live graph shows which agent reads or changes which file and warns when two work in the same place.
- **Work that survives.** Sessions resume after a restart, checkpoints let you jump back, scheduled and overnight tasks run in their own worktree and leave a report.
- **Your usage, added up.** Tokens of all CLIs from their local logs, per day, model and project.


## One harness for every agent

![Harness: what flows into every agent, graded A to D](docs/img/harness.jpg)

Every coding CLI brings its own instructions, tools and approvals. OpenCognit puts **one harness** on top: the same `AGENTS.md`, the same MCP servers and the same guardrails for every agent — and a **grade from A to D** that tells you when something is off: an `AGENTS.md` that's too large, references to files that no longer exist, a tool missing in one CLI, outdated decisions in the project memory. One click hands the cleanup to an agent.

## A look inside

![Neurons](docs/img/neurons.webp)

Neurons: every agent is a ring at the folder it works in. Pulses run along the branches in the agent's colour when it reads or changes a file.

![The orchestrator hands out tasks and reports back what is done, what failed and what needs your decision.](docs/img/orchestrator.jpg)

The orchestrator hands out tasks and reports back what is done, what failed and what needs your decision.

![Control room](docs/img/control-room.jpg)

Control room: what needs you right now, running tasks, results and conflicts at a glance.

![Terminal](docs/img/terminal.jpg)

Terminal: your own shell below the agents, in the same project.

![Guardrails](docs/img/guardrails.jpg)

Guardrails: a push waits for your approval — or is decided right away in autonomous mode.

![Usage](docs/img/usage.jpg)

Usage: tokens of every CLI from their local logs, with the API value.

![Preview](docs/img/preview.jpg)

Live preview: the result right next to your agents.

![Atlas](docs/img/atlas.jpg)

Atlas: the project as a brain map, one lobe per area. You see which agent works where and which areas changed today.

![Code graph](docs/img/code-graph.jpg)

Code graph: functions, calls and imports as a map, built locally with the open-source [Graphify](https://github.com/Graphify-Labs/graphify). Agents ask it what depends on a function before they change it, and every change shows who still uses it.

![Styles](docs/img/styles.jpg)

Three looks: OpenCognit, Graphit and Light.

## Privacy

OpenCognit runs on your machine and uses the subscriptions you already have with each CLI vendor. It has no server of ours in the loop and sends no telemetry. The event log stays in a local database; full terminal output is never stored in it. The app itself only goes online for a short, documented list of things: the update check, a package-name lookup on npm/PyPI before an agent installs something, and features you switch on yourself. The [full list](https://opencognit.com/docs/en/security) says when, where and what, so you can check it with a firewall such as OpenSnitch or Portmaster.

## Price

- **Free:** up to 4 sessions at the same time.
- **Full version:** 69 € once, including 12 months of updates. The licence is checked offline.

## Install

Download the installer for your system from the [latest release](https://github.com/OpenCognitOS/opencognit-releases/releases/latest):

| System | File |
|---|---|
| Linux | `OpenCognit-linux-x86_64.AppImage` or `OpenCognit-linux-amd64.deb` |
| Windows | `OpenCognit-windows-setup.exe` |
| macOS (Apple Silicon, beta) | in Terminal: `curl -fsSL https://opencognit.com/install.sh \| sh` |

You need at least one of the supported CLIs installed and logged in. The setup assistant finds them on first start.

## Questions and problems

- **Something broken?** [Open an issue](../../issues/new/choose).
- **An idea or a question?** Use [Discussions](../../discussions) or join the [Discord](https://discord.gg/xASbhwdaS).

## Licence

OpenCognit Desktop is proprietary software, © OpenCognit. The former open-source project in the `legacy` branch remains under the MIT license.
