# expert-ui-design

A Claude Code skill that makes AI-built websites look like they were designed by a senior human UI/UX designer — not by a model averaging its training data.

## The problem: AI slop

Ask an AI to "build a modern landing page" and you get the same site everyone else gets: Inter everywhere, a purple-blue gradient, a centered hero with a ✨ pill badge, three feature cards, glassmorphism for no reason. Models predict the *most likely* design, and the most likely design is the average of everything they've seen. Even Anthropic's official `frontend-design` skill — which helps — still leans on aspiration ("be distinctive") without a way to *verify* the output isn't slop.

## How this skill is different

It treats slop as two separate bugs and fixes both:

**Cliché choices** (mode collapse) are countered by *commitment*, not exhortation:

- **Genre catalog** — 8 executable design traditions (Swiss, editorial print, brutalist, terminal mono, luxury serif, retro-futurist, humanist craft, playful geometric), each with concrete traits. The model commits to one and localizes it to the subject, instead of interpolating toward the mean.
- **Eight design axes** — explicit written choices (genre, era, density, palette, type pairing, shape language, motion budget, signature element) plus an "anti-average test" on each.
- **A slop blacklist** — every documented visual and verbal AI-design tell, banned as a default. Purple gradients, bento grids, "Seamlessly integrate…" — all of it.

**Sloppy execution** is countered by a *craft floor* and a *closed feedback loop*:

- **Craft floor** — one spacing scale, one type scale, WCAG AA contrast, focus states, keyboard operability, tokens as CSS variables, real copy (lorem ipsum banned). Non-negotiable, style-independent.
- **Mandatory critique loop** — render → screenshot → score against an 8-category rubric with concrete checks (squint test, spacing audit, contrast computation, blacklist scan) → fix everything ≤3/5 → repeat. Minimum two passes. A pass that finds nothing is treated as a failed pass.

## Install

```
/plugin marketplace add <your-github-username>/expert-ui-design-skill
/plugin install expert-ui-design
```

Or copy `skills/expert-ui-design/` into `~/.claude/skills/` (personal) or `<repo>/.claude/skills/` (per-project).

## Use

Just ask Claude Code to build or restyle any web UI — the skill triggers on design work automatically. It works standalone or alongside the official `frontend-design` skill (this skill focuses on verification and craft fundamentals; the two are complementary).

## Structure

```
skills/expert-ui-design/
├── SKILL.md                     # the process: ground → commit → build → critique
└── references/
    ├── anti-patterns.md         # the visual + verbal slop blacklist
    ├── genres.md                # 8 executable design traditions
    └── critique-rubric.md       # 8-category scored rubric with concrete checks
```

## Roadmap

- [ ] Before/after gallery: same brief with and without the skill
- [ ] Eval suite with graded test briefs
- [ ] More genres (Y2K, vaporwave, government/institutional, zine)
