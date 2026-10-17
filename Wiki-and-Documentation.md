[![Animus Found](https://img.shields.io/badge/Animus%20Found-animusfound.com-1A237E?style=for-the-badge)](https://animusfound.com)
![Linux](https://img.shields.io/badge/Platform-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Wine](https://img.shields.io/badge/Wine-Staging%2011.16-800000?style=for-the-badge)
![Documentation](https://img.shields.io/badge/Documentation-Wiki-0078D4?style=for-the-badge)

> **Our try to make Open Source part of our Daily Office Time.**

Welcome to the **FL Studio 2026 on Linux Wiki** — the central documentation hub for our projects, tools, scripts, configuration, troubleshooting, and development workflows.

Our goal is to make open-source technology a practical part of everyday work. This Wiki documents what we build, how it works, how to use it, and what we learn along the way.

Whether you want to get started, understand a particular script, troubleshoot an issue, or contribute improvements, this page is your starting point.

---

## Navigation

| Section | Description |
|---|---|
| [Getting Started](#getting-started) | Understand the project and prepare your environment |
| [Project Overview](#project-overview) | Learn about the goals, scope, and project structure |
| [Scripts and Tools](#scripts-and-tools) | Explore scripts stored in `./bin/` |
| [FL Studio on Linux](#fl-studio-on-linux) | Wine configuration, plugin compatibility, graphics, and audio |
| [Configuration](#configuration) | Environment variables, settings, and runtime behavior |
| [Troubleshooting](#troubleshooting) | Diagnose problems and collect useful logs |
| [Development](#development) | Work on the repository and validate changes |
| [Contributing](#contributing) | Report issues and contribute improvements |
| [Reference](#reference) | External documentation and technical resources |

## Getting Started

New to this repository? Start here.

- [Project Overview](Project-Overview) — purpose, scope, and project principles.
- [Installation](Installation) — prerequisites and initial setup.
- [Quick Start](Quick-Start) — the shortest path to a working setup.
- [Configuration](Configuration) — understand available options.
- [Troubleshooting](Troubleshooting) — investigate common problems.

> Documentation should distinguish verified behavior from experimental features, planned work, and known limitations.

## Project Overview

Animus Found is our ongoing effort to integrate open-source software, Linux, automation, and community-driven development into everyday work.

Our projects prioritize practical solutions, transparent limitations, maintainable code, and reproducible troubleshooting.

- **Open source first:** Prefer transparent and maintainable solutions.
- **Practical engineering:** Focus on real workflows and actual problems.
- **Documented behavior:** Explain configuration, dependencies, and limitations.
- **Controlled experimentation:** Distinguish experimental changes from stable defaults.
- **Shared knowledge:** Make useful findings accessible to others.

Learn more: [animusfound.com](https://animusfound.com)

## Scripts and Tools

All repository scripts and executable helper scripts are collected in:

`./bin/`

This directory is the starting point for understanding the repository's command-line tooling.

### Script Documentation

Each script should have its own documentation entry describing its actual behavior.

| Topic | What to document |
|---|---|
| Purpose | What the script does and which problem it solves |
| Usage | Invocation syntax and supported arguments |
| Requirements | Required commands, packages, permissions, and environment |
| Configuration | Environment variables, defaults, and configuration files |
| Effects | Files created, files modified, processes started, or system settings changed |
| Safety | Root requirements, destructive actions, external downloads, and rollback options |
| Examples | Tested commands and representative use cases |
| Troubleshooting | Common failures, diagnostic output, and recovery steps |

**Safety note:** Inspect unfamiliar scripts and their side effects before running them with elevated privileges.

Suggested documentation pages:

- [Scripts Index](Scripts-Index) — inventory of scripts in `./bin/`.
- [Script Development](Script-Development) — conventions for creating and maintaining scripts.
- [Safety and Permissions](Safety-and-Permissions) — privilege handling and side-effect management.

The script index should reflect the actual contents of `./bin/`. Document individual scripts only after inspecting their implementation.

## FL Studio on Linux

This repository includes a custom launcher for running **FL Studio 2026 on Linux with Wine Staging 11.16 (64-bit)**.

The launcher aims to provide a configurable environment for Windows-based plugins, FL Cloud components, graphics compatibility, audio performance, and session diagnostics.

### Topics

- [FL Studio Launcher](FL-Studio-Launcher) — launcher architecture and startup behavior.
- [Wine Configuration](Wine-Configuration) — Wine prefix, runner selection, and compatibility settings.
- [Graphics and Plugin GUIs](Graphics-and-Plugin-GUIs) — DXVK, WineD3D, rendering, scaling, and window behavior.
- [Audio and Performance](Audio-and-Performance) — audio configuration, latency, and performance helpers.
- [Plugin Compatibility](Plugin-Compatibility) — plugin-specific issues and verified workarounds.
- [Diagnostics and Logs](Diagnostics-and-Logs) — session logs, verbose logging, and diagnostic archives.
- [Known Issues](Known-Issues) — observed problems, findings, and investigation status.

### Known Issues

| Issue | Documentation |
|---|---|
| FL Cloud login freezes | [Known Issues](Known-Issues) |
| FL Sounds behaves erratically | [Known Issues](Known-Issues) |
| Wine prefix crashes under heavy load | [Troubleshooting](Troubleshooting) |
| Nexus 5 crashes with large libraries | [Plugin Compatibility](Plugin-Compatibility) |
| Xfer plugin GUI or window problems | [Graphics and Plugin GUIs](Graphics-and-Plugin-GUIs) |

These are observed issues in the current setup, not confirmed universal defects or established root causes.

## Configuration

Configuration documentation should explain the relationship between launcher defaults, optional environment variables, system-level settings, and plugin-specific workarounds.

- [Configuration Reference](Configuration)
- [Environment Variables](Environment-Variables)
- [Wine Prefix Management](Wine-Prefix-Management)
- [Graphics Configuration](Graphics-Configuration)
- [Audio Configuration](Audio-Configuration)
- [Logging Configuration](Logging-Configuration)

For every option, document its default value, accepted values, effect, dependencies, and whether it changes system state.

Only list options that are actually implemented in the current scripts. Planned or experimental options must be labeled accordingly.

## Troubleshooting

Use a reproducible diagnostic process instead of applying unrelated fixes.

1. Describe the issue and the steps required to reproduce it.
2. Record the operating system, kernel, desktop session, Wine version, and affected application or plugin.
3. Inspect relevant logs and environment settings.
4. Change one variable at a time.
5. Retest the original scenario.
6. Record the result and remaining limitations.

Related pages:

- [Troubleshooting Guide](Troubleshooting)
- [Diagnostics and Logs](Diagnostics-and-Logs)
- [Known Issues](Known-Issues)
- [Recovery and Rollback](Recovery-and-Rollback)
- [Reporting a Bug](Reporting-a-Bug)

Never assume that a symptom identifies its root cause. Back up important data and the Wine prefix before performing major compatibility changes.

## Development

This section covers the maintenance and evolution of the repository itself.

- [Development Setup](Development-Setup)
- [Repository Structure](Repository-Structure)
- [Script Development](Script-Development)
- [Testing and Validation](Testing-and-Validation)
- [Code Quality](Code-Quality)
- [Security and Dependencies](Security-and-Dependencies)
- [Release Process](Release-Process)

Development documentation should describe the actual toolchain and workflows used by the repository. Do not document hypothetical CI pipelines, tests, or release automation as existing functionality.

## Contributing

Contributions can include bug reports, tested fixes, improved documentation, compatibility findings, and new tools.

Before submitting a change:

- Inspect the existing implementation and follow its conventions.
- Keep changes focused and explain why they are needed.
- Avoid enabling experimental behavior by default without a clear reason.
- Validate changes with relevant tests or reproducible manual checks.
- Document new configuration options and their side effects.
- Never include credentials, personal data, or unreviewed diagnostic archives.

See [Contributing Guide](Contributing) and [Reporting a Bug](Reporting-a-Bug).

## Reference

Useful upstream projects and technical documentation:

- [Animus Found](https://animusfound.com)
- [Wine](https://gitlab.winehq.org/wine/wine)
- [Kron4ek Wine Builds](https://github.com/Kron4ek/Wine-Builds)
- [yabridge](https://github.com/robbert-vdh/yabridge)
- [Bottles](https://usebottles.com/)
- [DAW-GE-Proton](https://github.com/KitsuneDev/daw-proton-ge)
- [FL Studio on Linux — Torbuntu](https://github.com/Torbuntu/fl-studio-linux-setup)
- [KDE Plasma Wayland](https://community.kde.org/Plasma/Wayland)
- [Wayland / XWayland Documentation](https://wayland.freedesktop.org/docs/book/Xwayland.html)

## Documentation Principles

- **Accuracy over assumptions:** Document what the code actually does.
- **Clear status:** Distinguish stable behavior, experiments, planned work, and unresolved issues.
- **Safe by default:** Explain elevated privileges and system-wide changes.
- **Reproducibility:** Include exact commands and conditions when describing a fix.
- **Maintainability:** Link related pages instead of duplicating long explanations.
- **Accessibility:** Use descriptive headings, meaningful links, readable tables, and clear language.

---

**Animus Found** — [animusfound.com](https://animusfound.com)

*Our try to make Open Source part of our Daily Office Time.*