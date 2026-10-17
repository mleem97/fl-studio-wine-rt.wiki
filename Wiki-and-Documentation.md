<html><head></head><body><h1><span></span></h1><p><br><br><br><br></p><blockquote><p><strong><span>Our try to make Open Source part of our Daily Office Time.</span></strong></p></blockquote><p><span>Welcome to the </span><strong><span>Animus Found Wiki</span></strong><span> — the central documentation hub for our projects, tools, scripts, configuration, troubleshooting, and development workflows.</span></p><p><span>Our goal is to make open-source technology a practical part of everyday work. This Wiki documents what we build, how it works, how to use it, and what we learn along the way.</span></p><p><span>Whether you want to get started, understand a particular script, troubleshoot an issue, or contribute improvements, this page is your starting point.</span></p><div><hr></div><h2><span>Navigation</span></h2>
Section | Description
-- | --
Getting Started | Understand the project and prepare your environment
Project Overview | Learn about the goals, scope, and structure
Scripts and Tools | Explore the scripts stored in ./bin/
FL Studio on Linux | Wine configuration, plugin compatibility, graphics, and audio
Configuration | Environment variables, settings, and runtime behavior
Troubleshooting | Diagnose problems and collect useful logs
Development | Work on the repository and validate changes
Contributing | Report issues, improve documentation, and contribute code
Reference | External documentation and technical resources

