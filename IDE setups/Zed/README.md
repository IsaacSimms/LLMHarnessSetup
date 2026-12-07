# Zed Setup (macOS)

Self-contained snapshot of Isaac's Zed editor setup for another **macOS** machine.

**Workflow context:** Isaac uses Zed as the editor and relies on **external ACP agents** (such as local `agy acp` and `claude-acp`) and **CLI coding agents inside Zed's integrated terminal** rather than Zed's built-in hosted agents (to avoid Zed's API price markup). `settings.json`, `keymap.json`, and `extensions.txt` are the core editor setup. `AGENTS.md` and `skills/` are included only as a fallback Zed-adapted harness if Zed's native agent is ever used.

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

4. **Switch Antigravity ACP from Zed's registry server to local `agy acp`:**
   `IDE setups/Zed/settings.json` ships with the registry `"antigravity-acp"` entry, which runs Zed's bundled server (`agy_acp_server.par` with separate `~/.gemini/antigravity-acp/` state) and does not match the local Antigravity CLI/App setup. Replace it with a custom server pointing to the machine's local `agy` binary so Zed shares `~/.gemini/config/` (skills, subagents, and global rules):

   - Resolve the absolute binary path and verify ACP support (Zed does not always inherit the shell `PATH`, so use the full path, e.g. `/Users/<user>/.local/bin/agy`):
     ```bash
     which agy
     agy acp --help
     ```
   - In `~/.config/zed/settings.json`, replace `"antigravity-acp"` under `"agent_servers"` with:
     ```json
     "Antigravity": {
       "type": "custom",
       "command": "<absolute-path-from-which-agy>",
       "args": ["acp"],
       "favorite_config_option_values": {
         "model": [
           "gemini-4-neon"
         ]
       }
     }
     ```
   - **Keep `~/.gemini/config/` separate — do not symlink it to Zed's paths:**
     - `agy`, `agy acp`, and the Antigravity desktop app all read global skills from `~/.gemini/config/skills/`, subagents from `~/.gemini/config/agents/`, and global rules from `~/.gemini/config/rules/*.md` (e.g. `~/.gemini/config/rules/claude.md`, which requires `trigger: always_on` YAML frontmatter).
     - Do **not** overwrite or symlink `~/.gemini/config/skills/` to `~/.agents/skills/` (the Zed-adapted skills differ from the Antigravity ones that pair with `~/.gemini/config/agents/`).
     - Do **not** symlink `~/.gemini/config/rules/*.md` directly to `~/.config/zed/AGENTS.md` (which lacks the `trigger: always_on` frontmatter).
     - Do **not** create a `~/.gemini/antigravity-cli/skills` symlink (`agy` discovers global skills from `~/.gemini/config/skills/`, not `antigravity-cli/`).
     - Ensure `~/.gemini/config/` is populated per the repo root `README.md`.

5. **Install extensions from `extensions.txt`:**
   Zed installs extensions from its in-app registry (`Cmd+Shift+P` → `zed: extensions`), not a CLI flag. Tell the user to install every extension listed in `extensions.txt`:
   - `bearded-theme` (provides `Bearded Theme Black & Gold`)
   - `bearded-icons` (provides `Bearded Icons`)
   - `html`
   - `terraform`

   Without `bearded-theme` and `bearded-icons`, Zed falls back to its default theme/icons until those extensions are installed.

6. **Verify:**
   - Confirm `~/.config/zed/settings.json`, `~/.config/zed/keymap.json`, and `~/.config/zed/AGENTS.md` exist and parse cleanly.
   - Confirm `~/.agents/skills/` contains all 12 skill folders, each with a `SKILL.md` (plus supporting `.md` files in `check-work/`, `research/`, `tdd/`, and `improve-codebase-architecture/`).
   - Restart Zed, open the Agent Panel, click `+`, and select **Antigravity**. Start a fresh thread and ask what skills and global instructions it sees — it should report the skills in `~/.gemini/config/skills/` and the rules in `~/.gemini/config/rules/claude.md`.
   - If the custom ACP agent fails to start, run `dev: open acp logs` from Zed's Command Palette to inspect `agy acp` output.

---

## Machine-specific notes

- **Dark theme:** `settings.json` in this directory is intentionally set to **`Bearded Theme Black & Gold`** for the secondary macOS machine. The primary machine uses **`Bearded Theme Black & Ruby`** locally and should keep that theme.
- **Terminal-first CLI workflow:** `keymap.json` maps `Shift+Enter` to `\u001b\r` in `Terminal` for multiline prompts in CLI agents, and `settings.json` sets `terminal.line_height: 1.6`, `terminal.scroll_multiplier: 3.0`, and `terminal.detect_venv: "off"`.
- **Excluded on purpose:** No Playwright MCP server, no CMake extension, and no custom cursor color overrides.
- **Auth & local state:** Do not copy Zed's `prompts/` database, caches, or account/provider sign-in state between machines; sign into any providers directly in Zed on the new machine if needed.
