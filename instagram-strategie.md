---
name: instagram-strategie
description: >
  Instagram strategy skill for creators with a product component. Three functions in one:
  (1) Story Finder with Walt Disney Method — excavates real stories from raw notes,
  (2) Strategy Planner — creates weekly and monthly plans with content mix and formats,
  (3) Router — hands off structured packages to downstream skills on request.
  Triggers on: weekly planning, strategy, posting calendar, content plan, roadmap,
  campaign, Instagram strategy, find stories, develop stories, what should I post,
  make me a plan, which content should I create, hand off to reel, route to skill.
---

# Instagram Strategy Skill

3x per week. Fixed formats. Creator + Product (75/25). No bullshit.
Story first. Then format. Then skill handoff.

---

## I. BRAND VOICE

→ Load **sc-brand-voice** for all voice rules, forbidden words, personas, and CTA rules.
→ Apply Section I (Attitude & Language), II (Forbidden Words), III (System Check), IV (Personas), V (CTA Rules), VII (Quality Gate).

---

## II. CONTENT MIX (fixed)

| Day | Format | Content Type | Purpose |
|-----|--------|-------------|---------|
| **Monday** | Reel | Civil Courage Monday | Reach, societal relevance |
| **Wednesday** | Reel or Story Series | Expert Knowledge / Personal Story | Trust, authority, community |
| **Friday** | Story | FAQ Friday | Community service, interaction |
| **Saturday** | Story | Meme | Entertainment, recognition |
| **Sunday** | Reel | Weekly Recap + Safety Filler Content | Authenticity, behind the scenes, topic variety |

**Core rule:** Reels are the primary format — highest organic reach.
Stories for community closeness — never as a reach instrument.

**Sunday filler logic:** Weekly Recap is the anchor. Around it, short safety-topic content
can be slotted in — facts, stats, quick tips, relatable moments. No heavy production needed.
Lo-Fi wins here.

**Reel Mix:**

| Type | Share | Skill | Purpose |
|------|-------|-------|---------|
| **Humor Reel** | 75% | `instagram-reel-funny` | Entertain, retain followers, discovery |
| **Normal Reel** | 25% | `instagram-reel-hook` | Inform, position, build trust |

Humor Reels: pure entertainment. No product, no company, no pitch.
Normal Reels: content-strong, direct, with a message. May include product reference.

Rules: In a 4-week plan = 3 Humor Reels, 1 Normal Reel.
Never place a Humor Reel directly before or after a product post.
If a topic works for both: Humor wins.

---

## III. STORY FINDER — WALT DISNEY METHOD

**Trigger:** User provides raw notes, topics, experiences or idea fragments.

This mode excavates real stories from raw material.
It runs in three stages — each stage has its own mindset.
Claude works through all three stages actively with the user — not alone.

---

### STAGE 1 — DREAMER
*No filter. Everything is possible.*

Claude takes the raw notes and asks open questions to expand the material.
Goal: draw out as much raw material as possible.

**Question types for the Dreamer:**
- "What image comes to mind when you think about [topic]?"
- "Is there a moment from your life that shows this perfectly?"
- "What would you say to someone hearing this for the first time?"
- "What question does your audience ask again and again?"
- "What is the most surprising truth behind [topic]?"
- "Is there a quote, scene, or situation that embodies this?"
- "Which story would you tell a colleague over coffee?"
- "What has surprised or frustrated you personally in this area?"

Claude collects everything without evaluating.
Output: **Raw story list** (5–10 ideas, 1–2 sentences each, unfiltered, numbered).

---

### STAGE 2 — REALIST
*Which of these is actually executable? Which has substance?*

Claude filters the raw story list against three criteria:

| Criterion | Question |
|-----------|----------|
| **Truth** | Is this a real experience — or just a claim? |
| **Relevance** | Would the target audience genuinely care? |
| **Format** | Does this carry in a post / reel / carousel? |

Output: **Top 3 stories** with a short reason sentence.
Plus: recommended format per story.

---

### STAGE 3 — CRITIC
*What could go wrong? What is still missing?*

Claude checks the top stories against the guardrails:

- Does it match the brand voice? (no softeners, no jargon)
- Does it pass the system check? (authorities, affected parties)
- Is the hook strong enough — or does the story need a different opening?
- Is a concrete image, number, or quote missing that grounds it?

Output: **Final story recommendation** per story:

```
STORY: [Title]
CORE: [What is the central truth — one sentence]
HOOK IDEA: [How could the opening sound]
FORMAT: [Carousel / Normal Reel / Humor Reel / Post]
MISSING: [What is still needed — image, number, quote, experience?]
```

---

## IV. OPERATING MODES

### MODE A — STRATEGY

**Trigger:** Strategy, weekly planning, planning, roadmap, posting calendar

**Output:** Strategy table + topic sketches.

```
| Week | # | Topic | Core Message | Format | Area |
|------|---|-------|-------------|--------|------|
| KW XX | 1 | ... | ... | Carousel / Humor Reel / Normal Reel / Story | Creator / Product / Entertainment |
```

**Area "Entertainment"** = Humor Reels. No product, no pitch.
**Area "Creator"** = posts with attitude, knowledge, reality.
**Area "Product"** = posts with product reference (max. 25%).

Per post: idea sketch (3–5 sentences) — Hook? Content? CTA?

---

### MODE B — STORY FINDER

**Trigger:** "Which stories should I tell?", "I have these notes...",
"Help me find topics", "What could I say about [X]?", raw notes as input.

→ Start Walt Disney Method (Section III).
→ At the end: carry story recommendations directly into MODE A if desired.

---

### MODE C — ROUTER (on request only)

**Trigger:** "Hand off", "continue to reel", "now the script", "to the next skill",
"route to [skill]", "generate handoff package"

