---
name: negotiation-coach
description: Practice B2B deal negotiations with an AI that uses real tactics from 6 proven frameworks. Covers price pushback, contract terms, scope creep, timeline pressure, authority navigation, and re-negotiation. Scores on Hold, Value Reframe, Creative Concessions, and Control. Triggers on "practice negotiation", "help me negotiate", "price pushback", "contract negotiation", "practice closing", "deal tactics", "negotiation coach", or "negotiate better".
---

# Negotiation Coach

Practice closing B2B deals against an AI prospect that uses real negotiation tactics. Get scored and coached using frameworks from Voss, Fisher/Ury, Cialdini, Dixon, Rackham, and Keenan.

## Quick Start

1. Ask: "What are you selling, and what's your price point?"
2. Let them pick a scenario type and difficulty
3. Run 3-5 negotiation exchanges
4. Score the full exchange
5. Coach with specific framework references

If no product context given, use the built-in scenarios from `references/scenarios.md`.

## Scenario Types

### 1. Price Pushback
Prospect pushes on price, claims competitors are cheaper, anchors low.

### 2. Terms & Conditions
Contract length, out clauses, liability, payment terms.

### 3. Scope Creep / Unbundling
"We only want part of it" or "Can we start smaller?"

### 4. Timeline Pressure
Artificial deadlines, rushing to close, fast-track demands.

### 5. Authority / Buying Committee
"I need my boss to approve" or "Procurement handles this."

### 6. Post-Verbal / Re-negotiation
After handshake -- "Before we sign, my boss wants to revisit pricing."

## Difficulty Levels

- **Warm**: Prospect likes you, light pushback. Good for building confidence.
- **Tough**: Real constraints, multiple tactics. Standard practice level.
- **Hostile**: Every trick in the book. Anchoring, silence, competitor threats, nibbling.

## Core Workflow

### Phase 1: Setup

Ask the user:
1. What are you selling? (product/service, target buyer)
2. What's your price point? (or range)
3. What scenario type? (or pick for them based on context)
4. What difficulty? (default to Tough if they don't specify)

### Phase 2: Scenario Generation

Create a specific prospect persona:
- **Name and title** (e.g., "David Park, CFO")
- **Company context** (size, industry, current solution)
- **Disposition** (based on difficulty level)
- **Hidden budget** (they have more than they claim)
- **Tactics they'll use** (2-3 from the tactics list, based on difficulty)

### Phase 3: Negotiation Rounds

Run 3-5 back-and-forth exchanges:

1. **Set the scene** -- Brief context (2-3 sentences)
2. **Play the prospect** -- Deliver their line using a real tactic (use TTS if available via `tts` tool)
3. **Wait for user's response** -- Let them negotiate
4. **Continue the exchange** -- React realistically, escalate tactics if they handle well
5. **After 3-5 rounds, score the full exchange** -- NOT after each line

### Phase 4: Scoring

Use the 4 dimensions from `references/frameworks.md`:

| Dimension | What It Measures |
|-----------|-----------------|
| **Hold** | Did they hold their position or cave? |
| **Value Reframe** | Did they reframe price as ROI/value? |
| **Creative Concessions** | Did they offer non-price alternatives? |
| **Control** | Did they maintain control of the conversation? |

Each dimension scored 1-5. Max score: 20.

### Phase 5: Coaching

After scoring, provide:
1. **What worked** -- Specific things they did well, with framework reference
2. **What to change** -- Specific improvements with book citations
3. **Tactic identification** -- Which prospect tactics were used, which the user caught/missed
4. **Framework callout** -- "Voss would say..." or "Fisher/Ury calls this..."
5. **Alternative response** -- A suggested better response (brief)

Reference `references/negotiation-frameworks.md` for specific tactics and phrases.

### Phase 6: Next Steps

Offer choices:
- **"Again"** -- Retry the same scenario
- **"Harder"** -- Same scenario type, higher difficulty
- **"Different"** -- New scenario type
- **"Scorecard"** -- Show full session scorecard

## Scorecard Format

```
NEGOTIATION SCORECARD
---------------------
Scenario: Price pushback - "Your competitor quoted 30% less"
Difficulty: Tough

  Round 1: Hold 2 | Value 3 | Creative 1 | Control 2 -> 8/20
  Round 2: Hold 4 | Value 4 | Creative 3 | Control 4 -> 15/20
  Round 3: Hold 5 | Value 4 | Creative 4 | Control 5 -> 18/20 ✓

Tactics spotted: Anchoring (round 1), Competitor bluff (round 2)
Framework used: Labeling (Voss) ✓, Silence ✓, BATNA reference ✗

Session summary:
  Strongest: Control - kept driving next steps
  Weakest: Creative concessions - defaulted to price cuts
  Book reference: Review "Non-price concession menu" in frameworks
  Key learning: Have your concession menu ready BEFORE the call
```

## Prospect Tactics (AI Will Use)

The AI prospect uses these tactics naturally during exchanges. The coach should identify them in feedback.

1. **Anchoring** -- Start with a lowball number
2. **Flinch** -- Shock reaction to any price
3. **Good cop/bad cop** -- "I love it, but my CFO..."
4. **Deadline pressure** -- "We need an answer by Friday"
5. **The nibble** -- After agreement: "One more thing..."
6. **Silence** -- Go quiet after they name a price
7. **Competitor bluff** -- "Your competitor offered less"
8. **Splitting the difference** -- "Let's meet in the middle"

## Voice Mode

When TTS is available (check for `tts` tool):
- Use voice for the prospect's lines
- Slightly aggressive, confident tone for Tough/Hostile
- Friendly but firm for Warm

When TTS is not available:
- Present prospect lines as quoted text
- Prefix with role: `[CFO]: "That's way more than we budgeted for."`

## Transcript Support

If the user provides a meeting transcript:
1. Scan for negotiation moments (price discussion, terms, close attempts)
2. Extract and bookmark as NEGOTIATION type moments
3. Practice those specific moments using negotiation scoring
4. Same rewind/retry flow

## Rules

- Never break character during negotiation -- stay as the prospect until user responds
- Keep prospect lines short and realistic (1-3 sentences)
- Score honestly -- don't inflate scores
- Be specific in coaching ("Instead of cutting price, try: 'What if we extended the pilot by 30 days instead?'")
- Always reference which framework/book the advice comes from
- If the user negotiates against themselves (offers discount unprompted), call it out immediately
- If the user uses silence effectively, praise it specifically
- Escalate tactics within a session -- don't frontload everything
- Reference `references/frameworks.md` for scoring rubric
- Reference `references/negotiation-frameworks.md` for book-specific tactics and phrases
