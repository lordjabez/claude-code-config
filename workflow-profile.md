# Workflow Profile

Reference document describing hardware, software, and workflow patterns.
Useful context for any project.

## Hardware

- **Keyboard**: Logitech MX Mechanical Mini (standard F-row: media, volume,
  brightness, DND, mic mute, screenshot, emoji, dictation)
- **Mouse**: Logitech MX Master 4 (haptic feedback, Actions Ring)
- **Keypad/Dial**: Logitech MX Creative Console (9-key LCD keypad + dialpad,
  configured via Logi Options+)
- **Display**: Single 49" ultrawide monitor, laptop closed
- **All Logi devices managed through Logi Options+**

## Operating System

- MacOS (primary and only development platform)
- Window management: MacOS Spaces + Mission Control (no third-party tiling app)
- Launcher: Spotlight

## Terminal and Shell

- **Terminal**: iTerm2
- **Shell**: bash
- **Multiplexer**: tmux
- Common terminal patterns: split panes, named tabs, tmux sessions

## Editors

- **Primary**: Sublime Text (not an IDE user, prefers simplicity)
- **Quick edits**: nano in terminal
- **No VS Code, no JetBrains**

## Browser

- Google Chrome (only browser in rotation)
- Heavy Google Workspace user: Gmail, Calendar, Drive, Docs, Sheets, Meet
- Also uses Microsoft Office apps: Word, Excel, PowerPoint

## Communication Tools

Multiple tools depending on customer context (not locked into one ecosystem):

- Zoom
- Microsoft Teams
- Discord
- Google Meet
- Slack
- Apple Messages

## Development Stack

- **Python**: uv, pytest, ruff, FastAPI, full type hints always; execute with
  `uv run`
- **JavaScript**: Node + npm, plain JS (not TypeScript unless project requires)
- **Java**: familiar, not primary
- **Cloud**: AWS first (all services), GCP second, minimal Azure
- **IaC**: Terraform
- **Database**: PostgreSQL by default
- **Containers**: Docker
- **Compute bias**: slight preference for serverless (Lambda, Fargate) but
  right tool for the job
- **Git**: signs all commits (requires interactivity), standard GitHub workflow

## Issues

When working in a GitHub repository, track to-dos and deferred work as GitHub issues,
not in the README or other docs. Reference the issue number in related commits.

## AI Tooling

- **Claude Code**: heavy daily user for both software development and
  non-coding workflows

## Work Profile

- 60/40 code/management split in a typical week
- Public sector domain: defense, elections, labor, workforce development,
  unemployment, wage and hour enforcement
- Engineering management experience: teams up to 30, Amazon Bar Raiser
- Remote worker

## Workflow Patterns

- Switches between coding and meeting contexts frequently
- Multiple MacOS Spaces for context separation on the ultrawide
- MX Creative Console keypad pages organized per-app with auto-switching
  profiles in Logi Options+
