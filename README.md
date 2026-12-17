# muse-launch-planner

> The AI coach that kills your bad business ideas before you waste 3 months building them.

[中文文档 (README_zh.md)](./README_zh.md)

**`muse-launch-planner`** is a reusable AI skill (`SKILL.md`) adapted from the DEAL and **Muse** methodology in *The 4-Hour Workweek* for modern **2026 solo-founder workflows**.

Instead of flattering every idea like a generic chatbot, it acts as a rational, sharp, step-by-step coach: it challenges weak assumptions, runs a Muse feasibility audit, forbids premature busywork, designs a low-cost 7-day/30-day smoke test with numeric Go/No-Go gates, and includes ready-to-use copy, FAQ, and delegation SOP drafts by default.

## Why This Skill Exists

Most business planning prompts fall into two traps:
- **Toxic positivity**: calling every mediocre idea "promising" and burying fatal flaws.
- **2007-era tool bloat**: recommending shut-down or outdated tools (Skype, Elance, Alexa.com, CreateSpace, TrueCrypt) and encouraging complex setups before the first paying customer.

`muse-launch-planner` fixes both:
1. **Cold-water critique + actionable steps**: blunt scoring (1–5) plus a **60-day failure pre-mortem**.
2. **Elimination before automation**: explicit list of what you are *forbidden* to build before pre-sales prove demand.
3. **2026 Global & Domestic China tool stacks**: maintained separately in [`references/tools-2026.md`](./references/tools-2026.md).
4. **Copy-ready execution drafts**: landing page copy, outreach/post draft, buyer objection FAQs, and a delegation SOP skeleton included by default (use, edit, or discard as you like).
5. **Mode switches**: ask for a full plan by default, or say `quick screen` / `只要快筛` for a 2-minute kill-or-keep verdict.

## Real-World Example (Before vs. After)

See [`examples/korea-quick-screen.md`](./examples/korea-quick-screen.md) for a side-by-side comparison of **standard AI advice vs. `muse-launch-planner` Fast Triage** on a real prompt: *"TikTok Shop is opening Korea in March 2027. With a 3,000 RMB budget, can I enter?"*

## Repository Structure

```text
muse-launch-planner/
├── SKILL.md                        # Core skill instructions & YAML frontmatter
├── references/
│   └── tools-2026.md               # Legacy 4HWW -> 2026 tool stacks (Global & Domestic China)
├── examples/
│   └── korea-quick-screen.md       # Real Before vs. After test case (TikTok Shop Korea)
├── README.md                       # English documentation
├── README_zh.md                    # Chinese documentation
└── LICENSE                         # MIT License
```

## Quick Start

### Option 1: For Agents Supporting `SKILL.md`
Clone this repository into your agent's skills directory (for example, `skills/muse-launch-planner/`):

```bash
git clone https://github.com/lenecomeback-cmd/muse-launch-planner.git
```

Or copy `SKILL.md` and `references/tools-2026.md` into your skill manager UI.

### Option 2: Direct Copy-Paste in ChatGPT / Claude / Gemini
Open [`SKILL.md`](./SKILL.md), copy everything below the frontmatter as a system prompt or custom instruction, and optionally paste [`references/tools-2026.md`](./references/tools-2026.md) when asking for tool recommendations.

## Example Prompts

- **Full plan**:
  > Use `muse-launch-planner` to evaluate my idea: a $99 Notion template bundle for freelance designers to track clients, proposals, and invoices. Target market: global English-speaking freelancers. Test budget: $100.
- **Fast triage**:
  > Quick screen: I want to launch a $19/month AI resume polishing tool for entry-level software engineers.

## Credits & License

Inspired by *The 4-Hour Workweek* by Timothy Ferriss. All frameworks and instructions here are original summaries adapted for modern 2026 workflows.

Licensed under the [MIT License](./LICENSE).
