# Zed Setup (macOS)

Self-contained snapshot of Isaac's Zed editor setup for another **macOS** machine.

**Workflow context:** Isaac uses Zed as the editor and leans primarily on CLI coding agents inside Zed's integrated terminal (rather than Zed's built-in Agent Panel). `settings.json`, `keymap.json`, and `extensions.txt` are the core editor setup. `AGENTS.md` and `skills/` are included as a complete Zed-adapted harness if Zed's native agent is ever used.

*(For the primary CLI agent harness — Claude Code / `agy` global instructions, skills, and subagents — follow the repo root `README.md`, not the `skills/` folder here.)*

---

## What's in this folder

| Path | Target on macOS | Purpose |
|------|-----------------|---------|
| `settings.json` | `~/.config/zed/settings.json` | Editor, terminal, git, theme (`Bearded Theme Black & Gold`), icons, font sizes, VS Code base keymap, agent defaults |
| `keymap.json` | `~/.config/zed/keymap.json` | Terminal `Shift+Enter` (`\u001b\r` for CLI agents), Markdown side preview (`Ctrl+Shift+/`), agent thread cycling (`Option+Up`/`Down`) and new thread (`Ctrl+Shift+\``) |
| `AGENTS.md` | `~/.config/zed/AGENTS.md` | Global personal instructions for Zed Agent |
| `skills/` | `~/.agents/skills/` | All 12 skills adapted for Zed (`spawn_agent` + bundled subagent procedures in `check-work/`, `research/`, `tdd/`; chat-native prompts instead of `AskUserQuestion`) |
| `extensions.txt` | Install via Zed Extensions UI | Required extension IDs (`bearded-theme`, `bearded-icons`, `html`, `terraform`) |

---

## Agent setup instructions (new macOS machine)

1. **Create target directories** if they do not exist:
   - `~/.config/zed/`
   - `~/.agents/skills/`

2. **Copy config and global instructions:**
   ```bash
   mkdir -p ~/.config/zed ~/.agents/skills
   cp "IDE setups/Zed/settings.json" ~/.config/zed/settings.json
   cp "IDE setups/Zed/keymap.json" ~/.config/zed/keymap.json
   cp "IDE setups/Zed/AGENTS.md" ~/.config/zed/AGENTS.md
   ```
   If `~/.config/zed/settings.json` or `keymap.json` already exists on the target machine, check before overwriting or merge as requested by the user.

3. **Copy Zed-adapted skills:**
   ```bash
   cp -R "IDE setups/Zed/skills/"* ~/.agents/skills/
   ```

4. **Install extensions from `extensions.txt`:**
   Zed installs extensions from its in-app registry (`Cmd+Shift+P` → `zed: extensions`), not a CLI flag. Tell the user to install every extension listed in `extensions.txt`:
   - `bearded-theme` (provides `Bearded Theme Black & Gold`)
   - `bearded-icons` (provides `Bearded Icons`)
   - `html`
   - `terraform`

   Without `bearded-theme` and `bearded-icons`, Zed falls back to its default theme/icons until those extensions are installed.

5. **Verify:**
   - Confirm `~/.config/zed/settings.json`, `~/.config/zed/keymap.json`, and `~/.config/zed/AGENTS.md` exist and parse cleanly.
   - Confirm `~/.agents/skills/` contains all 12 skill folders, each with a `SKILL.md` (plus supporting `.md` files in `check-work/`, `research/`, `tdd/`, and `improve-codebase-architecture/`).
   - Tell the user to restart Zed if `~/.agents/skills/` was newly created so Zed discovers the skills.

---

## Machine-specific notes

- **Dark theme:** `settings.json` in this directory is intentionally set to **`Bearded Theme Black & Gold`** for the secondary macOS machine. The primary machine uses **`Bearded Theme Black & Ruby`** locally and should keep that theme.
- **Terminal-first CLI workflow:** `keymap.json` maps `Shift+Enter` to `\u001b\r` in `Terminal` for multiline prompts in CLI agents, and `settings.json` sets `terminal.line_height: 1.6`, `terminal.scroll_multiplier: 3.0`, and `terminal.detect_venv: "off"`.
- **Excluded on purpose:** No Playwright MCP server, no CMake extension, and no custom cursor color overrides.
- **Auth & local state:** Do not copy Zed's `prompts/` database, caches, or account/provider sign-in state between machines; sign into any providers directly in Zed on the new machine if needed.
