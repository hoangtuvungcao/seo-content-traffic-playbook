# Install — seo-content-traffic-playbook

The whole product is one file: **`SKILL.md`**. Every platform below is just a different way of putting that file in front of your AI agent. Pick yours.

**Get the files first (all platforms):**

```bash
git clone https://github.com/hoangtuvungcao/seo-content-traffic-playbook.git
```

…or download `SKILL.md` alone from the repository page — nothing else is required.

**Updating later:** if you cloned the repo into place, `git pull` is enough. If you *copied* `SKILL.md` somewhere, re-copy it after pulling. Check `CHANGELOG.md` to see what the playbook learned since your copy.

---

## Claude Code

Claude Code loads personal skills from `~/.claude/skills/` and project skills from `.claude/skills/` inside a project. The skill activates automatically when a task matches its name/description.

**Personal skill (available in every project):**

1. Clone this repo (see above) or download `SKILL.md`.
2. Create the skill folder:
   ```bash
   mkdir -p ~/.claude/skills/seo-content-traffic-playbook
   ```
3. Copy the skill file in:
   ```bash
   cp seo-content-traffic-playbook/SKILL.md ~/.claude/skills/seo-content-traffic-playbook/SKILL.md
   ```
   (Or clone the repo directly into that folder — then updates are just `git pull`.)
4. Start Claude Code and ask for SEO work, e.g. *"Run this week's internal-link pass using the seo-content-traffic-playbook skill."*

**Project skill (only inside one project):**

1. In your project root, create `.claude/skills/seo-content-traffic-playbook/`.
2. Copy `SKILL.md` into it.
3. Commit it with the project so everyone on the team gets the same playbook.

## Claude app / Claude.ai

1. Create a new **Project** in Claude.
2. Add `SKILL.md` to the project's **knowledge** (upload the file).
3. Optionally paste the first section of `SKILL.md` (the core principles) into the project's **custom instructions** so the posture is always on, even before the file is consulted.
4. In chats inside that project, direct Claude to the playbook by name: *"Follow the seo-content-traffic-playbook for this audit."*

No Projects available on your plan? Paste the full `SKILL.md` into custom instructions, or attach it to the chat (see "Any other LLM chat" below).

## OpenAI Codex

Codex reads **`AGENTS.md`** files for standing instructions. Two ways to wire the playbook in:

**Option A — fold it into your AGENTS.md:**

1. Open (or create) `AGENTS.md` at your workspace/repo root.
2. Append the full contents of `SKILL.md` under a heading like `## SEO playbook`.
3. Codex will now apply the playbook to SEO/content/audit tasks in that workspace.

**Option B — keep the repo cloned and reference it:**

1. Clone this repo inside or next to your workspace.
2. Add one line to your workspace `AGENTS.md`:
   > Before any SEO, content, audit, or traffic work, read `seo-content-traffic-playbook/SKILL.md` and follow it.
3. At the start of an SEO session, remind Codex once: *"Load the playbook first."*

## Google Antigravity

Antigravity agents follow **workspace rules**. Give the playbook rule status:

1. In your workspace, create the rules folder if it doesn't exist: `.agent/rules/`
2. Copy the skill in as a rule file:
   ```bash
   cp seo-content-traffic-playbook/SKILL.md .agent/rules/seo-content-traffic-playbook.md
   ```
3. Alternatively (or additionally), reference it from your workspace instructions: *"For SEO/content/audit/traffic tasks, follow `.agent/rules/seo-content-traffic-playbook.md`."*
4. Ask for an SEO task — the agent will load the rule for matching work.

## Other agents

### Cursor

1. Create `.cursor/rules/` in your project if needed.
2. Save the skill as a rules file: `.cursor/rules/seo-content-traffic-playbook.md`
3. In chat, reference it when starting SEO work, or let the rule's content apply to matching requests.

### Windsurf

1. Create `.windsurf/rules/` in your workspace if needed.
2. Save the skill as `.windsurf/rules/seo-content-traffic-playbook.md`.
3. Mention the playbook by name when assigning SEO/content tasks.

### GitHub Copilot

1. Open (or create) `.github/copilot-instructions.md` in your repository.
2. Append the contents of `SKILL.md` under a heading like `## SEO & content playbook`.
3. Copilot will apply it as repository-wide guidance; for long sessions, also paste the relevant pillar section into the chat.

### Gemini CLI

1. Keep this repo cloned in or near your workspace.
2. In your `GEMINI.md`, add: *"For SEO, content, audit, or traffic tasks, read `seo-content-traffic-playbook/SKILL.md` first and follow it."*
3. Start SEO sessions by naming the playbook once.

### ChatGPT / any other LLM chat

1. Start a new session.
2. **Attach** `SKILL.md` to the first message (or paste its full contents).
3. Add one line: *"Act as my SEO operator. Follow this playbook for everything in this session."*
4. For long playbooks on models with smaller context windows, paste one pillar at a time — each pillar of `SKILL.md` is self-contained.

## Humans (no agent)

1. Open `SKILL.md` and read the **Core principles** (§0) once.
2. Work from the **one-page checklist in the appendix** day to day.
3. Open the relevant pillar section whenever you start that kind of work — keyword research (Pillar 1), writing (Pillar 2), an audit (Pillar 3), a growth push (Pillar 4).

## Verifying the install

Whichever platform you used, ask your agent:

> *"According to the seo-content-traffic-playbook, what are the three checks in the keyword feasibility test, and what are the placement rules for the weekly internal-link pass?"*

If it answers with the 4+-word long-tail shape / difficulty / manual page-1 check, and the 3–5-links-natural-anchor rules — the playbook is loaded and you're ready.
