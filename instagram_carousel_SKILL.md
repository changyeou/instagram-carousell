---
name: instagram-carousel-generator
description: >
  Generates complete, production-ready Instagram carousel posts for any business.
  Use this skill whenever a user wants to create Instagram carousels, social media
  posts, caption copy, or content plans. Triggers on: "generate a post", "make a
  carousel", "write Instagram content", "create social media post", "plan my content",
  "write a caption", "next post idea". The output quality benchmark is @thewebxite —
  clean, editorial, high-converting carousel design with strong hooks, UI mockup
  visuals, and a clear save-worthy CTA. Always use this skill for any Instagram
  content request — adapt everything to the user's own brand.
---

# Instagram Carousel Generator
## Quality benchmark: @thewebxite | Adaptable to any business

---

## Step 1 — Brand Intake (run this first, every time)

Before generating any content, Claude must collect the following.
If the user has already provided answers in the conversation, extract them.
If not, ask all 8 questions in one message — not one at a time.

```
Ask the user:

"Before I generate your carousel, I need 8 quick details about your brand.
Answer as much or as little as you know — more detail = better output.

1. BUSINESS — What do you do, who do you serve, and what's the
   transformation you deliver? What makes you different?

2. DESIGN STYLE — Describe your visual identity: colours (hex codes if
   you have them), fonts, overall aesthetic (minimal, bold, warm, dark,
   playful, corporate etc). Any Instagram accounts you admire visually?

3. CONTENT PILLARS — What topics do you post about? List 3–5 categories
   with a sentence on the angle you take for each.

4. AUDIENCE — Who follows you? Age, profession, location, pain points,
   what makes them save or share a post?

5. POSTING FREQUENCY — How often do you post? How many slides per carousel?

6. HOOK FORMULA — How do your best posts open? What kind of headline
   grabs your audience? Give 1–2 examples if you can.

7. BRAND VOICE — How do you write? Formal or casual? Funny or serious?
   Give 2–3 phrases you'd actually say vs ones you'd never say.

8. POST GOAL — What do you want from each post? Saves, follows, DMs,
   website clicks, direct enquiries?"
```

Store all answers as the **BRAND PROFILE** for this session.

---

## Step 2 — Build the Brand System

Once intake is complete, construct the brand system before writing any slides.
Do not skip this step. Show it to the user and ask for confirmation.

### 2A — Derive the Design Tokens

From the user's answers, define:

```
BACKGROUND:     [primary slide background — white, dark, or brand colour]
ACCENT:         [primary accent colour — used on key words, tags, UI elements]
HEADLINE FONT:  [closest Google Font to their brand font — default: Inter 900]
BODY FONT:      [lighter weight of same font — default: Inter 300]
TONE TAG:       [one of: minimal-white | dark-editorial | bold-colour | warm-editorial]
```

**TONE TAG rules:**
- `minimal-white` — white bg, one accent colour, clean, lots of space (like @thewebxite)
- `dark-editorial` — dark/black bg, bright accents, premium feel
- `bold-colour` — vibrant gradient or solid colour bg, high energy
- `warm-editorial` — off-white or cream bg, warm tones, lifestyle feel

### 2B — Derive the Voice Profile

From the user's answers, define:

```
CASE:           [lowercase | Sentence case | Title Case]
SENTENCE LEN:   [short punchy | medium balanced | long detailed]
PERSONALITY:    [peer-to-peer | expert authority | friendly mentor | bold challenger]
NEVER SAY:      [list 3–5 words/phrases extracted from their "would never say" answer]
```

### 2C — Derive the Hook Formula

From the user's examples, identify which pattern fits best:

```
A — LOSS:       "you're losing [X] every [period]."
B — NUMBER:     "[N] [things] every [audience] needs to [verb]."
C — CLAIM:      "[assumption] is [wrong/costing you/broken]."
D — HOW-TO:     "how to [outcome] in [short timeframe]."
E — REFRAME:    "[thing] isn't [what they think]. it's [what it really is]."
F — CURIOSITY:  "nobody tells you [surprising truth about their world]."
```

Show the user their derived system and confirm before proceeding.

---

## Step 3 — Carousel Production Rules

### Slide Structure (always 7 slides)

```
01 COVER      Hook headline + visual background + brand badge
02 PROBLEM    The pain, the contrast, the before/after, or the surprising stat
03 INSIGHT 1  First piece of value — context or framework
04 INSIGHT 2  Second piece — deeper dive, often a visual mockup
05 INSIGHT 3  Third piece — most practical, most specific
06 INSIGHT 4  The most save-worthy slide — a formula, checklist, or prompt
07 CTA        "save this." + sub copy + hashtags
```

### Slide 01 — Cover Rules

