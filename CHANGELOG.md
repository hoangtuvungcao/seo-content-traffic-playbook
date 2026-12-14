# Changelog

All notable changes to the **seo-content-traffic-playbook** skill are recorded here, newest first. The playbook is a living document: lessons earned in live operations are distilled into `SKILL.md` and logged here in the same update.

## [1.3.0] — 2026-12-14

- Striking-distance prioritization by starting position (§1.2): patch positions 11–13 first, 17–20 last; only ~13.6% of 11–20 queries reach the top 10 within a month (6,721-query study), momentum is a negative signal, and top 5 — not page 1 — is the click-worthy target.
- Reading Search Console on a new property (§3.2): the on-screen table can change query/page sets wholesale between loads and restate per-day figures while cumulative totals hold; trust the CSV export, never compare day-vs-day across snapshots, and require striking-distance queries to repeat across two consistent reads.
- Generative-AI reporting limits (§3.2): the report counts links in AI answers, not brand mentions; no competitor data; query-group/impression-share views need >100-impression groups. Measure unlinked mentions with a fixed, repeated question set.

## [1.2.1] — 2026-12-13

- New §2.8: AI content production risk tiers (very high / high / lower) and the seven questions every URL must answer before scaling production. Google sets no limit on posts per day, words per post, or percentage of AI content; purpose, quality, and real value are the variables that matter, and automation does not replace quality-control responsibility.

## [1.2.0] — 2026-12-13

- New §2.7, the scaled-content gate: the variable-swap test every post must pass before publishing — if swapping one variable into an existing frame produces the post nearly intact, it does not ship unless it carries non-templatable value (provider-specific mechanics, real errors of that exact version, real screenshots, measured numbers). Each URL must justify its existence; two posts that pass beat three templated ones.
- New §1.8: Google's official spam policies read in full (verified 2026-12) — scaled content abuse applies regardless of production method; link schemes including badge-for-listing trades; doorway pages; back-button hijacking with publisher responsibility for third-party ad code; misleading functionality.
- New §1.9: post-update diagnosis and recovery protocol — not every traffic drop after an update is a penalty; isolate affected URL/query groups, audit template and production method, fix duplicate/low-value content, add original data and experience, tighten quality control before scaling, measure recovery by URL group. Ad-network "low-value content" rejections are not search penalties and must not be conflated in diagnosis.
- Rule revised in §2.2 (deliberate change, supersedes the TL;DR answer box): keep the answer-first opening paragraph, drop the identical "TL;DR:" label/summary box — a repeated label on every post is a template fingerprint. Vary opening moves between posts; older posts are only changed during data-driven repairs. Appendix checklist updated to match.

## [1.1.2] — 2026-12-07

- New checks in §3.2 (measured on a live site, Dec 2026): trust the Search Console CSV export over the on-screen table — screen positions can differ sharply from the export, and one-off query sets can appear once and vanish; and fix-validation status is not the indexing outcome — a failed validation can coincide with a large jump in indexed pages, so judge by the actual indexed count.

## [1.1.1] — 2026-12-06

- Correction to the §2.4 editorial-policy rule: the page is optional and not a ranking factor (trust/E-E-A-T and ad-review value); search engines penalize scaled low-quality content, not AI authorship; and the disclosure must describe the real workflow, including automation — a false "AI only assists" claim is itself a negative signal.

## [1.1.0] — 2026-12-06

- New rule in §2.4: publish a public editorial-process page disclosing authorship responsibility, the verification process, and AI's assistive role — transparency as a trust signal (practitioner-community lesson).

## [1.0.1] — 2026-12-06

- Presentation pass: removed decorative icons throughout for a clean, professional tone; cover image and repository topics added.

## [1.0.0] — 2026-12-06

**First public release.**

- Complete playbook across the four pillars:
- **SEO** — keyword feasibility test (long-tail shape, difficulty, manual page-1 check), striking-distance patching, the weekly internal-linking program, zero-budget backlinks including the Bing Webmaster Tools backlink-gap method, technical hygiene (404s/sitemaps, bot & agent access, back-button hijacking, SSR for tool pages), GEO/AI-search citation tactics, and core-update survival rules.
- **Content writing** — topic-cluster system, the answer-first post template, evidence-based title rules, the WHO–HOW–WHY trust gate, and the anti-AI-template editing pass.
- **Website analysis & audit** — technical audit checklist, Search Console reading (Discovered vs. Crawled–not-indexed, ranking dance, query-group measurement), query-to-URL cannibalization analysis, competitor gap analysis, and the weekly review loop.
- **Traffic growth** — free tools as traffic magnets, $0 distribution discipline, multi-channel entity building, CRO basics, and invalid-traffic hygiene for ad-supported sites.
- Distilled from a live SEO operation (daily publishing, weekly Search Console reviews, continuous practitioner-community research) and cross-checked against official Google/Bing documentation. All project-specific details removed; every lesson rewritten as a general principle.
- `INSTALL.md` added: installation for Claude Code, Claude.ai, OpenAI Codex, Google Antigravity, Cursor, Windsurf, GitHub Copilot, Gemini CLI, and plain LLM chat.
- Licensed under MIT.
