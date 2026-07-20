# The Slop Blacklist

Every item below is a documented AI-design tell — patterns that appear so often in generated UIs that design-literate viewers recognize them instantly. None is banned absolutely; each is banned **as a default**. An item may be used only if your written plan justifies it from the brief's specific subject, and "it looks clean" is not a justification.

## Visual anti-patterns

### Typography
- **Inter, Roboto, Open Sans, Lato, or system-ui as the only typeface.** These are fine utility faces, but as the entire identity they are the strongest single AI tell.
- **Gradient-filled headline text.**
- **A characterless geometric sans for display AND body** with no contrast between the two roles.

### Color
- **Purple-to-blue (violet/indigo) gradients**, especially as hero backgrounds or on buttons.
- **The cream default:** warm off-white (~#F4F1EA) + high-contrast serif + terracotta accent, applied regardless of subject.
- **The dark default:** near-black background + single acid-green or vermilion accent.
- **The SaaS dark mode:** navy-to-black with glowing blue/purple edges and blurred gradient "orbs" floating behind content.
- **Floating blurred gradient blobs** as background decoration anywhere.

### Layout
- **Three-card feature row** (icon, bold title, two lines of text) × 3, centered.
- **2×2 or bento-box card grids** as the answer to "how do I show features".
- **Centered hero: pill badge ("✨ Now with AI") → huge headline → subhead → two buttons.** The most common generated layout on the internet.
- **Big number + small label stat blocks** in a row (98%, 10k+, 24/7) — only valid when the numbers are real and load-bearing.
- **Broadsheet default:** hairline rules, zero radius, dense newspaper columns applied to a non-editorial subject.
- **Numbered section markers (01 / 02 / 03)** where order carries no meaning.

### Effects
- **Glassmorphism** (frosted translucent cards) without a reason the content behind must show through.
- **Uniform soft shadow + uniform 8–16px radius on every card** — shadow and radius applied as texture instead of as elevation logic.
- **Emoji as feature icons.**
- **Sparkline / fake mini-chart widgets** as decoration with invented data.
- **Colored side accent borders** on cards/quotes as the only differentiation device.
- **Scattered hover animations everywhere** instead of one orchestrated moment.

## Verbal anti-patterns (copy slop)

Phrases that mark copy as generated. Never use in headlines, buttons, or body:

- "Unleash / Unlock the power of …"
- "Seamlessly …", "Effortlessly …"
- "Elevate / Empower / Supercharge / Revolutionize / Transform your …"
- "Built for the modern …"
- "All-in-one platform / solution"
- "Take your X to the next level"
- The triadic staccato headline: "Fast. Simple. Secure."
- "Trusted by thousands / industry leaders" (unless literally true with evidence shown)
- "Say goodbye to X, say hello to Y"
- Vague benefit nouns with no referent: "insights", "solutions", "experiences" standing alone

Instead: name the specific thing the product does, in the user's vocabulary, with a verb a human would say out loud.

## How to apply this list

1. During planning (Step 1): scan the plan against every section; any hit gets rewritten or explicitly justified in one sentence tied to the brief.
2. During critique (Step 3): scan the rendered screenshot again — slop patterns sneak back in during coding even when the plan was clean.