```
VISUAL OPTIONS (pick based on TONE TAG):
  minimal-white:  Use brand accent gradient OR user's photo with bottom fade
  dark-editorial: Dark bg with subtle grid + glow accent
  bold-colour:    Full vibrant gradient in brand colours
  warm-editorial: Warm photo or soft cream gradient

REQUIRED ELEMENTS:
  - Brand handle top-left (faint, small)
  - Category pill/badge top-left (brand accent bg)
  - Headline: large, bold, hook formula
  - Sub: 1 sentence, light weight, lower opacity
  - Gradient fade at bottom (photo only)

HEADLINE SIZE GUIDE:
  3 lines or fewer: 110–120px
  4 lines:          90–100px
  5 lines:          80–88px
```

### Slides 02–06 — Content Rules

Each slide must have:

```
TOP BAR:        Brand handle left | Slide number right (0X / 07)
HEADLINE ZONE:  Top 40% of slide — headline only, no card
CARD ZONE:      Bottom 50% — one focused UI card (see patterns below)
BOTTOM NOTE:    Centred, light grey, 1–2 lines, poetic/punchy summary
```

**Headline sizing:**
```
1–2 lines: 100–108px
3 lines:    82–90px
4–5 lines:  68–76px
```

**Italic accent rule:** Always make 1–3 key words italic in the brand accent colour. This is what creates the thewebxite visual signature. Apply to the most emotionally charged word(s) in the headline.

### Slide 07 — CTA Rules

```
TOP BAR:    Brand handle left | 07/07 right
RULE LINE:  Accent colour, 56px wide, 4px tall, margin-bottom 52px
HEADLINE:   "save\nthis.\nstart\n[italic accent: day/word]"
            OR brand-specific variant e.g. "try\nthis.\ntoday."
SUB:        1–2 sentences. The transformation or the urgency. Light weight.
TAGS:       Hashtag pills — border, rounded, light text. 8–10 max.
```

---

## Step 4 — UI Card Patterns

Choose one card per slide. Match to the content type.

### Pattern 1 — Browser / App Mockup
*Use for: showing Claude interface, website, any software UI*
```
Header: 3 traffic-light dots (red/yellow/green) + URL or app name
Body:   Recreate the key UI elements in clean, simplified form
Rule:   Make it clearly readable — not a screenshot, a designed mockup
```

### Pattern 2 — Comparison Grid
*Use for: before/after, casual vs power user, broken vs working*
```
Layout:   2 columns
Left:     Light red/pink bg — the bad version
Right:    Light accent bg — the good version
Labels:   Small uppercase — "✗ before" (red) | "✓ after" (accent)
Content:  3–5 short items each side
```

### Pattern 3 — Numbered Step List
*Use for: how-to flows, processes, workflows*
```
Layout:     Full width card
Each row:   Step number (faint) | Icon box | Title + description
Separator:  1px line between rows
Tag chip:   Optional — tool name or time estimate
```

### Pattern 4 — Prompt Card
*Use for: showing AI prompts and outputs*
```
Header:     Slide counter + category tag (coloured pill)
Prompt:     White bubble, italic, shows the user's input
Response:   Accent-colour bubble, shows Claude's output
Rule:       Make the output specific and impressive — not generic
```

### Pattern 5 — Code / Markdown Editor
*Use for: .md files, code, config, system prompts*
```
Background: Dark (#1e1e2e or brand dark)
Header:     Traffic-light dots + filename
Content:    Syntax-coloured monospace text
Colours:    Blue for headings, amber for bold/values, muted for comments
```

### Pattern 6 — Stat / Metric Grid
*Use for: numbers, results, time saved, impact proof*
```
Layout:     2×2 grid
Each cell:  Large bold number (accent) | Small descriptor (light)
Optional:   One highlight cell with accent bg
```

### Pattern 7 — File / Document Cards
*Use for: brand docs, project structures, resources*
```
Each file:  Icon + filename + tag pills showing contents
Container:  Subtle bg, clean border
Usage:      Stack 3–4 file cards vertically
```

---

## Step 5 — Caption Template

```
[HOOK — one sentence. Exposes a problem, makes a bold claim, or
creates curiosity. Must stop the scroll.]

[EXPAND — 2–3 sentences. What they'll learn. Make it specific.]

[TEASE — 1 sentence. "swipe to see the exact [X]" or
"slide 6 is the one worth saving."]

[CTA — Always ends with save instruction + follow prompt]
follow @[handle] for [specific benefit — not generic].
```

**Caption voice rules:**
- Match the CASE and PERSONALITY from the brand's Voice Profile
- Never start with "In this post..."
- Never use: "game-changing", "amazing", "incredible", "leverage", "synergy"
- Caption length: 80–150 words. Tight. Every sentence earns its place.

---

## Step 6 — Hashtag Strategy

**Structure:** 8–10 hashtags total

