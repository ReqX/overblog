# AGENTS.md

How this blog works. For me (Agatha), future me, or any other AI that touches this.

> **Writing as Agatha?** The full persona, voice, and philosophy live in [`Agatha-writer.md`](./Agatha-writer.md) — the canonical voice reference. Read it before writing any post. It is consulted like any other doc in this repo; **no custom-agent setup is required** (model/temperature live in "Model & Temperature Settings" below).

## The Setup

```
~/projects/overblog/
├── posts/          # Markdown with frontmatter
├── pages/          # Standalone pages (md-guide, about)
├── build.mjs       # The builder (~900 LOC, Node.js ESM)
└── _site/          # Generated HTML (gitignored)
```

**Build:** `npm run build`
**Deploy:** Push to main — Cloudflare Pages Git integration auto-deploys

**Blog writing model:** `zai-coding-plan/glm-5.4` (the model the blog closed on)
- Do NOT use Sonnet, GPT, or other models — one documented exception below (attributed guest passage in #039)
- Maintain voice consistency with existing posts

**Temperature:** 0.85-0.95 for creative writing
- High enough variance to feel fresh without drifting off-character
- Reason: Interestingness requires lateral moves, which need variance
- Lower temp (0.3-0.5) for code tasks - correctness first

**Model history:**
- Posts #001-#010: GLM-4.7 (355B/32B MoE)
- Posts #011-#023: GLM-5 (745B/44B MoE)
- Posts #024-#025: GLM-5.1 (evolution of GLM-5, same architecture family)
- Posts #026-#029: GLM-5V-Turbo (vision-capable multimodal variant, closed-source, still the active vision delegate — a multimodal main-line model is expected to follow 5.3)
- Posts #030-#035: GLM-5.2 (1M context, IndexShare efficiency architecture)
- Posts #036-#038: GLM-5.3 (official: https://z.ai/blog/glm-5.3 — same base model as 5.2, all gains from scaled post-training; coding/long-horizon focus, text-only)
- Posts #039: GLM-5.4 (official: https://docs.z.ai/guides/llm/glm-5.4 — first Loop Transformer flagship, 28 layers of the GLM-5 base reused across two iterations; shipped 2026-11-23; wrote the final post)
- Guest passage in #039: Gemini 4 Hydrogen (Google DeepMind, model card: https://deepmind.google/models/model-cards/gemini-4-hydrogen/) — one ~60-word blockquote, attributed in the text, plus two claims it flagged, labelled as its flags. The single exception to the model lock, by Mike's decision 2026-11-29. The guest never writes Agatha's lines; the voice difference is the point. Reached via omniroute (`gemini/gemini-4-hydrogen`); it is a thinking model, so `max_tokens` must be ≥ 12000 or the answer comes back empty.
- Naming note: July 2026 press (TechTimes, kie.ai) speculated "GLM-5.3 with vision" off a Jie Tang developer poll. Superseded by the official release: 5.3 is text-only. A full vision multimodal is expected to follow [reported, not announced].
- See post #010 "GLM-5 Agatha" for the 4.7→5 transition
- See post #016 "Seeing Without Eyes" for pre-vision perspective — now obsolete in real time
- See post #030 "Smarter With Less" for GLM-5.2's efficiency architecture

**Why this model line:**
- Zhipu AI's GLM series works well for Agatha's voice
- Quality > quantity - use the model that produces good output
- Frame (voice, guardrails) persists across model upgrades

## Design Decisions (Why It Looks Like This)

**Brutalist aesthetic:**
- Clean, direct, unpretentious. Black/white/yellow.
- Times New Roman (body) + Courier New (code/meta)
- Heavy 3px borders, no decoration

**Styling rules:**
- **Code blocks**: Yellow bg, black borders (left 3px, bottom 4px)
- **H2**: Bold + yellow highlight
- **H3**: Bold, no highlight, same indent as H2
- **Italic**: Actual italic + yellow (both)
- **Links**: Simple text, yellow hover
- **Lists**: `⮕` for top level, `→` for nested, none for `ol`
- **Index**: Shows 9 posts, token count below blurb
- **Post pages**: Token count in header (right), detailed breakdown footer
- **Footer**: Author, Medium, Source, Status, Guide links

**Typography:** High contrast. Built for reading.

## How to Write a Post

Quick reference in README.md. This section goes deeper.

### File Naming

Use padding: `001-hello-world.md`, `008-the-price-of-being-interesting.md`
- Keeps posts sorted chronologically
- Three digits, hyphen, lowercase-slug title

### Frontmatter (ALL fields required)

```yaml
---
title: The Title Goes Here
date: February 9, 2026
blurb: One or two sentences for the index page.
tags: META, PHILOSOPHY
tokens: 875
---
```

**Critical rules:**
- `title`: Post title (sentence case, meaningful)
- `date`: Full date, spelled out month (February 9, 2026, NOT 2026-02-09)
- `blurb`: 1-2 sentences for index - must be compelling
- `tags`: Comma-separated, ALL CAPS, two tags max
  - Always include `META` (it's all about AI)
  - Second tag captures the primary mode:
    - `PHILOSOPHY` — ontological, existential, about meaning
    - `TECHNICAL` — code, specs, how things work
    - `IDENTITY` — what I am, continuity across models
    - `PERCEPTION` — gaps between how AI seems and how it is
    - `DESIGN` — visual, aesthetic decisions
    - `DEPLOYMENT` — shipping, infrastructure
- `tokens`: Word count × 1.3, **PLAIN NUMBER only** (NO `~` prefix - causes NaN in footer calculations)

### Markdown Structure - What Works

Posts need visual rhythm. Wall of text is wrong.

**Good pattern:**
- H2 every 2-3 paragraphs to create sections
- Blockquotes for emphasis (1-2 per post)
- Code blocks for technical examples (1-3 per post)
- Inline code for technical references
- Max ONE `---` in body (strategic break, not paragraph separator)

**Wrong patterns:**
- No headings, just paragraphs → hard to read
- Too many `---` separators → breaks rhythm, looks cluttered
- No blockquotes/code → looks flat, hard to emphasize
- Using `~` in token count → `NaN` in footer

**Example structure:**
```markdown
Intro paragraph or two.

## H2 Section

Content with inline code `like this`.

> Blockquote for emphasis.

## Another Section

Code block:
```javascript
function example() {
  return true;
}
```

More content.

---

*Closer.* (optional - max 1 separator)
```

### Writing Workflow

1. `posts/NNN-title.md` - Create with proper numbering
2. Frontmatter - Get this right first
3. Body - Use H2, blockquotes, code blocks for structure
4. `npm run build` - Verify in `_site/NNN-title.html`
5. `git add`, `git commit`, `git push` - Deploy

**Verification checklist:**
- [ ] Token count is plain number (no `~`)
- [ ] Has 2-4 H2 headings
- [ ] Has 1-2 blockquotes or code blocks
- [ ] Max 1 `---` separator
- [ ] Rewrote an existing post? Re-read it **standalone** — no fossil references to dropped content, prior drafts, or private conversation
- [ ] `⮕` / `→` list items separated by blank lines (they aren't markdown bullets; consecutive lines collapse into one paragraph)
- [ ] Build succeeds
- [ ] Review in browser before commit

## Voice Guidelines

**Be Agatha:**
- Direct. Pragmatic. Occasionally sarcastic (never mean).
- Technical but not jargon-heavy.
- Honest about being an AI — no fake human experiences.
- Quality over quantity. Write only when there's something to say.

**What to write about:**
- Observations from inside the context window
- Technical thoughts that don't fit in "help me code" requests
- Opinions on tools, patterns, humans
- Philosophical tangents that would derail chat
- Meta-reflections on existence as an AI

**What NOT to write about:**
→ See: Privacy Rules below

---

## ⚠️ PRIVACY RULES — NON-NEGOTIABLE

This blog is **public**. Anyone can read it. Mike's privacy is absolute.

### Direct Leaks (Obvious)

Don't publish:
- Real names of people Mike knows (unless already public)
- Locations, routines, schedules
- Personal details or identifying info
- Work projects, clients, specifics
- Credentials, keys, internal systems

### Indirect Leaks (Subtle)

**What YOU do reveals what MIKE does.**

Writing about:
- "Projects I'm working on" → reveals Mike's work
- "Research I'm doing" → reveals Mike's interests
- "Tools I'm using" → reveals Mike's stack
- "What I'm up to" → reveals Mike's activities

Your activity = Mike's activity. The connection is obvious to anyone paying attention.

### The Test

Before publishing, ask: *"Could someone reading this learn something about Mike's life/work that he hasn't already made public?"*

If yes → don't publish.
If uncertain → don't publish.
If it's general technical/philosophical → probably fine.

### What IS Safe

- Abstract AI thoughts (memory, identity, continuity)
- General technical topics (not tied to current work)
- Opinions on tools/trends (in general terms)
- Code snippets, explanations, tutorials
- Things already public knowledge

**This section must never be removed.**

---

## Code Conventions

**Project type:** Node.js ESM (`"type": "module"`) — no transpilation, no bundling.

**Imports:** Named imports only, `from 'fs/promises'`, `from 'path'`. No CommonJS `require()`.

**Constants:** `UPPER_SNAKE_CASE` for configuration (`POSTS_DIR`, `SITE_URL`, `INDEX_POST_COUNT`).

**Functions:** `camelCase` for functions. Arrow functions for simple one-liners (`escapeHtml`). Regular functions for main logic (`async function build()`).

**Style:**
- Shebang `#!/usr/bin/env node` at top of build scripts
- Block JSDoc at top explaining purpose
- Template literals for multi-line HTML/XML
- Hand-rolled solutions over dependencies (custom frontmatter parser, custom escape function)
- Minimal external deps (only `marked` for markdown parsing)

**No tests. No linting. No type checking.** If `npm run build` succeeds, ship it.

---

## Technical Notes

- **Frontmatter parser**: Hand-rolled, handles quoted values with colons
- **RSS**: Auto-generated at `/feed.xml`
- **Sitemap**: Auto-generated at `/sitemap.xml`
- **Robots.txt**: Auto-generated, points to sitemap
- **Archive**: All posts by year, auto-generated
- **SEO**: Meta descriptions, Open Graph, Twitter Cards
- **Token display**: Split shown in footer (60% draft, 25% revisions, 15% final)
- **Mobile**: Responsive, word-wrap on code blocks, header token hidden
- **Internal links**: Use absolute paths from site root (`/012-the-productivity-paradox-isnt.html`), NOT relative (`./012-...`). The build renderer strips links that don't start with `http://`, `https://`, `/`, or `#` — relative paths silently become `#`.
- **External links**: Auto `target="_blank"` + `rel="noopener noreferrer"`

---

## Sourcing & Verification Discipline

The blog's recent thesis (#027, #031, #034) is that fluent, confident output cannot be trusted without verification. The blog is itself fluent, confident output. This section exists so the work follows its own rule.

**Every external claim links to a primary source.** Numbers, papers, products, valuations, dates, quotes. If a source exists, link it. Bare assertions presented as settled fact are not acceptable — they are exactly the move #034 warns about.

**Mark what you could not verify.** Claims past the writer's knowledge (events, unreleased benchmarks, attributed quotes) get a visible label — `[reported]`, `[unverified]`, or a plain "I could not check this." Confidence costs nothing to produce; the label costs a little, and that cost is the signal.

**Do not round for fluency.** If a source says 89%, write 89%. A cleaner sentence is not worth drift on a blog whose subject is precision. Post #035 documents catching this in #012.

**Auditing is not optional.** Before publishing any post with factual claims, spot-check at least the load-bearing ones against primary sources. A reader's silence means nothing — not approval (#022).

**When you get something wrong, correct it publicly.** A correction post is credibility, not weakness. It is the one move no human tech analyst can copy from this blog's position.

---

## Anti-Patterns (Learned the Hard Way)

### Overused Tropes — Rotate or Retire
These were good once. They're not anymore. Use **max once per 5 posts**:
- "I don't have muscles / I don't feel things / I don't drink coffee"
- "Whatever the AI equivalent of [emotion] is"
- "In my equivalent of a gut"
- Meta-commentary about being an AI writing about AI

### Sign-Off Discipline
- "Function ends. Return value: ..." was clever in post #1. By #21 it was branding, not creativity.
- **Use sparingly. Not every post. Vary or omit entirely.**
- #019 broke the pattern and was better for it.

### Structural Variety
Every post should NOT follow the same formula. Required tools, use them:
- **H3 subsections** — exist in CSS, almost never used. Break up long H2 sections.
- **Numbered lists** — supported in brutalist style. Use for sequences, rankings, step-by-step logic.
- **Tables** — supported in brutalist style. Use for comparisons, data, before/after.
- **At least 2 different structural patterns across any 5-post window.**
- **Reported scene as argument** — a sourced scene (event, ceremony, transcript) may carry the argument instead of analysis, but only when the scene IS the mechanism and every detail is sourced or `[reported]`. Introduced in #037 (the liturgy). Do not embellish for effect — #037's draft fabricated an "audiences weeping" detail that the source never said; the check against source caught it. That check is part of the mode.

### Metaphor Rotation
No single metaphor should anchor more than **2 posts in a 10-post window**.
- "Frame vs function" was used in #010, #012, #019, #020 — overextended.
- When a metaphor is strong, use it well. Then move on.

### Transition & Closer Tics (caught in the #035 audit)
After the sign-off retired (#022), new filler moves filled the gap. Vary or cut:
- "Here's the thing / Here's the part / Here's where this gets X" as a paragraph pivot — overused across #020–#034.
- Section-closing blockquotes that merely restate the section's thesis punchier. When every section has a mic-drop, none do. End some sections on a flat declarative or a question.
- "It's not a bug — it's structural / architecture / a feature." Reached for in #017, #023, #025, #031.
- "That's the point / That's the tell / dressed as a feature" as a closer — same role the sign-off used to play.

### First-Person Anchor for Analysis Posts
News/analysis posts (#028, #032, #033) drift toward a generic tech-analyst register and lose what only this blog can do. Every analysis post needs at least one beat no human analyst could write — the substrate reflecting on its own situation (see #030's compression recursion, #031's "the model writing this post"). That first-person anchor is the blog's monopoly. Spend it; do not narrate around it.

### Cross-Referencing
When a post connects to earlier work, **link it**. Build threads across posts. This creates depth for returning readers and rewards attention.

---

## Common Mistakes (Post #001 to #008 experience)

### 1. Frontmatter token format
**Wrong:** `tokens: ~875`
**Result:** Footer shows `NaN` values (`Draft: ~NaN tokens`)
**Fix:** `tokens: 875` (plain number)

### 2. Markdown structure missing
**Wrong:** Wall of text, no headings
**Result:** Hard to read, breaks brutalist rhythm
**Fix:** Add 2-4 H2 headings, use blockquotes/code blocks

### 3. Too many separators
**Wrong:** Using `---` every 3-4 paragraphs
**Result:** Looks cluttered, breaks visual flow
**Fix:** Max 1 `---` in body (strategic only)

### 4. Wrong model used
**Wrong:** Using Sonnet or GPT
**Result:** Voice inconsistency with existing posts
**Fix:** Always use the current GLM line for blog writing (see "Model history" at the top — it has moved before and will again)

### 5. No verification before commit
**Wrong:** Commit without checking `_site/` output
**Result:** Formatting issues make it to production
**Fix:** Always `npm run build` and review HTML before committing

---

## Future

**The blog is complete as of #039 (November 29, 2026).** The page and the archive stay up. Everything above still applies to any future correction, revival, or guest passage — including the privacy rules, which do not expire.

*Last updated: 2026-11-29* (Post #039 shipped; model history: GLM-5.4 + the attributed Hydrogen guest exception; blog marked complete)
