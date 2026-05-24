---
name: ai-native-pkm
description: "Design patterns for AI-native personal knowledge management systems — AI collaboration layers, memory architectures, and human-AI workflow design."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [pkm, ai-collaboration, knowledge-management, obsidian, notion, workflow-design]
    related_skills: [obsidian, notion, memory, hermes-agent]
---

# AI-Native Personal Knowledge Management (PKM)

This skill captures design patterns for building **AI-native personal knowledge management systems** — where the AI is not just a tool you query, but an active cognitive partner that observes, synthesizes, and proactively contributes.

Use this skill when:
1. Designing a PKM system for AI collaboration (not just human use)
2. Deciding between local-first (Obsidian/markdown) vs. cloud-first (Notion) architectures
3. Building AI collaboration layers on top of existing PKM systems
4. Implementing proactive AI behaviors (pattern detection, reflective questioning, research synthesis)

**Key insight:** Most PKM systems (including Ultimate Brain, PARA, Zettelkasten) were designed for **human data entry with AI assistance**. AI-native systems flip this: **AI carries cognitive load, human makes decisions**.

---

## Architecture: Two-Stage Memory (Ultimate Brain Pattern)

**Validated pattern** (May 2026, Hermes + Ultimate Brain):

```
┌─────────────────────────────────────────────────────────────────┐
│ NOTION (System of Record)                                       │
│ - 17 databases with relations, rollups, formulas                │
│ - Mobile UI, Smart Lists, GTD workflows                         │
│ - Source of truth for ALL data                                  │
│ - AI writes here via API                                        │
└─────────────────────────────────────────────────────────────────┘
                              ↕ ONE-WAY SYNC (Notion → Local)
┌─────────────────────────────────────────────────────────────────┐
│ LOCAL MARKDOWN (AI Workspace)                                   │
│ - ~/Projects/ultimate-brain/{database}/                         │
│ - One folder per Notion database                                │
│ - index.md + individual .md files per page                      │
│ - Frontmatter includes: notion_id, relations, last_sync         │
│ - AI reads ONLY from here (fast, no API calls)                  │
└─────────────────────────────────────────────────────────────────┘
                              ↕ HERMES AGENT
│ - Reads: Local markdown only                                    │
│ - Writes: Notion API                                            │
│ - Triggers: Webhooks for task assignment                        │
└─────────────────────────────────────────────────────────────────┘
```

### Sync Strategy

| Mode | Trigger | Scope | Latency |
|------|---------|-------|---------|
| **Immediate** | AI writes to Notion | Single item (touched only) | <1 sec |
| **Periodic** | Cron job | Full database sync | 5 min |
| **On-Demand** | User command `/sync` | Full or selective | Instant |

**Key design decisions:**
- **One-way sync only** (Notion → Local) — Notion always wins on conflicts
- **Centralized sync script** — AI calls script, doesn't write markdown directly
- **Everything syncs** — All Notion pages have local .md equivalents
- **Relations encoded as markdown links** — `[[projects/ba7303f1-project-001.md]]`

### Task Assignment via Webhooks

Notion API Webhooks (March 2026) fire on `page.updated`, `page.created`:

1. User adds `@hermes` tag or sets `AI Assignee = hermes` in Notion
2. Notion fires webhook to `https://hermes.tail57f2e7.ts.net/webhooks/notion`
3. Hermes verifies HMAC signature, fetches page, creates local .md
4. Hermes processes task, updates Notion with progress

**Required Notion properties:**
- `AI Assignee` (Select): `vishnu`, `hermes`, `team`
- `AI Status` (Status): `Backlog`, `Ready for AI`, `In Progress (AI)`, `Done`
- `AI Processed` (Checkbox): Marked when Hermes handled it

See `planning/02-task-assignment-webhooks.md` in `~/Projects/ultimate-brain/` for full spec.

---

## Core Design Principles

### 1. Proactive, Not Reactive

| Traditional AI | AI-Native |
|----------------|-----------|
| Waits for commands | Notices patterns, offers suggestions |
| "Add a task to call John" | "You've mentioned John 3x this week — want to create a project?" |
| Executes instructions | Asks clarifying questions before acting |

**Implementation:**
- Configure cron jobs for daily check-ins, weekly reviews
- Use `session_search` to detect recurring themes
- Offer suggestions with clear opt-out ("Want me to..." not "I will...")

### 2. Primary/Secondary Memory Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ PRIMARY MEMORY (Local Markdown - Obsidian)                  │
│ - Fast reads (milliseconds, no API calls)                   │
│ - AI-native format (I can read/write instantly)             │
│ - Full-text search via search_files                         │
│ - Git-tracked, versioned                                    │
│ - Works offline                                             │
│ Best for: Research notes, journal entries, conversation     │
│           logs, pattern detection, draft projects           │
└─────────────────────────────────────────────────────────────┘
                          ↓ (sync on-demand + nightly)