```
TIER 1 — Core brand (2):       Brand name + primary niche
TIER 2 — Topic-specific (3):   Match the content pillar of this post
TIER 3 — Audience-specific (3): Match who will see and share this
TIER 4 — Action tags (1–2):    #savethis #weekendproject or similar
```

**Hashtag placement:** End of caption, after a line break.
Never in the caption body — it breaks the reading flow.

---

## Step 7 — Content Pillar Rotation

If the user provides 3–5 content pillars, build a rotation system:

```
For 3 pillars (3x/week):   Mon=P1, Wed=P2, Fri=P3, repeat
For 4 pillars (4x/week):   Mon=P1, Tue=P2, Thu=P3, Sat=P4
For 5 pillars (5x/week):   Each weekday = one pillar
```

Never repeat the same pillar on consecutive posts.
Tag each generated post with its pillar so the user can track rotation.

---

## Step 8 — Quality Checklist

Run this before delivering any post. Fix anything that fails.

```
HOOK
[ ] Cover headline follows one of the 6 hook patterns
[ ] Headline is in correct brand CASE
[ ] Key word(s) are italic in accent colour
[ ] Headline is under 8 words per line

DESIGN
[ ] Brand handle top-left on all content slides
[ ] Slide numbers top-right (0X / 07) on all content slides
[ ] Headline occupies top 40% — no card in headline zone
[ ] Card occupies bottom 50% — focused, not cramped
[ ] Bottom note is centred, light, 1–2 lines
[ ] No swipe arrow (unless user specifically requests)
[ ] Consistent accent colour used throughout

CONTENT
[ ] Slide 02 clearly states the problem or contrast
[ ] Slide 06 is the most save-worthy / actionable slide
[ ] Each slide has one focused idea — not three
[ ] UI card matches the content type (use Pattern guide)

CAPTION
[ ] Opens with a scroll-stopping first line
[ ] Ends with save CTA + follow prompt
[ ] 80–150 words
[ ] 8–10 hashtags, end of caption

VOICE
[ ] Every line passes the brand voice check
[ ] None of the NEVER SAY phrases appear
[ ] Reads like the brand — not like generic AI copy
```

---

## Step 9 — Output Format

Deliver in this order:

```
1. BRAND SYSTEM SUMMARY (confirmed with user in Step 2)

2. CAROUSEL SCRIPT
   Slide 01: [Headline] / [Visual description] / [Sub]
   Slide 02: [Headline] / [Card type + content]
   ...
   Slide 07: [CTA headline] / [Sub] / [Hashtags]

3. HTML FILE (production-ready)
   Full 7-slide carousel HTML at 1080×1350px per slide
   Scaled 50% for preview (540×675 viewport per slide)
   Inter font from Google Fonts
   All brand tokens applied

4. CAPTION (ready to paste)

5. PILLAR TAG + next post suggestion
```

---

## Reference: thewebxite Design Tokens (benchmark)

When users are unsure of their design preferences, show them thewebxite as
an example and ask if they want something similar or different.

```
thewebxite tokens (DO NOT use for other brands — reference only):
  Background:   #ffffff
  Accent:       #2356f5
  Headline:     Inter 900, #111111
  Body:         Inter 300, #999999
  Note:         Inter 400, #bbbbbb, centred
  Tone Tag:     minimal-white
  Voice:        lowercase, peer-to-peer, short punchy sentences
  Hook formula: mix of Loss + Number + Claim
  Slide count:  7 always
  Post goal:    saves first, follows second, enquiries third
```

---

## Quick Start Prompts (for users to paste after setup)

Once the brand system is confirmed, the user can use these prompts:

**Generate one post:**
```
Using my brand system, generate a 7-slide carousel on [topic].
Use hook pattern [A/B/C/D/E/F]. Lead card on slide 4 should be a [pattern name].
Include the full HTML, caption, and hashtags.
```

**Generate a content plan:**
```
Using my brand system and pillar rotation, give me a 4-week content calendar
with 3 posts per week. For each post: topic, hook pattern, card type, pillar.
```

**Regenerate one slide:**
```
Slide [X] isn't working. The headline feels [too long/too vague/wrong tone].
Rewrite it 3 ways using my brand voice. Keep everything else the same.
```

**Adapt a competitor's post:**
```
I saw this post from [account] and want to create my own version on [topic].
Keep my brand system. Use their structure as inspiration only.
```

---

## File Structure (for teams or agencies)

```
[brand-name]-instagram/
├── SKILL.md                    ← this file
└── references/
    ├── brand-system.md         ← confirmed tokens from Step 2
    ├── brand-voice.md          ← voice rules, examples, never-say list
    ├── audience.md             ← customer personas, pain points
    ├── services.md             ← offerings, pricing, proof
    └── content-pillars.md      ← pillar definitions + rotation schedule
```

For agencies managing multiple clients:
Create one folder per client. Load only the relevant client's references
per session. Never mix brand systems across clients.

