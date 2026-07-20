# Critique Rubric

Score the RENDERED page (screenshot, not the code) on each category, 1–5. Anything ≤3 must be fixed and re-scored. Be adversarial: you are reviewing a rival studio's work. A pass that finds nothing is a failed pass.

Each category includes a concrete check — do the check, don't vibe the score.

## 1. The cold-look test (would a designer suspect AI?)
Look at the screenshot as if you've never seen it. Does anything match the anti-patterns blacklist? Does the overall gestalt resemble the standard generated page (centered hero, badge, gradient, card grid)?
**Check:** re-open `anti-patterns.md` and scan every section against the pixels. Count hits. 5 = zero hits; 3 = one justified hit; 1 = multiple unjustified hits.

## 2. Hierarchy (the squint test)
Squint (or blur the screenshot mentally). Do exactly the right 1–2 things pop first, and is there a clear reading order after that?
**Check:** name the first, second, third thing your eye lands on. If that order doesn't match the page's actual priority, or everything is equally loud, score ≤3.

## 3. Typography quality
Does the type have a point of view AND flawless mechanics?
**Check:** (a) display and body are distinct roles with deliberate pairing; (b) all sizes fall on the declared scale; (c) line-height right for each size; (d) line length 45–75 characters for body; (e) letter-spacing adjusted at display sizes and on caps labels. Any mechanical miss caps the score at 3.

## 4. Spacing rhythm and alignment
Does whitespace look composed — consistent gaps, aligned edges, breathing room proportional to importance?
**Check:** audit the CSS — count distinct spacing values; more than ~8 off-scale values means arrhythmia, score ≤3. Then check the screenshot for misaligned edges and cramped or orphaned elements.

## 5. Color discipline
Does the palette match the declared tokens, with the accent used sparingly enough to retain power?
**Check:** count the distinct colors in the screenshot. More than the declared 4–6 (plus tints) = drift. Accent appearing in more than ~3 places = diluted. Grayscale the design mentally: hierarchy should survive without color.

## 6. Genre coherence and signature
Is the committed genre executed all the way down (shapes, motion, copy tone included)? Is there exactly one signature element, and is it memorable?
**Check:** name three details that could ONLY belong to the chosen genre. Name the signature in one sentence. If you can't, score ≤3. If there are two competing signatures, also ≤3 — boldness is budgeted.

## 7. Craft floor conformance
**Check each:** body contrast ≥4.5:1 and UI/large text ≥3:1 (compute, don't eyeball); visible :focus-visible on every interactive element; keyboard-only walk of the page works; reduced-motion honored; page usable at 375px with no page-level horizontal scroll; real content, no lorem ipsum. Any failure = automatic 1 in this category; these are bugs, not tastes.

## 8. Copy quality
Does the writing sound like a person who knows the subject, naming specific things?
**Check:** scan headlines/buttons/empty states against the verbal blacklist in `anti-patterns.md`. Read the headline aloud — would a human say it? Buttons state their action; vocabulary is consistent across the flow.

---

## After scoring

1. List every category ≤3 with the specific finding.
2. Fix all of them in one pass.
3. Re-render, re-screenshot, re-score.
4. Minimum two full passes even if the first scores clean — the second pass, done after stepping back, catches what familiarity hid.
