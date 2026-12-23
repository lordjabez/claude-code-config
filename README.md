# Claude Code Settings

A set of Claude Code global configuration files that shape how Claude behaves,
writes, and operates across all projects. Designed to be opinionated but
adaptable: fork it, swap in your own details, and you have a solid baseline.

## What's Included

### CLAUDE.md (Global Instructions)

The main instruction file that Claude loads for every session. It covers:

- **Personal context**: Background and professional identity so Claude can
  tailor its responses appropriately
- **Working style**: Preferences for simplicity over frameworks, minimal
  explanations for known topics, no over-engineering, and delegating to
  subagents with the smallest sufficient model
- **Engineering discipline**: Rules for capturing lessons in memory, verifying
  work like a staff engineer would, and fixing bugs without hand-holding
- **Dates and times**: Check the clock instead of assuming
- **Documentation**: Keep docs current after every change of substance
- **Security policy**: Hard rules against leaking sensitive information into
  repos or remote servers, with instructions to refuse even if asked
- **Temporary file hygiene**: Clean up temporary files created during a session

### settings.json (Settings and Hooks)

Runtime configuration including:

- **Hooks**:
  - `PostToolUse` on `Edit|MultiEdit|Write`: Runs `markdownlint-cli` against
    the file that was just touched, but only if it's Markdown and inside the
    current project directory, enforcing the formatting rules from `rules/markdown.md`
    without scanning the rest of the repo (e.g. `node_modules`) or choking on
    out-of-repo paths like memory files under `~/.claude/projects/`
  - `PreToolUse` on `Bash`: Blocks `sed -i ''`, the BSD form that breaks with
    GNU sed, and tells Claude the right syntax. Remove this one if your `sed`
    is the stock macOS version
- **Permissions**: Pre-approved commands for common tools (git, npm, uv,
  python, docker, terraform, gh, and others) so Claude doesn't prompt
  repeatedly for routine operations
- **Spinner verbs**: 60 custom loading messages drawn from Lord of the Rings,
  Star Trek, Star Wars, and Marvel (replaces the defaults entirely)
- **Status line**: Points to `status.py` for a custom terminal status bar
- **Environment**: Enables experimental agent teams

### status.py (Custom Status Line)

A Python script that reads Claude's session JSON from stdin and renders a
single-line status bar with:

- Model name and a color-coded context window usage bar (green/yellow/red)
- Running cost in USD and elapsed session time
- Current directory as a clickable hyperlink to the GitHub remote (when available)
- Current git branch

### workflow-profile.md (Workspace Context)

Reference document describing hardware (Logitech peripherals, ultrawide
monitor), software (iTerm2, bash, tmux, Sublime Text, Chrome), development
stack, AI tooling (including a custom Chief of Staff CLI), and daily workflow
patterns. Gives Claude useful context about the working environment.

### Skills (Separate Repository)

Authored skills live in [lordjabez/claude-skills](https://github.com/lordjabez/claude-skills),
published as a plugin marketplace so each one is individually installable:

```bash
/plugin marketplace add lordjabez/claude-skills
/plugin install write-as-jud@claude-skills
```

They are not part of this repo, and neither is `~/.claude/skills`: third-party
skill installers write into that directory, and nothing they drop there should
end up committed to a repo of your own.

### rules/ (Path-Scoped Instructions)

Instruction fragments symlinked individually into `~/.claude/rules`. Files
without a `paths` frontmatter key load globally (tooling and command line
syntax, testing, anti-patterns, and domain background); `markdown.md` scopes itself to
`**/*.md` so its formatting rules only apply when Markdown is being written.

### .claude.json (MCP Server Definitions)

Configures ten MCP servers:

- **Playwright**: Browser automation and testing
- **Simple Timeserver**: Time and date utilities
- **AWS Docs**: AWS documentation search and retrieval
- **AWS Core**: AWS API calls and command suggestions
- **GitHub**: GitHub API via Copilot MCP endpoint
- **Terraform**: HashiCorp Terraform MCP server (runs in Docker)
- **Google Cloud**: gcloud CLI integration
- **Google Dev Knowledge**: Google developer documentation
- **Microsoft Learn**: Microsoft/Azure documentation
- **Azure**: Azure CLI and service management

## Pre-requisites

- Python 3
- jq (for the hooks)
- markdownlint-cli installed globally (`npm install -g markdownlint-cli`)
- npx (for some MCP servers)
- Docker (for the Terraform MCP server)
- uvx (for AWS MCP servers)

## Installation

Symlink the configuration files into the global location:

```bash
ln -s -t "$HOME/.claude" "$PWD/CLAUDE.md" "$PWD/settings.json" "$PWD/status.py" \
    "$PWD/workflow-profile.md" "$PWD/.claude.json"
mkdir -p "$HOME/.claude/rules"
ln -s -t "$HOME/.claude/rules" "$PWD"/rules/*.md
```

CLAUDE.md references the workflow profile by relative path, so the two need to
be linked into the same directory.

`settings.json` must stay a symlink, not a copy — if `~/.claude/settings.json`
ever becomes a plain file (e.g. from a tool that writes it directly instead of
following the symlink), edits here stop propagating and the two silently
drift apart.

To use this config as your own, you'll need to update:

- The personal overview in `CLAUDE.md`, plus `rules/domains.md` and `rules/tooling.md`
- `workflow-profile.md` with your own details
- The absolute path in `settings.json` for the status line command
- API tokens and profile names in `.claude.json` (AWS profile, GitHub token, Google API key)

## License

MIT

## References

- [Claude Code settings](https://code.claude.com/docs/en/settings)
- [Hooks](https://code.claude.com/docs/en/hooks)
- [Customize your status line](https://code.claude.com/docs/en/statusline)
- [Claude Skills](https://github.com/lordjabez/claude-skills)
- [Plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)