<p><span>These are observed issues in the current setup, not confirmed universal defects or established root causes.</span></p><h2><span>Configuration</span></h2><p><span>Configuration documentation should explain the relationship between the launcher's defaults, optional environment variables, system-level settings, and plugin-specific workarounds.</span></p><ul><li><p><a href="https://chatgpt.com/c/Configuration"><span>Configuration Reference</span></a></p></li><li><p><a href="https://chatgpt.com/c/Environment-Variables"><span>Environment Variables</span></a></p></li><li><p><a href="https://chatgpt.com/c/Wine-Prefix-Management"><span>Wine Prefix Management</span></a></p></li><li><p><a href="https://chatgpt.com/c/Graphics-Configuration"><span>Graphics Configuration</span></a></p></li><li><p><a href="https://chatgpt.com/c/Audio-Configuration"><span>Audio Configuration</span></a></p></li><li><p><a href="https://chatgpt.com/c/Logging-Configuration"><span>Logging Configuration</span></a></p></li></ul><p><span>For every option, document its default value, accepted values, effect, dependencies, and whether it changes system state.</span></p><p><span>Only list options that are actually implemented in the current scripts. Planned or experimental options must be labeled accordingly.</span></p><h2><span>Troubleshooting</span></h2><p><span>Use a reproducible diagnostic process rather than applying unrelated fixes.</span></p><ol start="1"><li><p><span>Describe the issue and the steps required to reproduce it.</span></p></li><li><p><span>Record the operating system, kernel, desktop session, Wine version, and affected application or plugin.</span></p></li><li><p><span>Inspect relevant logs and environment settings.</span></p></li><li><p><span>Change one variable at a time.</span></p></li><li><p><span>Retest the original scenario.</span></p></li><li><p><span>Record the result and any remaining limitations.</span></p></li></ol><p><span>Related pages:</span></p><ul><li><p><a href="https://chatgpt.com/c/Troubleshooting"><span>Troubleshooting Guide</span></a></p></li><li><p><a href="https://chatgpt.com/c/Diagnostics-and-Logs"><span>Diagnostics and Logs</span></a></p></li><li><p><a href="https://chatgpt.com/c/Known-Issues"><span>Known Issues</span></a></p></li><li><p><a href="https://chatgpt.com/c/Recovery-and-Rollback"><span>Recovery and Rollback</span></a></p></li><li><p><a href="https://chatgpt.com/c/Reporting-a-Bug"><span>Reporting a Bug</span></a></p></li></ul><p><span>Never assume that a symptom identifies its root cause. Back up important data and the Wine prefix before performing major compatibility changes.</span></p><h2><span>Development</span></h2><p><span>This section covers the maintenance and evolution of the repository itself.</span></p><ul><li><p><a href="https://chatgpt.com/c/Development-Setup"><span>Development Setup</span></a></p></li><li><p><a href="https://chatgpt.com/c/Repository-Structure"><span>Repository Structure</span></a></p></li><li><p><a href="https://chatgpt.com/c/Script-Development"><span>Script Development</span></a></p></li><li><p><a href="https://chatgpt.com/c/Testing-and-Validation"><span>Testing and Validation</span></a></p></li><li><p><a href="https://chatgpt.com/c/Code-Quality"><span>Code Quality</span></a></p></li><li><p><a href="https://chatgpt.com/c/Security-and-Dependencies"><span>Security and Dependencies</span></a></p></li><li><p><a href="https://chatgpt.com/c/Release-Process"><span>Release Process</span></a></p></li></ul><p><span>Development documentation should describe the actual toolchain and workflows used by the repository. Do not document hypothetical CI pipelines, tests, or release automation as though they already exist.</span></p><h2><span>Contributing</span></h2><p><span>Contributions can include bug reports, tested fixes, improved documentation, compatibility findings, and new tools.</span></p><p><span>Before submitting a change:</span></p><ul><li><p><span>Inspect the existing implementation and follow its conventions.</span></p></li><li><p><span>Keep changes focused and explain why they are needed.</span></p></li><li><p><span>Avoid enabling experimental behavior by default without a clear reason.</span></p></li><li><p><span>Validate changes with relevant tests or reproducible manual checks.</span></p></li><li><p><span>Document new configuration options and their side effects.</span></p></li><li><p><span>Never include credentials, personal data, or unreviewed diagnostic archives.</span></p></li></ul><p><span>See </span><a href="https://chatgpt.com/c/Contributing"><span>Contributing Guide</span></a><span> and </span><a href="https://chatgpt.com/c/Reporting-a-Bug"><span>Reporting a Bug</span></a><span>.</span></p><h2><span>Reference</span></h2><p><span>Useful upstream projects and technical documentation:</span></p><ul><li><p><a href="https://animusfound.com/"><span>Animus Found</span></a></p></li><li><p><a href="https://gitlab.winehq.org/wine/wine"><span>Wine</span></a></p></li><li><p><a href="https://github.com/Kron4ek/Wine-Builds"><span>Kron4ek Wine Builds</span></a></p></li><li><p><a href="https://github.com/robbert-vdh/yabridge"><span>yabridge</span></a></p></li><li><p><a href="https://usebottles.com/"><span>Bottles</span></a></p></li><li><p><a href="https://github.com/KitsuneDev/daw-proton-ge"><span>DAW-GE-Proton</span></a></p></li><li><p><a href="https://github.com/Torbuntu/fl-studio-linux-setup"><span>FL Studio on Linux — Torbuntu</span></a></p></li><li><p><a href="https://community.kde.org/Plasma/Wayland"><span>KDE Plasma Wayland</span></a></p></li><li><p><a href="https://wayland.freedesktop.org/docs/book/Xwayland.html"><span>Wayland Documentation</span></a></p></li></ul><h2><span>Documentation Principles</span></h2><ul><li><p><strong><span>Accuracy over assumptions:</span></strong><span> document what the code actually does.</span></p></li><li><p><strong><span>Clear status:</span></strong><span> distinguish stable behavior, experiments, planned work, and unresolved issues.</span></p></li><li><p><strong><span>Safe by default:</span></strong><span> explain elevated privileges and system-wide changes.</span></p></li><li><p><strong><span>Reproducibility:</span></strong><span> include exact commands and conditions when describing a fix.</span></p></li><li><p><strong><span>Maintainability:</span></strong><span> link related pages rather than duplicating long explanations.</span></p></li><li><p><strong><span>Accessibility:</span></strong><span> use descriptive headings, meaningful links, readable tables, and clear language.</span></p></li></ul><div><hr></div><p><strong><span>Animus Found</span></strong><span> — </span><a href="https://animusfound.com/"><span>animusfound.com</span></a></p><p><em><span>Our try to make Open Source part of our Daily Office Time.</span></em></p></body></html># Animus Found Wiki

