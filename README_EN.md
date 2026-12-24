# AI Global

[繁體中文](README.md) · English

---

> **Forked from [nanxiaobei/ai-global](https://github.com/nanxiaobei/ai-global)**. Thanks to the original author for the open-source contribution.

### Differences from upstream

This fork defaults to system mode only and adds several features.

The original version switches between system/project mode based on which directory you run it from: `~` for system mode, anything else for project mode, creating an independent `.ai-global/` config under project directories. This version changes that to:

- No longer auto-switches mode by working directory — all commands default to global directory mode
- Keeps an explicit opt-in project mode: `-p` / `--project`
- Added `relink` command: rebuild all symlinks
- Added `clean` command: clean up orphaned backups
- Added `agents/` subdirectory support
- Uninstall preserves the `~/.ai-global/` directory (upstream deletes it)
- Uninstall asks for confirmation (Y/N) before proceeding
- Resource downloads include a confirmation dialog and source tracking (`source.md`)
- UI language is Traditional Chinese

When you need to manage AI configs per project, add `-p` / `--project` to the supported commands.

**Unified Configuration Manager for AI Coding Tools.**

Edit one file, sync to all your AI tools.

## Installation

### curl (Recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/lazyjerry/ai-global/main/install.sh | bash
```

The installer looks up the latest version in the same order as `ai-global upgrade` (`gh api` → GitHub API → `releases/latest` redirect) and downloads the script from `raw.githubusercontent.com` by tag, not through the GitHub API, so it still works when unauthenticated requests are rate-limited. If no source returns a version, it lists the reasons and installs from the `main` branch instead.

### npm

```bash
npm install -g ai-global
# or
pnpm add -g ai-global
# or
yarn global add ai-global
# or
bun add -g ai-global
```
---

## Usage

### First run

```bash
ai-global
```

Running without arguments opens an interactive menu where you can pick common operations for global mode or project mode.

To directly run the original scan, merge, and symlink update, use:

```bash
ai-global update
```

This will:

1. Scan for installed AI tools
2. Backup original configs to `.ai-global/backups/`
3. Merge AGENTS.md/skills/agents/rules/commands from detected tools
4. Create symlinks from each tool's config to shared directories

Note: AI Global only handles tool directories that already exist. It does not create directories like `.github` or `.kiro` for you.

### Commands

| Command                                  | Description                            |
| ---------------------------------------- | -------------------------------------- |
| `ai-global`                              | Open the interactive menu              |
| `ai-global update`                       | Scan, merge, update symlinks           |
| `ai-global status`                       | Show symlinks status                   |
| `ai-global list`                         | List all supported AI tools            |
| `ai-global backups`                      | List available backups                 |
| `ai-global relink`                       | Rebuild all symlinks                   |
| `ai-global unlink <key>`                 | Restore a tool's original config       |
| `ai-global unlink all`                   | Restore all tools                      |
| `ai-global clean`                        | Clean up orphaned backups              |
| `ai-global prune-backups [options]`      | Clean up the backups folder, listing and confirming before deletion (`-a` includes `*.backup`, `--older-than <days>`, `-n` list only, `-y` skip confirmation) |
| `ai-global add-skill <user/repo>`        | Add skills from GitHub repository      |
| `ai-global add-rule <user/repo>`         | Add rules from GitHub repository       |
| `ai-global add-command <user/repo>`      | Add commands from GitHub repository    |
| `ai-global update-skills`                | Reinstall all skills from the install records |
| `ai-global remove-skill <user/repo>`     | Remove every skill installed from that repo, plus its records |
| `ai-global render-skills` `ai-global -rs`| Rebuild the skills projection from v-skills |
| `ai-global disable <name\|category>`      | Disable a skill or a whole category (not projected to any tool) |
| `ai-global enable <name\|category>`       | Re-enable a skill or a whole category |
| `ai-global list-skills` `ai-global -ls`  | List global skills                     |
| `ai-global list-rules` `ai-global -lr`   | List global rules                      |
| `ai-global list-commands` `ai-global -lc`| List global commands                   |
| `ai-global list-agents` `ai-global -la`  | List global agents                     |
| `ai-global list-plugins` `ai-global -lp` | List managed and independently installed plugins |
| `ai-global add-plugin <plugin@mp>`       | Install a plugin into configured tools and record it |
| `ai-global remove-plugin <plugin@mp>`    | Remove a plugin only from tools ai-global installed it into |
| `ai-global update-plugins [plugin@mp]`   | Update managed plugins                 |
| `ai-global sync-plugins`                 | Install plugins missing from the list  |
| `ai-global adopt-plugins`                | Record independently installed plugins |
| `ai-global upgrade`                      | Upgrade to latest version              |
| `ai-global uninstall`                    | Completely remove ai-global            |
| `ai-global version`                      | Show version                           |
| `ai-global help`                         | Show help                              |

`upgrade` looks up the latest version via `gh api` (your logged-in quota), then the GitHub API (authenticated when `GITHUB_TOKEN` is set), then the `github.com/.../releases/latest` redirect, so it still works when unauthenticated API requests are rate-limited. If every source fails, it lists the reason for each.

### Project mode

`-p` / `--project` only supports the `update`, `list`, `list-*`, `relink`, `unlink`, `add-*`, and plugin commands. When used, it first confirms the current directory is not your home directory, then asks whether to treat the current directory as a project directory.

```bash
ai-global -p list
ai-global -p update
ai-global --project list-skills
ai-global -p relink
ai-global -p unlink codex
ai-global -p add-skill <user/repo>
```

Project mode uses the `.ai-global/` under the current directory and does not affect `~/.ai-global/`.

Project mode has its own tool directory mapping to avoid applying the global config directories directly. Main differences:

| Tool | Project mode location |
| ---- | --------------------- |
| Claude Code | `.claude/CLAUDE.md`, `.claude/commands/`, `.claude/skills/`, `.claude/agents/` |
| Codex Skills | `.agents/skills/` |
| Copilot CLI | `.github/copilot-instructions.md`, `.github/instructions/`, `.github/prompts/` |
| Antigravity CLI | `.gemini/GEMINI.md`, `.gemini/.agents/rules/` |
| OpenCode | `.opencode/AGENTS.md`, `.opencode/commands/`, `.opencode/skills/` |
| Pi | `.pi/prompts/`, `.pi/skills/` (pi reads `AGENTS.md` from the project root directly) |

### Add resources

```bash
ai-global add-skill <user/repo>       # Add skills
ai-global add-rule <user/repo>        # Add rules
ai-global add-command <user/repo>     # Add commands
ai-global update-skills               # Reinstall all skills from the install records
ai-global remove-skill <user/repo>    # Remove every skill installed from that repo
ai-global render-skills               # Rebuild the skills projection
ai-global disable <name|category>     # Disable a skill or a whole category
ai-global enable <name|category>      # Re-enable a skill or a whole category
ai-global list-skills                 # List skills
ai-global list-rules                  # List rules
ai-global list-commands               # List commands
ai-global list-agents                 # List agents
```

`add-*` records the source in `.ai-global/source.md` (format: `GitHub URL|type|install path`). `update-skills` re-clones from those records and overwrites the existing skills. It also syncs with the source repository: skills the repository added later are listed and installed on confirmation (default Y), and skills it removed or renamed are listed and deleted locally on confirmation (default Y). Nothing is treated as removed when the clone fails or no skill is found in the repository. To drop a skill you don't want, use `disable` rather than deleting its directory — otherwise it shows up as newly added on the next run. The old records are backed up to `source.md.bak` first. Locally authored skills that never went through `add-skill` have no record and are left alone.

`remove-skill` mirrors `add-skill` and works **per repository**: give it `user/repo` or a full GitHub URL and it deletes every skill under `v-skills/<owner>/<repo>/`, their projection symlinks, all install records from that source, and any matching disable rules. Skills from one repository often call each other (handoff hands off to implement, research feeds to-spec), so removing them one at a time would leave a half-set that no longer works. There is therefore **no command to remove a single skill** — to stop using one, `disable` it; the payload and the install record stay put and `enable` brings it back.

The full list of what will be deleted, along with the install source, is printed for confirmation first. Because each tool's skills directory is a symlink to the whole directory, the removal takes effect everywhere at once. **Removal cannot be undone — skills are not covered by the backup mechanism.**

Skills placed by hand under `v-skills/manual/` have no repository to name, so `remove-skill` will not touch them; delete the directory yourself and run `render-skills`.

Supports `user/repo` or `https://github.com/user/repo` format. Resources will be downloaded to the corresponding subdirectory under `.ai-global/`.

Short aliases are also available: `-ls`, `-lr`, `-lc`, `-la`.

### Plugins

Plugins are supported for Claude Code (`claude`), Codex CLI (`codex`), and Antigravity CLI (`agy`). Unlike skills, plugins can't be shared through symlinks: each tool keeps its own registry with hard-coded absolute paths and caches. So ai-global only records the plugins it manages in `.ai-global/plugins.md`, and installs, updates, and removes them through each tool's own plugin commands, never editing the tools' config files directly.

```bash
ai-global add-plugin <plugin@marketplace>                 # Install into every configured tool
ai-global add-plugin <plugin@marketplace> --tool codex,agy # Install into the given tools only
ai-global add-plugin <plugin@marketplace> --marketplace <owner/repo|git URL|local path>
ai-global remove-plugin <plugin@marketplace> [--tool claude]
ai-global update-plugins [plugin@marketplace]
ai-global sync-plugins [--dry-run]                         # Reinstall from the list on a new machine
ai-global adopt-plugins [--tool claude]                    # Record already installed plugins
ai-global list-plugins
```

- **Managed vs. independent**: plugins you install with a tool's own commands are "independent"; ai-global only lists them and never removes or updates them. Only plugins installed with `add-plugin` are recorded and managed. Use `adopt-plugins` to record existing ones (it only writes the list, no reinstall).
- **Configured tools**: without `--tool`, ai-global installs into tools whose command exists and whose config directory exists (`~/.claude` or `$CLAUDE_CONFIG_DIR`, `~/.codex` or `$CODEX_HOME`, `~/.gemini`).
- **Duplicates are reported and skipped**: if the target tool already has the same plugin (for agy, the same name, since agy only records names), or agy already has a plugin from the same repository (e.g. the official `chrome-devtools-plugin` vs. Claude's `chrome-devtools-mcp`), ai-global reports it and skips it without installing or recording it.
- **Marketplace source**: taken from `--marketplace`, then the list's `marketplace|` line, then a marketplace of the same name already registered in Claude or Codex. agy can't add custom marketplaces, so ai-global clones the source into `~/.ai-global/plugin-sources/` and installs from the directory (agy converts Claude-format plugins itself); agy's built-in `antigravity-plugins-*` marketplaces are installed directly.
- **Updates**: Claude uses `plugin update` (takes effect after restart); Codex has no plugin update, so ai-global runs `marketplace upgrade` and reinstalls; agy reinstalls over the existing copy and keeps its disabled state.
- **Project mode**: only Claude has a project scope (`--scope project`, written to `.claude/settings.json`); Codex and agy are skipped. The list lives in the project's `.ai-global/plugins.md`.
- **`--dry-run`**: available on every command that changes something; it only prints the commands.
- `node` is required to parse the tools' JSON output.

List format (editable by hand; lines starting with `#` are comments):

```
marketplace|<name>|<source>
plugin|<plugin@marketplace>|<tools ai-global installed it into, comma-separated>
```

## How it works

### Directory Structure

```
~/.ai-global/
├── AGENTS.md            <- Shared AGENTS.md (edit this)
├── v-skills/            <- Skill payloads, nested categories (edit here)
│   ├── anthropics/skills/pdf/
│   ├── lazyjerry/mattpocock-skills/engineering/codebase-design/
│   └── manual/my-own-skill/
├── skills/              <- Flat projection layer, what tools read (all symlinks)
│   ├── pdf             -> ../v-skills/anthropics/skills/pdf
│   └── codebase-design -> ../v-skills/lazyjerry/mattpocock-skills/engineering/codebase-design
├── disable-skills.md    <- Disabled list
├── source.md            <- Install source records
├── agents/              <- Shared agents
├── rules/               <- Shared rules
├── commands/            <- Shared slash commands
└── backups/             <- Original configs (backups)

~/.claude/
├── CLAUDE.md -> ~/.ai-global/AGENTS.md        (symlink)
├── skills/   -> ~/.ai-global/skills/          (symlink)
└── commands/ -> ~/.ai-global/commands/        (symlink)

~/.agents/
├── AGENTS.md -> ~/.ai-global/AGENTS.md        (symlink)
└── skills/   -> ~/.ai-global/skills/          (symlink)

... and more tools
```

### Skill categories (v-skills)

Every AI tool scans only the **first level** of its skills directory — none of them support category subfolders. So AI Global keeps the actual skill directories under `v-skills/` with nested categories, and projects them as a flat set of symlinks for the tools to read.

- **The install path comes from the source**: `v-skills/<owner>/<repo>/<source-bucket>/<skill>/`; manually added skills go to `manual/`. **There is no command to change a skill's category** — deriving the path entirely from the source keeps it predictable and reproducible, and keeps `update-skills` pointing at the right place. To rearrange, move the directory under `v-skills/` yourself and run `render-skills`
- **Edit the copy under `v-skills/`** — everything in `skills/` is a symlink
- **Skills with the same name can coexist in different categories, but only one may be enabled**; disable the rest
- A skill dropped into `v-skills/<any-category>/` by hand shows up after `render-skills`, no install record needed
- `update-skills` adopts any skill still sitting directly under `skills/` into `v-skills/` (it prints the full mapping and asks first)

`disable-skills.md` holds one v-skills relative path per line; a trailing `/` disables the whole category:

```
# Disable a whole category
lazyjerry/mattpocock-skills/in-progress/

# Disable one skill
anthropics/skills/pdf
```

Disabling only affects the projection layer — the payload directory and the install record are left untouched, so `enable` always brings a skill back. `disable` / `enable` also take a category path (`user/repo` or `user/repo/bucket`) to switch a whole group at once. This is the counterpart to `remove-skill` being repo-scoped: to stop using one skill, disable it rather than deleting it.

### Merge behavior

When you run `ai-global`, it merges items from all tools by filename:

- Codex has skills: `react/`, `typescript/`
- Claude has skills: `typescript/`, `python/`
- Result: `react/`, `typescript/`, `python/`

**Last file wins** (later tools overwrite earlier tools with same filename).

## Supported Tools

| Tool           | Key           | AGENTS.md | Rules | Commands | Skills | Agents |
| -------------- | ------------- | :-------: | :---: | :------: | :----: | :----: |
| Claude Code    | `claude`      |     ✓     |       |    ✓     |   ✓    |   ✓    |
| Clawdbot Code  | `clawdbot`    |     ✓     |       |          |   ✓    |   ✓    |
| Codex CLI      | `codex`       |     ✓     |       |          |        |   ✓    |
| Copilot CLI    | `copilot`     |     ✓     |       |          |   ✓    |   ✓    |
| Antigravity CLI | `agy`        |     ✓     |       |          |   ✓    |        |
| OpenCode       | `opencode`    |     ✓     |       |    ✓     |   ✓    |        |
| Pi             | `pi`          |     ✓     |       |    ✓     |   ✓    |        |

OpenCode does not get the Agents link: the shared agent files use the Claude Code format, where `tools` is a string, while OpenCode expects an object and refuses to start with `Configuration is invalid`. Links created by 2.12.0 or earlier are not removed automatically; after upgrading, delete the `~/.config/opencode/agents` symlink yourself (`.opencode/agents` in project mode). This removes only the link, not the shared agent files.

## Uninstall

```bash
ai-global uninstall
```

This will:

1. Restore all tools to their original configuration
2. Remove the `ai-global` command

Note: The `~/.ai-global/` directory is preserved — your config files remain intact. Remove it manually if needed.

If installed via npm:

```bash
npm uninstall -g ai-global
```

## License

MIT
