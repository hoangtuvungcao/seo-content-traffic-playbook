<p align="center">
  <img src="assets/cover.png" alt="seo-content-traffic-playbook" width="100%">
</p>

<h1 align="center">seo-content-traffic-playbook</h1>

<p align="center">
  <strong>The complete, continuously-updated playbook for SEO, content, website analysis and traffic growth — built for AI agents and the humans who direct them.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License: MIT">
  <img src="https://img.shields.io/badge/Format-SKILL.md-blue" alt="Format: SKILL.md">
  <img src="https://img.shields.io/badge/Updated-2026-brightgreen" alt="Updated 2026">
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen" alt="PRs welcome">
</p>

---

## Why this exists

Most SEO advice is generic theory written by people who don't run a site. This is the opposite: an **operating playbook** distilled from running a real website day to day — publishing, measuring in Search Console, patching, auditing — and cross-checked against practitioner communities and official search-engine documentation.

It is written **for AI agents first** (one `SKILL.md` file your agent loads and follows) and **for humans second** (the same file reads perfectly well as a checklist). It keeps being updated as new lessons are earned, because SEO knowledge that isn't maintained quietly turns into misinformation.

If you run a small website — a product, a tool, a blog, a niche business — and want an agent (or yourself) to grow it *systematically* instead of by vibes, this is for you.

## The four pillars

Everything in `SKILL.md` is organized into four pillars that run as one system:

- 🔍 **SEO** — a keyword feasibility test that stops you wasting posts, striking-distance mining, a weekly internal-linking program, backlinks with zero budget (including the Bing backlink-gap method), technical hygiene, GEO/AI-search citation tactics, and core-update survival rules.
- ✍️ **Content writing** — the topic-cluster system, a post template that answers first and proves it, title rules backed by real headline research, the WHO–HOW–WHY trust gate, and an anti-AI-template editing pass that keeps AI-assisted content from reading like AI slop.
- 📊 **Website analysis & audit** — a technical audit checklist, how to actually read Search Console (Discovered vs. Crawled–not-indexed mean *opposite* things), query→URL cannibalization analysis, and competitor gap analysis.
- 🚀 **Traffic growth** — free tools as traffic magnets, $0 distribution discipline, multi-channel entity building, and conversion/CRO basics so traffic turns into signups, downloads, and revenue.

## Quick start