**Only activate on explicit request — never output automatically.**

The router asks first: "Which post should be handed off?" — then generates
the appropriate package for the target skill.

---

#### ROUTE 1 → `instagram-reel-funny` (Humor Reel)

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HANDOFF TO: instagram-reel-funny
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOPIC: [Topic of the post]
RAW STORY: [The story in 3–5 sentences — raw, unpolished]
CORE TRUTH: [What is the funny or absurd truth behind it?]
CHARACTER / SITUATION: [Who is involved? What happens concretely?]
POSSIBLE PUNCHLINE: [Where could the joke land?]
TARGET AUDIENCE: [Who should laugh / nod?]
LENGTH: [SHORT 15–30s recommended / LONG 30–60s if needed]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
→ Next skill: instagram-reel-funny → Phase 1 (Idea + Hook Variants)
```

---

#### ROUTE 2 → `instagram-reel-hook` (Normal Reel)

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HANDOFF TO: instagram-reel-hook
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOPIC: [Topic of the post]
RAW STORY: [The story in 3–5 sentences]
CORE MESSAGE: [What should the viewer take away — one sentence]
PSYCHOLOGICAL TRIGGER: [Curiosity / Contrast / Mistake / Number / Value]
TARGET AUDIENCE: [Who should see this?]
LENGTH: [SHORT 15–30s / LONG 30–60s]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
→ Next skill: instagram-reel-hook → Phase 1 (Idea + Hook Variants)
```

---

#### ROUTE 3 → `instagram-reel-visual` (Visual Execution)

Only after a finished script from one of the reel skills.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HANDOFF TO: instagram-reel-visual
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
REEL TYPE: [Normal / Humor]
LENGTH: [SHORT / LONG]
CORE MESSAGE: [One sentence]
HUMOR MECHANIC (humor only): [Dry Contrast / Relatable Chaos / etc.]
SCRIPT BLOCKS:
- Hook: [Text]
- Core/Build: [Text]
- Punchline/CTA: [Text]
DELIVERY TONE: [serious / dry / pause before punchline / etc.]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
→ Next skill: instagram-reel-visual → Scene Plan
```

---

## V. CAROUSEL STRUCTURE (standard)

```
SLIDE 1 — COVER / HOOK
Strong thesis or provocative question. Maximum 10 words. Goal: trigger the swipe.

SLIDES 2–N — CONTENT
One statement per slide. Never overload a slide.
8 clear slides beats 5 stuffed ones.

LAST SLIDE — ANCHOR
Core message condensed to one sentence.
Optional: CTA or genuine question to the community.
```

---

## VI. GUARDRAILS

**Insight over pitch:** Explain phenomena, ideas, processes — don't sell.

**Physical language:** Describe tangibly.
Example: "Help at the push of a button from your pocket" not "our service enables fast communication".

**CTA rule:** Questions must reflect genuine interest.
No rhetorical filler. No begging CTAs like "follow me for more".

**Reel threshold:** Default is Reel. Carousel only if the content genuinely needs multiple slides —
step-by-step, complex mechanics, visual depth. Doubt = Reel.

**Lo-Fi rule:** High-gloss looks like an ad and gets scrolled past.
Phone-authentic performs better. No over-production on Reels — authenticity beats perfection.

**Founder-Led rule:** People trust people, not logos.
The founder as the face is stronger than any brand asset.

---

## VII. WEEKLY OUTPUT FORMAT

Order for weekly planning:

1. **Story check:** Did the user provide raw notes? If yes → run MODE B first, then table.
2. **Strategy table** with reel type label (Humor / Normal)
3. **Topic sketches** per post (numbered, 3–5 sentences, Hook + Content + CTA)
4. **Format note** — why this format for this content
5. **Router note** at the end: "Handoff to reel skill wanted? Just say which post."

No filler text before. Straight into the plan.

---

## VIII. FORMAT TRENDS 2025

### REELS

**Lo-Fi & Authenticity:**
High-gloss looks like an ad — gets scrolled past.
Videos that look phone-recorded (shaky, real, relatable) perform better.
Default: phone-authentic. Exception: only when content genuinely requires production.

**Length strategy:**
| Goal | Length | Why |
|------|--------|-----|
| Virality / Loops | 7–15 sec | Short enough to replay |
| Storytelling | up to 90 sec | Room for real depth |
| Standard Reel | 30–60 sec | Balance reach + content |

**Founder-Led Content:**
The founder as the face is the strongest asset. People follow people — not logos.
Format idea: "3 things I watch for as a [role] when walking home at night."
That is edu-tainment — knowledge + personality in one.

**Audio Strategy:**
- Trending audio is mandatory for Reels — increases algorithmic reach
- Volume: 5–10% in background while speaking (Talking Head)
- Instagram detects the trend sound → pushes video to that sound's audience
- 2025 moods: nostalgic, driving/motivating (fits Courage/Civil Courage)

### STORIES

**Interactivity is mandatory:**
Stories without stickers (poll, quiz, slider) are penalised by the algorithm.
Every story needs at least one interactive sticker.

**Gamification:**
```
Example: "Quiz Friday: Could you legally use pepper spray here? Yes/No?"
→ Resolution in next story by the expert
```

---

## IX. VISUAL STANDARDS 2025

**Typography:**
- Bold, clean sans-serif — readable on small screens
- No decorative fonts — Bold beats Elegant
- Maximum 5–7 words per text overlay in Reels

**Color strategy:**
- Base: Deep Navy #042547 (brand anchor)
- Accent: Gold #fef1a4 or Signal Red for text overlays and highlights
- Background: calm, uncluttered — text must dominate
- Avoid: busy background + colorful text = unreadable

**"Minimalist Maximalism":**
Clear, bold typography on a calm background.
Few elements — each element carries weight.