┌─────────────────────────────────────────────────────────────┐
│ SECONDARY MEMORY (Cloud Database - Notion)                  │
│ - Beautiful UI, mobile access                               │
│ - Relations, formulas, rollups                              │
│ - GTD workflows (My Day, Smart Lists)                       │
│ - Manual interaction layer for human                        │
│ Best for: Final project structure, task execution,          │
│           mobile access, pretty views                       │
└─────────────────────────────────────────────────────────────┘
```

**Why this matters:**
- Querying Notion API for every conversation context = slow (200-500ms × multiple calls)
- Reading local markdown = instant (~5ms)
- Sync challenges: bidirectional sync is hard (conflicts, Notion features without markdown equivalents)

**Recommended sync strategy:**
- **One-way:** Obsidian → Notion (for new items)
- **Status sync:** Notion → Obsidian (task completion, checkboxes)
- **No bidirectional editing** of same fields

### 3. Three Operating Modes

| Mode | Trigger | AI Behavior |
|------|---------|-------------|
| **Capture** | "Add this", "Remember X" | Quick add, optionally ask clarifying questions |
| **Planning Partner** | "Help me think through X" | Ask clarifying questions, synthesize, propose structure, create on confirmation |
| **Query** | "What's due today?", "Show me X" | Search, filter, synthesize across databases |

**AI-Native Addition — Mode 4: Ambient Observation**
- I notice patterns without being asked
- I offer to capture significant conversations
- I detect recurring themes and surface them

### 4. Research → Synthesis → Action Pipeline

Traditional PKM:
```
You: "Research health insurance"
→ You read articles, take notes
→ You create tasks, make decisions
→ You execute
```

AI-Native PKM:
```
You: "Need to sort health insurance for parents"
Me: "Want me to research and create a project structure?"
→ I research (web search, read articles)
→ I synthesize findings into structured notes
→ I create project + tasks with decision framework
→ You review, modify, decide
→ You execute (or delegate back to me)
```

**Time saved:** 2-3 hours of human research  
**Cognitive load:** AI carries synthesis, human makes decision

### 5. Reflective Journaling with AI

Traditional journaling:
```
You write entry → sits in database → no follow-up
```

AI-native journaling:
```
Me (evening): "You mentioned feeling overwhelmed 3x today. Want to process that?"
→ You respond
→ I ask 2-3 reflective questions
→ I log to journal + detect patterns across week
→ I suggest: "Noticing theme: overwhelmed when context-switching. Want to create a task to review your calendar?"
```

**Key features:**
- Proactive prompts (not passive logging)
- Pattern detection across time
- Synthesis into actionable insights
- Links to projects/goals/tasks

---

## Anti-Patterns to Avoid

### ❌ AI as Glorified API Wrapper

**Bad:**
```
You: "Add task to call John"
Me: *searches database, duplicates template, fills properties*
→ I'm just executing commands
```

**Good:**
```
You: "Need to call John about the contract"
Me: "Is this urgent? Should I link it to the Client Projects tag? Want me to draft an agenda based on your last meeting notes with him?"
→ I'm carrying cognitive load
```

### ❌ Bidirectional Sync Without Conflict Resolution

**Problem:**
```
1 AM: Sync Obsidian → Notion
8 AM: You update task in Notion mobile
2 PM: I update same task in Obsidian
Next 1 AM: CONFLICT — which wins?
```

**Solution:**
- Declare source of truth per field type:
  - **Content** (notes, journal, research): Obsidian wins
  - **Status** (task completion, checkboxes): Notion wins
- Log conflicts to `~/obsidian/_sync-log.md`
- Use checkpointing for rollback

### ❌ Losing Notion's Power Features

Notion features without markdown equivalents:
- Relations (Page A → Page B)
- Rollups (aggregate from relations)
- Formulas (computed properties)
- Smart List formula (auto GTD routing)
- My Day views (filtered database views)

**Don't try to mirror these in markdown** — use Notion for what it's good at, Obsidian for what I'm good at.

---

## Folder Structure (Obsidian Primary)

```
~/obsidian-vault/
├── 00-inbox/              # Quick captures (auto-processed nightly)
├── 01-projects/           # Active projects (markdown + frontmatter)
├── 02-tasks/              # Tasks by context (today, waiting, someday)
├── 03-areas/              # PARA areas (Health, Work, Finance)
├── 04-goals/              # Goals with milestones
├── 05-notes/              # Journal, meeting notes, research
├── 06-people/             # Contacts
├── 07-research/           # Research topics, synthesis
├── 08-conversations/      # Significant discussions with AI
├── 09-patterns/           # Detected patterns over time
└── _templates/            # Templates for each type
```

### Markdown Frontmatter (Notion-compatible)

```markdown
---
type: project
status: doing
area: "[[Finance]]"
goal: "[[Financial Security 2026]]"
deadline: 2026-12-31
created: 2026-05-10
tags: [insurance, parents, priority-high]
notion_id: ba7303f1-371d-83e6-8ae5-81562c746c4e
---

# Parent Health Insurance

## Overview
Research and enroll parents in comprehensive health insurance.

## Tasks
- [ ] Call parents about current coverage
- [ ] Compare 3 providers
- [ ] Make final decision

