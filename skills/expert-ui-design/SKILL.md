---
name: expert-ui-design
description: Produce websites and UIs that look like the work of a senior human designer instead of AI defaults. Use whenever building, styling, or restyling any web interface — landing pages, dashboards, portfolios, apps, marketing sites — even if the user never says "design". Especially use when the user wants something "beautiful", "modern", "clean", "professional", "premium", or complains that output "looks like AI" or "looks generic".
---

# Expert UI Design

AI-generated design fails in two distinct ways, and both must be fixed to pass for expert human work:

1. **Cliché choices.** A model predicts the most likely design, and the most likely design is the average of its training data. Left alone, you will reach for the same fonts, gradients, and card grids as every other AI-built page.
2. **Sloppy execution.** Even an original direction reads as amateur if the spacing is arrhythmic, the type scale is ad-hoc, or the contrast fails.

This skill counters both with a four-step process: **commit → build → critique → refine**. The critique step is not optional — your unrendered mental image of a page is always more flattering than the actual pixels.

## Step 0 — Ground it

Before any visual decision, write one line each for: the concrete subject, its audience, and the page's single job. Every distinctive choice you make later must be traceable to these. Design ideas come from the subject's own world — its materials, tools, era, vernacular — not from "what websites look like".

If the user gave real content, design around it. If not, write the real copy FIRST, then design around that. Never design around lorem ipsum: placeholder text hides hierarchy problems and produces layouts that collapse when real words arrive.

## Step 1 — Commit to coordinates

Read `references/genres.md`. Then, before writing any code, write out an explicit choice for each of these eight axes:

1. **Genre** — a named design tradition from genres.md (or a justified hybrid). Committing to a coherent genre is the single strongest defense against averaging: experts execute a tradition; amateurs interpolate between all of them.
2. **Era / mood** — one adjective pair (e.g. "1970s technical manual", "quiet luxury", "early-web raw").
3. **Density** — airy, moderate, or dense, chosen for the content's actual volume.
4. **Palette** — 4–6 named hex values with roles (bg / surface / ink / accent / muted). State the temperature and where the accent is allowed to appear.
5. **Type pairing** — a display face with real character, a body face chosen for reading, optionally a mono/utility face. Name the exact fonts.
6. **Shape language** — corner radii, border weights, and shadow policy, one consistent rule each.
7. **Motion budget** — none, one orchestrated moment, or ambient. One well-placed moment beats scattered hover effects.
8. **Signature** — the one element this page will be remembered by. Spend all your boldness here; keep everything else disciplined.

Then run the **anti-average test**: for each axis ask, "would I have picked this exact thing for any generic prompt on this topic?" If yes, that axis is a default, not a decision — change it. Next read `references/anti-patterns.md` and check the plan against the blacklist. Any blacklisted item may survive only with a written justification tied to the brief.

## Step 2 — Build to the craft floor

The following are not stylistic choices; they are the difference between professional and amateur execution of ANY style. Violating them is a bug.

- **One spacing scale.** Pick a scale (e.g. 4px- or 8px-based) and derive every margin, padding, and gap from it. Arrhythmic spacing is the fastest "amateur" tell.
- **One type scale.** Define a ramp (e.g. 1.25 ratio) and use only its steps. Body text ≥16px, line-height ≈1.5–1.7 for body, tight (1.0–1.2) for display sizes. Use `clamp()` for fluid display sizes. Letter-spacing: slightly negative for large display type, positive for all-caps labels.
- **Hierarchy through weight and color, not just size.** A page whose hierarchy survives the squint test uses 2–3 text colors (ink, muted, faint) and 2–3 weights deliberately.
- **Tokens as CSS custom properties.** All colors, spacing steps, and type sizes as `--vars` in `:root`. This keeps the system honest and makes iteration cheap.
- **Accessibility floor:** contrast ≥4.5:1 for body text and ≥3:1 for large text and UI controls; visible `:focus-visible` states; full keyboard operability; `prefers-reduced-motion` respected. Experts treat this as invisible baseline, never as a feature.
- **Responsive to 375px** with relative units; anything wide scrolls inside its own container, never the page.
- **Copy is design material.** Active voice, specific over clever, buttons say what they do ("Save changes", not "Submit"), consistent nouns and verbs throughout, errors state what happened and how to fix it. Check copy against the verbal blacklist in anti-patterns.md.
- **Watch CSS specificity.** Section-level and element-level selectors silently cancel each other's margins/paddings; keep specificity flat and let tokens do the work.

## Step 3 — The critique loop

This step is mandatory and is where slop actually dies. After the first build:

1. **Render and screenshot** the page (desktop and ~375px mobile). If your environment can't screenshot, read the rendered DOM and audit the computed styles instead — but prefer pixels.
2. Read `references/critique-rubric.md` and **score the screenshot against all eight categories, honestly**. You are reviewing a rival studio's work and your reputation depends on finding the flaws. A first pass that finds nothing to fix is a failed pass, not a good design.
3. **Fix everything scoring ≤3**, re-render, re-score.
4. Repeat until no category scores ≤3. Two full passes minimum, even when the first looks good — the second pass catches what familiarity hid.

Do the planning and self-argument in your thinking; show the user the design once you believe it would survive the rubric.

## References

- `references/anti-patterns.md` — the visual and verbal slop blacklist. Read during Step 1, and again during Step 3's slop scan.
- `references/genres.md` — catalog of executable design traditions with concrete traits and font directions. Read during Step 1.
- `references/critique-rubric.md` — the eight-category scoring rubric with concrete checks. Read at Step 3.