[![Animus Found](https://img.shields.io/badge/Animus%20Found-animusfound.com-1A237E?style=for-the-badge)](https://animusfound.com)
![Linux](https://img.shields.io/badge/Platform-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Wine](https://img.shields.io/badge/Wine-Staging-800000?style=for-the-badge)
![Documentation](https://img.shields.io/badge/Documentation-Wiki-0078D4?style=for-the-badge)

> **Our try to make Open Source part of our Daily Office Time.**

Welcome to the **Animus Found Wiki** — the central documentation hub for our projects, tools, scripts, configuration, troubleshooting, and development workflows.

Our goal is to make open-source technology a practical part of everyday work. This Wiki documents what we build, how it works, how to use it, and what we learn along the way.

Whether you want to get started, understand a particular script, troubleshoot an issue, or contribute improvements, this page is your starting point.

---

## Navigation

| Section | Description |
|---|---|
| [[Getting Started](https://chatgpt.com/c/6ad12e8f-f99c-83ed-adf5-8c4dbe6ff277#getting-started)](#getting-started) | Understand the project and prepare your environment |
| [[Project Overview](https://chatgpt.com/c/6ad12e8f-f99c-83ed-adf5-8c4dbe6ff277#project-overview)](#project-overview) | Learn about the goals, scope, and structure |
| [[Scripts and Tools](https://chatgpt.com/c/6ad12e8f-f99c-83ed-adf5-8c4dbe6ff277#scripts-and-tools)](#scripts-and-tools) | Explore the scripts stored in `./bin/` |
| [[FL Studio on Linux](https://chatgpt.com/c/6ad12e8f-f99c-83ed-adf5-8c4dbe6ff277#fl-studio-on-linux)](#fl-studio-on-linux) | Wine configuration, plugin compatibility, graphics, and audio |
| [[Configuration](https://chatgpt.com/c/6ad12e8f-f99c-83ed-adf5-8c4dbe6ff277#configuration)](#configuration) | Environment variables, settings, and runtime behavior |
| [[Troubleshooting](https://chatgpt.com/c/6ad12e8f-f99c-83ed-adf5-8c4dbe6ff277#troubleshooting)](#troubleshooting) | Diagnose problems and collect useful logs |
| [[Development](https://chatgpt.com/c/6ad12e8f-f99c-83ed-adf5-8c4dbe6ff277#development)](#development) | Work on the repository and validate changes |
| [[Contributing](https://chatgpt.com/c/6ad12e8f-f99c-83ed-adf5-8c4dbe6ff277#contributing)](#contributing) | Report issues, improve documentation, and contribute code |
| [[Reference](https://chatgpt.com/c/6ad12e8f-f99c-83ed-adf5-8c4dbe6ff277#reference)](#reference) | External documentation and technical resources |

## Getting Started

New to this repository? Start here.

- **[[Project Overview](https://chatgpt.com/c/Project-Overview)](Project-Overview)** — purpose, scope, and project principles.
- **[[Installation](https://chatgpt.com/c/Installation)](Installation)** — prerequisites and initial setup.
- **[[Quick Start](https://chatgpt.com/c/Quick-Start)](Quick-Start)** — the shortest path to a working setup.
- **[[Configuration](https://chatgpt.com/c/Configuration)](Configuration)** — understand the available options.
- **[[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](Troubleshooting)** — find solutions to common problems.

> Documentation pages should distinguish verified behavior from experimental features, planned work, and known limitations.

## Project Overview

Animus Found is our ongoing effort to integrate open-source software, Linux, automation, and community-driven development into everyday work.

Our projects prioritize practical solutions, transparent limitations, maintainable code, and reproducible troubleshooting.

- **Open source first:** prefer transparent and maintainable solutions.
- **Practical engineering:** focus on real workflows and actual problems.
- **Documented behavior:** explain configuration, dependencies, and limitations.
- **Controlled experimentation:** keep experimental changes distinguishable from stable defaults.
- **Shared knowledge:** make useful findings accessible to others.

Learn more: [[Animus Found](https://animusfound.com/)](https://animusfound.com)

## Scripts and Tools

All repository shell scripts and executable helper scripts are collected in:

`./bin/*`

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

**Important:** Do not execute an unfamiliar script with elevated privileges simply to discover what it does. Inspect its contents and side effects first.

Suggested documentation structure:

- [[Scripts Index](https://chatgpt.com/c/Scripts-Index)](Scripts-Index) — inventory of scripts in `./bin/`.
- [[Script Development](https://chatgpt.com/c/Script-Development)](Script-Development) — conventions for creating and maintaining scripts.
- [[Safety and Permissions](https://chatgpt.com/c/Safety-and-Permissions)](Safety-and-Permissions) — privilege handling and side-effect management.

The script index should be generated or maintained against the actual contents of `./bin/`. Individual pages should only be created after the corresponding scripts have been inspected.

## FL Studio on Linux

This repository includes a custom launcher for running **FL Studio 2026 on Linux with Wine Staging 11.16 (64-bit)**.

The launcher aims to provide a configurable environment for Windows-based plugins, FL Cloud components, graphics compatibility, audio performance, and session diagnostics.

### Topics

- [[FL Studio Launcher](https://chatgpt.com/c/FL-Studio-Launcher)](FL-Studio-Launcher) — launcher architecture, startup flow, and supported behavior.
- [[Wine Configuration](https://chatgpt.com/c/Wine-Configuration)](Wine-Configuration) — Wine prefix, runner selection, and compatibility settings.
- [[Graphics and Plugin GUIs](https://chatgpt.com/c/Graphics-and-Plugin-GUIs)](Graphics-and-Plugin-GUIs) — DXVK, WineD3D, rendering, scaling, and window behavior.
- [[Audio and Performance](https://chatgpt.com/c/Audio-and-Performance)](Audio-and-Performance) — host audio configuration, latency, and optional performance helpers.
- [[Plugin Compatibility](https://chatgpt.com/c/Plugin-Compatibility)](Plugin-Compatibility) — plugin-specific issues and verified workarounds.
- [[Diagnostics and Logs](https://chatgpt.com/c/Diagnostics-and-Logs)](Diagnostics-and-Logs) — session logs, verbose logging, and diagnostic archives.
- [[Known Issues](https://chatgpt.com/c/Known-Issues)](Known-Issues) — observed problems, current findings, and investigation status.

### Known Issues

| Issue | Documentation |
|---|---|
| FL Cloud login freezes | [[Known Issues](https://chatgpt.com/c/Known-Issues)](Known-Issues) |
| FL Sounds behaves erratically | [[Known Issues](https://chatgpt.com/c/Known-Issues)](Known-Issues) |
| Wine prefix crashes under heavy load | [[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](Troubleshooting) |
| Nexus 5 crashes with large libraries | [[Plugin Compatibility](https://chatgpt.com/c/Plugin-Compatibility)](Plugin-Compatibility) |
| Xfer plugin GUI or window problems | [[Graphics and Plugin GUIs](https://chatgpt.com/c/Graphics-and-Plugin-GUIs)](Graphics-and-Plugin-GUIs) |

These are observed issues in the current setup, not confirmed universal defects or established root causes.

## Configuration

Configuration documentation should explain the relationship between the launcher's defaults, optional environment variables, system-level settings, and plugin-specific workarounds.

- [[Configuration Reference](https://chatgpt.com/c/Configuration)](Configuration)
- [[Environment Variables](https://chatgpt.com/c/Environment-Variables)](Environment-Variables)
- [[Wine Prefix Management](https://chatgpt.com/c/Wine-Prefix-Management)](Wine-Prefix-Management)
- [[Graphics Configuration](https://chatgpt.com/c/Graphics-Configuration)](Graphics-Configuration)
- [[Audio Configuration](https://chatgpt.com/c/Audio-Configuration)](Audio-Configuration)
- [[Logging Configuration](https://chatgpt.com/c/Logging-Configuration)](Logging-Configuration)

For every option, document its default value, accepted values, effect, dependencies, and whether it changes system state.

Only list options that are actually implemented in the current scripts. Planned or experimental options must be labeled accordingly.

## Troubleshooting

Use a reproducible diagnostic process rather than applying unrelated fixes.

1. Describe the issue and the steps required to reproduce it.
2. Record the operating system, kernel, desktop session, Wine version, and affected application or plugin.
3. Inspect relevant logs and environment settings.
4. Change one variable at a time.
5. Retest the original scenario.
6. Record the result and any remaining limitations.

Related pages:

- [[Troubleshooting Guide](https://chatgpt.com/c/Troubleshooting)](Troubleshooting)
- [[Diagnostics and Logs](https://chatgpt.com/c/Diagnostics-and-Logs)](Diagnostics-and-Logs)
- [[Known Issues](https://chatgpt.com/c/Known-Issues)](Known-Issues)
- [[Recovery and Rollback](https://chatgpt.com/c/Recovery-and-Rollback)](Recovery-and-Rollback)
- [[Reporting a Bug](https://chatgpt.com/c/Reporting-a-Bug)](Reporting-a-Bug)

Never assume that a symptom identifies its root cause. Back up important data and the Wine prefix before performing major compatibility changes.

## Development

This section covers the maintenance and evolution of the repository itself.

- [[Development Setup](https://chatgpt.com/c/Development-Setup)](Development-Setup)
- [[Repository Structure](https://chatgpt.com/c/Repository-Structure)](Repository-Structure)
- [[Script Development](https://chatgpt.com/c/Script-Development)](Script-Development)
- [[Testing and Validation](https://chatgpt.com/c/Testing-and-Validation)](Testing-and-Validation)
- [[Code Quality](https://chatgpt.com/c/Code-Quality)](Code-Quality)
- [[Security and Dependencies](https://chatgpt.com/c/Security-and-Dependencies)](Security-and-Dependencies)
- [[Release Process](https://chatgpt.com/c/Release-Process)](Release-Process)

Development documentation should describe the actual toolchain and workflows used by the repository. Do not document hypothetical CI pipelines, tests, or release automation as though they already exist.

## Contributing

Contributions can include bug reports, tested fixes, improved documentation, compatibility findings, and new tools.

Before submitting a change:

- Inspect the existing implementation and follow its conventions.
- Keep changes focused and explain why they are needed.
- Avoid enabling experimental behavior by default without a clear reason.
- Validate changes with relevant tests or reproducible manual checks.
- Document new configuration options and their side effects.
- Never include credentials, personal data, or unreviewed diagnostic archives.

See [[Contributing Guide](https://chatgpt.com/c/Contributing)](Contributing) and [[Reporting a Bug](https://chatgpt.com/c/Reporting-a-Bug)](Reporting-a-Bug).

## Reference

Useful upstream projects and technical documentation:

- [[Animus Found](https://animusfound.com/)](https://animusfound.com)
- [[Wine](https://gitlab.winehq.org/wine/wine)](https://gitlab.winehq.org/wine/wine)
- [[Kron4ek Wine Builds](https://github.com/Kron4ek/Wine-Builds)](https://github.com/Kron4ek/Wine-Builds)
- [[yabridge](https://github.com/robbert-vdh/yabridge)](https://github.com/robbert-vdh/yabridge)
- [[Bottles](https://usebottles.com/)](https://usebottles.com/)
- [[DAW-GE-Proton](https://github.com/KitsuneDev/daw-proton-ge)](https://github.com/KitsuneDev/daw-proton-ge)
- [[FL Studio on Linux — Torbuntu](https://github.com/Torbuntu/fl-studio-linux-setup)](https://github.com/Torbuntu/fl-studio-linux-setup)
- [[KDE Plasma Wayland](https://community.kde.org/Plasma/Wayland)](https://community.kde.org/Plasma/Wayland)
- [[Wayland Documentation](https://wayland.freedesktop.org/docs/book/Xwayland.html)](https://wayland.freedesktop.org/docs/book/Xwayland.html)

## Documentation Principles

- **Accuracy over assumptions:** document what the code actually does.
- **Clear status:** distinguish stable behavior, experiments, planned work, and unresolved issues.
- **Safe by default:** explain elevated privileges and system-wide changes.
- **Reproducibility:** include exact commands and conditions when describing a fix.
- **Maintainability:** link related pages rather than duplicating long explanations.
- **Accessibility:** use descriptive headings, meaningful links, readable tables, and clear language.

---

**Animus Found** — [[animusfound.com](https://animusfound.com/)](https://animusfound.com)

*Our try to make Open Source part of our Daily Office Time.*