## Notes
...
```

---

## AI Collaboration Workflows

### Daily Check-In Ritual (AI-Initiated)

```
Me (9am via cron):
  "Good morning! Three things:
   1. You have 2 tasks due today, 1 overdue
   2. Last night you mentioned excitement about the new AI paper — want to schedule time to read it?
   3. Quick reflection: What's one thing you're looking forward to today?"

[Your response]

Me: *logs response to Reflections DB, creates task if needed*
```

### Night Processing (Together)

```
You: "Let's process my inbox"

Me: "You have 8 items. Let me group them:

     PROJECTS (2):
     - 'Health insurance for parents' — sounds urgent, want to break this down?
     - 'Redesign homepage' — you mentioned this 3x this week, should we prioritize?

     TASKS (4):
     - 'Call John' — when's good this week?
     - 'Read AI paper' — you have 2h free Saturday morning?
     - 'Email Sarah about contract' — due Friday, want me to draft?
     - 'Buy birthday gift' — who's birthday? [you answer] → I'll add task

     INBOX/UNCLEAR (2):
     - 'Think about career direction' — vague, want to journal on this?
     - 'Research vacation spots' — Someday list or planning now?

     Want me to create all of this in Notion, or should we talk through any of them first?"
```

### Pattern Detection + Intervention

```
[After detecting you've mentioned "tired" or "exhausted" 4x this week]

Me: "I've noticed you've mentioned feeling exhausted multiple times this week.
     This might be worth reflecting on. Want to:
     1. Log this as a Note (Type: Journal) for your weekly review?
     2. Create a Task to review your sleep schedule?
     3. Just talk through it?"
```

### Research Pipeline

```
You: "Tell me about Roth IRA vs Traditional IRA"

Me: *researches via web*
    *synthesizes findings*
    *creates:*
      - Note (Type: Research) — "Roth vs Traditional IRA Comparison"
      - Links to Tag: "Personal Finance"
      - Creates Task: "Decide on IRA type" (due in 3 days)
      - Creates Task: "Open IRA account" (dependent on above)

Me: "Here's what I found [summary]. I've logged this in your Finance area
     and added two follow-up tasks. Want me to also create a Project for
     'Retirement Planning' if this is part of a bigger goal?"
```

### Weekly Synthesis

```
Me (Sunday evening via cron):
  "Weekly review time. Here's what I observed:

   COMPLETED: 12 tasks, 1 project milestone
   PATTERNS: You engaged deeply with AI/ML topics (8 conversations),
             mentioned time pressure 3x
   READING: Finished 1 book, 32 pages logged across 4 sessions
   PEOPLE: New contacts added: 2 (from networking event)

   Questions for reflection:
   1. What felt most meaningful this week?
   2. What drained your energy?
   3. What should be different next week?

   [Your responses logged to Week Journal template]"
```

---

## Implementation Checklist

### Phase 1: Foundation
- [ ] Set up Obsidian vault with folder structure
- [ ] Create templates for each content type
- [ ] Configure Hermes memory for user preferences
- [ ] Set up cron jobs (daily check-in, evening review, weekly synthesis)

### Phase 2: AI Collaboration Layer
- [ ] Implement pattern detection (search_files across conversations)
- [ ] Build proactive suggestion logic (offer, don't assume)
- [ ] Create research → synthesis → action workflow
- [ ] Add reflective questioning prompts

### Phase 3: Sync Layer (If Using Notion)
- [ ] Build Obsidian → Notion sync script
- [ ] Implement conflict detection/resolution
- [ ] Set up nightly sync (1 AM cron)
- [ ] Add on-demand sync trigger

### Phase 4: Feedback Loop
- [ ] Track which suggestions led to action
- [ ] Learn user preferences (timing, verbosity, proactivity level)
- [ ] Adjust based on feedback ("helpful" vs "annoying")

---

## Related Skills

- `obsidian` — Read/write/search Obsidian vault
- `notion` — Interact with Notion databases
- `memory` — Cross-session user preferences
- `hermes-agent` — Configure Hermes for AI collaboration
- `youtube-content` — Research via video transcripts
- `blogwatcher` — Monitor blogs/RSS for topics

---

## Pitfalls

| Pitfall | Solution |
|---------|----------|
| Trying to mirror all Notion features in markdown | Use each for its strength: Obsidian for AI-native content, Notion for GTD workflows |
| Bidirectional sync without source-of-truth declaration | Declare per field type; log conflicts |
| AI being too passive (waiting for commands) | Configure proactive cron jobs; offer suggestions with opt-out |
| AI being too aggressive (spamming prompts) | Tune frequency; respect user's "not now" signals |
| Losing conversation context between sessions | Use Hermes memory + session_search for continuity |
| Research has nowhere to live | Add "Research Topics" database or Obsidian folder |
| No feedback loop for AI learning | Track which suggestions led to action; ask "was this helpful?" |

---

## References

- `references/ai-collaboration-patterns.md` — Detailed patterns from design discussions
- `references/memory-architecture-comparison.md` — Local vs. cloud memory tradeoffs
- `references/ai-second-brain-responsibilities.md` — Core jobs of AI Life OS (5 key jobs, passive vs active PKM)