1. **Clone the repo** (or download `SKILL.md` — that's the whole product):
   ```bash
   git clone https://github.com/hoangtuvungcao/seo-content-traffic-playbook.git
   ```
2. **Install it for your agent** — every major agent platform has a way to load a skill/rules file. See **[INSTALL.md](INSTALL.md)** for your platform.
3. **Point your agent at a task**: "Using the seo-content-traffic-playbook skill, run this week's internal-link pass on my site." The playbook contains the full procedure, the hard rules, and the checklists.

No agent? The playbook works as a human checklist too — start with the one-page checklist in the appendix of `SKILL.md`.

## Install / Cài đặt

Full step-by-step instructions for every platform are in **[INSTALL.md](INSTALL.md)**. The short version:

| Platform | Mechanism |
|---|---|
| **Claude Code** | Copy `SKILL.md` into `~/.claude/skills/seo-content-traffic-playbook/` (personal) or `.claude/skills/` in your project |
| **Claude app / Claude.ai** | Add `SKILL.md` to a Project's knowledge, or paste into custom instructions |
| **OpenAI Codex** | Codex reads `AGENTS.md` — copy the skill content into your workspace `AGENTS.md`, or keep the repo cloned and have Codex read it |
| **Google Antigravity** | Add `SKILL.md` as a workspace rule under `.agent/rules/` |
| **Cursor / Windsurf** | Save as a rules file (`.cursor/rules/`, `.windsurf/rules/`) |
| **GitHub Copilot** | Append to `.github/copilot-instructions.md` |
| **ChatGPT / any LLM chat** | Attach or paste `SKILL.md` at the start of the session |
| **Humans** | Just read `SKILL.md` — it's a checklist-friendly playbook |

## What's inside

| File | What it is |
|---|---|
| [`SKILL.md`](SKILL.md) | **The playbook itself** — all four pillars, procedures, hard rules, and the one-page appendix checklist |
| [`INSTALL.md`](INSTALL.md) | Step-by-step installation for Claude Code, Claude.ai, Codex, Antigravity, Cursor, Windsurf, Copilot, and plain chat |
| [`AGENTS.md`](AGENTS.md) | How any AI agent should load and apply this skill, and how new lessons get added |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed and when — the playbook's update history |
| [`LICENSE`](LICENSE) | MIT |

## The playbook in action: the weekly internal-link loop

One mini-case, straight from `SKILL.md` (§1.3 + §3.6), that readers run every week:

1. Pull the last 3 months of Search Console data. List pages whose best keyword sits at **positions 4–15** — your striking-distance targets. Money pages (home, product, tool pages) count as first-class targets, not just articles.
2. Scan published posts for passages that *genuinely* relate to each target. Add at most **3–5 new links per post**: natural anchors, never in a title or intro, never overwriting an existing link, never twice to the same target in one post, never by editing content just to force a link in.
3. **Log every change** (date, source URL, anchor, target, keyword + position) so it's reversible and measurable.
4. Next week, check whether the targets moved. Practitioners report money pages holding top-3 positions on sites with under 100 posts using exactly this — structure beating volume.

That's the flavor of the whole playbook: unglamorous, specific, measurable, repeatable.

## How it stays updated

This is a living document, maintained the way it was built:

- **Lessons are earned in operations** — running a real site, reading Search Console weekly, and studying practitioner communities — then distilled into `SKILL.md`.
- **Every change lands with a `CHANGELOG.md` entry**, dated, so you can see what the playbook learned and when.
- **Claims are date-stamped** where they can go stale (competitor figures, platform behaviors), and re-verified before being relied on.
- To update your copy: `git pull` (or re-copy `SKILL.md` if you installed by copying).

## Contributing

Corrections and field-tested lessons are welcome — open an issue or a PR. The bar for a new rule: it must come from **measured results or official documentation**, be **general** (no project-specific data), and be **actionable** (a procedure or a check, not an opinion). See `AGENTS.md` for the exact format new lessons follow.

## Tóm tắt tiếng Việt

`seo-content-traffic-playbook` là cuốn playbook đầy đủ và được cập nhật liên tục về **SEO, viết content, phân tích & audit website, và tăng trưởng traffic** — viết cho AI agent dùng trực tiếp (một file `SKILL.md` nạp vào là làm theo được) và cho người vận hành đọc như checklist.

Khác với lý thuyết SEO chung chung, nội dung ở đây được chắt lọc từ **vận hành một website thật mỗi ngày** (đo bằng Search Console, vá bài theo striking distance, internal link hằng tuần, backlink không tốn tiền) và đối chiếu với cộng đồng người làm SEO thực chiến cùng tài liệu chính thức của Google/Bing. Bốn trụ cột: (1) SEO — kiểm tra tính khả thi của từ khóa, internal link, backlink miễn phí, vệ sinh kỹ thuật, GEO/AI search, sống sót qua core update; (2) Content — hệ thống cụm chủ đề, mẫu bài trả lời thẳng, quy tắc tiêu đề, cổng kiểm tra WHO–HOW–WHY, vòng biên tập chống content AI mẫu; (3) Phân tích & audit — checklist kỹ thuật, cách đọc Search Console, xử lý từ khóa tự ăn nhau, phân tích khoảng cách với đối thủ; (4) Tăng traffic — công cụ miễn phí làm nam châm, phân phối 0 đồng, xây entity đa kênh, và CRO để traffic thành chuyển đổi. Cách cài cho từng nền tảng (Claude Code, Codex, Antigravity, Cursor, Copilot…) xem trong `INSTALL.md`.

## License

MIT — see [`LICENSE`](LICENSE). Use it, fork it, ship it in your agent.
