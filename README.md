# Negotiation Coach 🤝

Practice B2B deal negotiations with AI prospects that use real tactics against you. Built as an [OpenClaw](https://github.com/openclaw/openclaw) skill.

## What it does

- **Real negotiation tactics** -- AI prospect uses anchoring, flinching, silence, competitor bluffs, nibbling, and deadline pressure
- **Framework-based coaching** -- feedback references specific techniques from Voss, Fisher/Ury, Cialdini, Dixon, Rackham, and Keenan
- **6 scenario types** -- price pushback, contract terms, scope creep, timeline pressure, authority navigation, re-negotiation
- **3 difficulty levels** -- Warm (light pushback), Tough (real constraints), Hostile (every trick in the book)
- **Rewind & retry** -- practice the same negotiation until your response is automatic
- **Performance tracking** -- scored on 4 dimensions after each exchange, logged to Google Sheets for trend analysis

## Scoring Dimensions

Each negotiation exchange is scored 1-5 on:

- 💪 **Hold** -- did you hold your position or cave under pressure?
- 💰 **Value Reframe** -- did you reframe price as ROI and cost-of-inaction?
- 🎁 **Creative Concessions** -- did you offer non-price alternatives, or just cut price?
- 🎯 **Control** -- did you maintain control and set next steps?

## Setup

### Prerequisites

- [OpenClaw](https://github.com/openclaw/openclaw) installed
- Google Sheet for performance tracking (optional but recommended)
- `gog` CLI configured for Google Sheets access ([gogcli.sh](https://gogcli.sh))

### Install

**Option A: Let your agent do it**

Paste this to your OpenClaw agent:

> Install this skill: https://github.com/hiramv/negotiation-coach

Your agent will clone it, set it up, and you're ready to practice. Done.

**Option B: Manual install**

1. Copy the `negotiation-coach` folder to your OpenClaw skills directory:
   ```bash
   cp -r negotiation-coach ~/clawd/skills/
   ```

2. (Optional) Create a Google Sheet for tracking and tell your agent the sheet ID. The agent will auto-create headers and log scores after each session.

## Usage

### Quick start (no transcript needed)

Tell your OpenClaw agent:

> "I want to practice negotiation. I sell [your product] at [your price point] to [your buyer persona]."

The agent will:
1. Create a prospect persona with specific negotiation tactics
2. Run 3-5 rounds of back-and-forth negotiation
3. Score your performance on all 4 dimensions
4. Coach you using proven frameworks
5. Track improvement over time

### With a real transcript

> "Here's a transcript from my last sales call. Help me practice the negotiation moments."

Paste or upload a transcript from any platform (Fireflies, Zoom, Otter, Gong, Google Meet, or plain text). The agent will find the negotiation moments and let you practice those specifically.

### Pick a scenario

> "Practice price pushback on Hostile difficulty"

Or just say "practice negotiation" and the agent will walk you through scenario and difficulty selection.

## Built-in Scenarios

Three ready-to-use personas if you don't have your own product context:

- **David Park, CFO** (Tough) -- squeezes vendors on price, uses anchoring and competitor bluffs
- **Sarah Chen, VP Ops** (Warm) -- your champion who needs help navigating internal approval
- **Marcus Webb, Procurement** (Hostile) -- professional negotiator who uses every tactic in the book

## What the AI Prospect Does

The AI doesn't push back randomly. It uses real negotiation tactics that buyers actually use:

| Tactic | What it looks like |
|--------|-------------------|
| **Anchoring** | Starts with a lowball number |
| **Flinch** | Exaggerated shock at your price |
| **Good cop/bad cop** | "I love it, but my boss..." |
| **Competitor bluff** | "Your competitor quoted less" |
| **Silence** | Says nothing after you name your price |
| **The nibble** | Asks for extras after agreeing on price |
| **Deadline pressure** | "We need an answer by Friday" |
| **Splitting** | "Let's meet in the middle" |

The coach identifies which tactics were used and whether you caught them.

## Voice Mode

If your agent has TTS available (e.g., ElevenLabs), the prospect speaks their lines out loud for more realistic practice.

## Customization

### Prospect personas

Describe any buyer persona and the agent builds a negotiation scenario:
- Industry, role, budget authority
- Disposition (friendly, tough, hostile)
- Specific tactics and hidden constraints

### Your own concession menu

The coach will help you build a non-price concession menu -- things you can offer that cost you little but mean a lot to the buyer:
- Extended onboarding / implementation support
- Executive business reviews
- Priority support tier
- Extra seats / locations
- Custom reporting
- Payment terms flexibility

## File Structure

```
negotiation-coach/
├── SKILL.md                              - Core workflow and practice mode
├── README.md                             - This file
└── references/
    ├── frameworks.md                     - Scoring rubric, tactics, concession menu
    ├── negotiation-frameworks.md         - Detailed frameworks from 6 books
    └── scenarios.md                      - Built-in practice scenarios
```

## Privacy

Everything runs locally through your OpenClaw agent. No transcripts or session data leave your machine. Your negotiation practice stays private.

## Recommended Reading

The coaching frameworks are synthesized from these books. Reading them will make your practice sessions more effective:

1. **Never Split the Difference** -- Chris Voss (tactical empathy, FBI negotiation)
2. **Getting to Yes** -- Roger Fisher & William Ury (principled negotiation, Harvard)
3. **Influence** -- Robert Cialdini (psychology of persuasion)
4. **The Challenger Sale** -- Matthew Dixon & Brent Adamson (commercial teaching)
5. **SPIN Selling** -- Neil Rackham (questioning methodology for major sales)
6. **Gap Selling** -- Keenan (problem-centric selling)

## Related

- [Sales Coach](https://github.com/hiramv/sales-coach) -- Practice demos, pitches, and objection handling

## License

MIT -- do whatever you want with it.

## Author

Built by [Hiram Vazquez](https://linkedin.com/in/hiramv) because reading negotiation books is easy -- actually negotiating is hard. Practice changes that.
