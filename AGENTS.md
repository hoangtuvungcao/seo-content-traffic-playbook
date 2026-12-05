# AGENTS.md — how to use this repo

This repository is **`seo-content-traffic-playbook`**: a platform-neutral SEO/content/audit/traffic skill for AI agents.

## Loading the skill

- The skill itself is **`SKILL.md`** in this folder. Load it before doing any SEO, content-writing, website-audit, or traffic-growth work.
- If you arrived here without installation context, see **`INSTALL.md`** for how each platform (Claude Code, Claude.ai, Codex, Antigravity, Cursor, Windsurf, Copilot, Gemini CLI, plain chat) wires `SKILL.md` in.
- When `SKILL.md` conflicts with a generic habit of yours, `SKILL.md` wins for work in its scope. When it conflicts with the site owner's explicit instruction, the owner wins — and the conflict is worth one line in your report.

## Applying it

- Work the four pillars as one system: **SEO · Content writing · Website analysis & audit · Traffic growth**.
- The hard rules are not suggestions: the keyword feasibility test gates all new content; the WHO–HOW–WHY gate and the anti-template editing pass gate all publishing; the internal-link placement rules gate every link you add; never pay for links/listings, never trade badges, never block legitimate crawlers/agents, never publish an unverified number.
- Every figure you rely on (competitor pricing, platform limits, study results) must be verified or date-stamped. If you can't verify it, say so instead of repeating it.

## Adding new lessons (maintenance)

This playbook is a living document. When a measured result, an official documentation change, or a field-tested practitioner lesson earns a place:

1. **Append or amend the relevant section of `SKILL.md`** — keep the existing structure (pillar → numbered section). Write the lesson as a *procedure or a check*, not an opinion.
2. **Keep it general.** No project-specific data: no site names, no private analytics numbers, no internal tooling or schedules. Rewrite every lesson into its general principle.
3. **Date-stamp** anything that can go stale, and note the source type (measured on a live site / official docs / practitioner community).
4. **Add a `CHANGELOG.md` entry** — dated, one or two lines per change — in the same commit.

If a lesson contradicts an existing rule, don't silently overwrite: flag the contradiction in the changelog entry and update the rule deliberately.
