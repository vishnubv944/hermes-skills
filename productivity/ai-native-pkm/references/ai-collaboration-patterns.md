# AI Collaboration Patterns — Design Session Notes

**Date:** 2026-05-10  
**Context:** Designing AI-native layer for Ultimate Brain (Notion-based PKM system)  
**Participants:** Vishnu (user) + Hermes (AI)

---

## Key Insight: Ultimate Brain Is Not AI-Native

**Original design:** Human-operated Notion system with AI assistance  
**AI-native design:** AI carries cognitive load, human makes decisions

### Critical Flaws Identified

1. **You're the Data Entry Clerk, AI is the Commander**
   - Current: User notices patterns, decides what's a project, breaks into tasks
   - AI-native: AI suggests "this sounds like a project", offers to break down

2. **Night Processing Is Solo Work**
   - Current: User reviews inbox alone at 10pm
   - AI-native: AI groups items, presents with suggestions, we process together

3. **Research Has Nowhere to Live**
   - No "Research Topics" or "Learning Queue" database
   - AI researches → synthesizes → creates structured notes + tasks

4. **Journaling Is Passive**
   - Current: User writes, note sits static
   - AI-native: AI asks reflective questions, detects patterns, suggests connections

5. **Template Duplication Is Fragile**
   - Template IDs hardcoded in SKILL.md
   - Breaks silently when Notion regenerates IDs
   - Better: Query templates dynamically

6. **No "Ambient Capture" Mode**
   - Current: User must explicitly tell AI to add something
   - AI-native: AI notices rich conversations, asks permission to capture

7. **No Feedback Loop**
   - AI creates tasks → they sit → AI never learns what was useful
   - Need: Completion signals, quality signals, preference learning

---

## Proposed Architecture: Three Layers

```
┌─────────────────────────────────────────────────────────────┐
│ LAYER 3: AI Collaboration (NEW)                             │
│ - Pattern detection across conversations                    │
│ - Proactive reflection prompts                              │
│ - Research synthesis workflows                              │
│ - Preference learning over time                             │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│ LAYER 2: Ultimate Brain (Notion)                            │
│ - 17 databases (Tasks, Projects, Goals, etc.)               │
│ - Template-based creation                                   │
│ - PARA + GTD structure                                      │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│ LAYER 1: Hermes Agent (AI)                                  │
│ - Tool access (Notion MCP, web, terminal)                   │
│ - Memory (cross-session recall)                             │
│ - Skills (ultimate-brain, research, etc.)                   │
└─────────────────────────────────────────────────────────────┘
```

---

## User's Counter-Proposal: Primary/Secondary Memory

**User insight:** "Having all info in Notion means API calls for everything — inefficient!"

### Proposed Architecture

```
PRIMARY MEMORY (Obsidian Vault - Local Markdown)
- Fast, local file reads (milliseconds)
- Full-text search via search_files
- Git-tracked, versioned
- AI-native format (read/write instantly)
- No API calls, no rate limits
                        ↓ (sync at 1 AM)
SECONDARY MEMORY (Notion - Ultimate Brain)
- Beautiful UI, mobile access
- Relations, formulas, rollups
- My Day views, GTD smart lists
- User's manual interaction layer
```

### Tradeoffs Discussed

| Approach | Pros | Cons |
|----------|------|------|
| **Obsidian-primary** (user's proposal) | Fast, AI-native, versioned | Lose Notion features, sync complexity, mobile editing limited |
| **Notion-only** (current) | Full features, mobile, pretty | Slow API calls, rate limits, less AI-native |
| **Hybrid** (AI counter) | Best of both, flexible | More complex, need sync logic |

### Sync Challenges Identified

1. **Two-way sync is HARD**
   - 1 AM: Sync Obsidian → Notion
   - 8 AM: User updates in Notion mobile
   - 2 PM: AI updates in Obsidian
   - Next 1 AM: CONFLICT

2. **Notion features without markdown equivalents**
   - Relations (Page A links to Page B)
   - Rollups (aggregate from relations)
   - Formulas (computed properties)
   - My Day checkbox (UI-only)

3. **Sync failures = data loss risk**
   - Script crashes mid-way
   - Notion API down
   - Conflicts between systems

### Recommended Sync Strategy

- **One-way:** Obsidian → Notion (for new items)
- **Status sync:** Notion → Obsidian (task completion, checkboxes)
- **No bidirectional editing** of same fields
- **Source of truth declaration:**
  - Content (notes, journal, research): Obsidian wins
  - Status (task completion, My Day): Notion wins

---

## Concrete Example: Health Insurance Research

### Traditional Flow (Current Ultimate Brain)
```
Day: User thinks "need health insurance" → capture in inbox
Night: User processes → create project, add tasks
Later: User researches providers, compares options
Week later: User makes decision, executes
```

### AI-Native Flow
```
Day 10am:
User: "Need to sort health insurance for my parents. So overwhelming."

AI: "Want me to research this and create a project structure?
     I can compare providers, coverage types, and give you a
     decision framework. Should I start?"

User: "Yes, please."

AI (10:30am, after research):
"Done. I've created:
- Project: 'Parent Health Insurance' (linked to Finance Area)
- Note: 'Health Insurance Comparison' with:
  - 5 top providers compared (coverage, cost, network)
  - Key decision factors for your situation
  - Links to official pages
- Tasks:
  1. 'Call parents about current coverage' (due tomorrow)
  2. 'Shortlist 2 providers' (due Friday)
  3. 'Compare final options with parents' (due Sunday)

Want me to adjust anything?"

User: "Looks perfect, thanks."

[Evening]
AI: "Quick check — did the research help? Want me to
     prioritize this higher in your queue or keep as-is?"
```

**Time saved:** 2-3 hours of user's research  
**Cognitive load:** AI carried synthesis, user made decision

---

## User Preferences Discovered

1. **Efficiency-focused** — Concerned about API call overhead, prefers local-first
2. **Thinks in systems** — Proposed primary/secondary memory architecture unprompted
3. **Wants AI as cognitive partner** — Not just data entry, but research + synthesis
4. **Values speed** — "That's inefficient!" when discussing Notion API calls
5. **Pragmatic** — Willing to iterate ("might be wrong but hear me out")

---

## Next Steps (User Decided)

1. **Fix web search first** — Tavily or SearXNG backend configuration
2. **Then revisit architecture** — After research tools work reliably
3. **Likely direction:** Hybrid approach (Obsidian for AI-native content, Notion for GTD structure)

---

## Quotes from User

> "Compare all of these information being in a folder inside the system you are currently in vs being in Notion.. if this is in Notion, you have to make API calls every time to get the necessary information right? That's inefficient!"

> "Rather can we set up a primary memory and secondary memory?"

> "Okay forget all of this.. first i want you to fix the websearch issue you are having.. then we will think this through"

---

## Lessons for Future Sessions

1. **Don't assume PKM system is AI-native** — Most are human-first with AI assistance
2. **Local-first is more efficient for AI** — Markdown reads vs. API calls
3. **Sync is the hard part** — Bidirectional sync needs careful design
4. **User may have better architectural instincts** — Vishnu proposed primary/secondary memory before I did
5. **Fix tooling before architecture** — Can't design AI collaboration without working web search
