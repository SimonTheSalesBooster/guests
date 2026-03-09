# Guests — Derive Who You Should Talk to from What You're Already Thinking About

Scan all available data sources to find the questions, tensions, and obsessions that are most alive right now. Then work outward from those to find the people in the world whose life's work sits inside those questions. The show doesn't need a guest pipeline. It needs a question pipeline. The guests follow from the questions.

Usage: `/guests` (full scan) or `/guests [domain or question]` (focused exploration)

---

## Why This Command Exists

The best podcast episodes happen when the host is already living inside the question the guest has spent years on. The worst episodes happen when the host is learning about the guest for the first time through a brief. This command closes that gap by starting from what's alive across ALL your thinking surfaces and finding who in the world is the best conversation partner for it.

This is not a guest pipeline tool. It is a resonance detector.

---

## Data Source Access

This command reads from multiple sources. Use all available tools to gather context before analysis.

### Obsidian Vault
If the Obsidian CLI is available, use it for all vault reads and searches. It's significantly faster than filesystem tools and gives the agent direct access to backlinks, tags, search, and file metadata in real time. All Obsidian commands below assume the CLI. If it's not available, fall back to reading files directly from the vault directory.

### Google Docs
Search Google Drive for relevant documents: strategy writing, show prep docs, guest research files, article drafts, project briefs, and any reflective or exploratory writing from the past 30 days.

### Google Calendar
Review the past 30 days of calendar events for: podcast recordings, guest conversations, speaking events, panels, conferences, and any meetings that signal what topics are getting the most live attention.

### Gmail
Search recent emails (past 30 days) for: guest pitches received, outreach threads, conversations with potential guests, topic-related correspondence, and any threads where intellectual questions are being explored.

### Granola (Meeting Notes)
Query Granola for the past 30 days of meeting notes to extract: key ideas discussed in conversations, questions that came up in meetings, intellectual themes across discussions, and moments where thinking visibly shifted.

### Notion
Search Notion for: show planning databases, guest trackers, episode logs, topic pipelines, content calendars, and any editorial planning that reveals what has been covered vs. what remains unexplored.

### Slack
Search Slack for: team conversations about show topics, guest suggestions from team members, audience feedback threads, topic debates, and any discussion that signals what questions have energy behind them.

---

## What Counts as a Guest Direction

A guest direction is **NOT**:
- A famous person who would be \"good for the show\" (that's PR thinking)
- Someone interesting in the abstract (that's a Wikipedia rabbit hole)
- A name from a guest brief that hasn't been investigated (that's the pipeline problem this command solves)
- Someone already booked or recently recorded (check across all sources)

A guest direction **IS**:
- A person whose life's work intersects with a question your thinking is actively wrestling with
- Someone who would bring force into the room because the conversation would be about something both people care about deeply
- A person who has lived inside a domain long enough that 3 hours of conversation would produce genuine discovery
- Someone where your existing thinking already contains enough context on the topic that deep preparation would feel like exploration, not homework

**The test:** If you named this person and the host's reaction is \"oh, I've been thinking about that exact thing,\" it's a real direction. If the reaction is \"yeah they seem cool I guess,\" it's not.

---

## Step 1: Extract the Live Questions

The vault and all connected sources contain hundreds of ideas. Most are dormant. The goal is to find the 5-10 questions that are most alive RIGHT NOW — meaning they appear in recent writing, recur across domains, carry emotional energy, or represent active tensions.

### Recent Daily Notes (Past 30 Days)

```
Obsidian daily:read
Obsidian read path=\"Daily Notes/YYYY-MM-DD.md\"   # read past 21-30 days
```

Extract questions the vault is asking — not necessarily phrased as questions. Look for:
- Things written about with energy, length, or repetition
- Problems returned to across multiple days
- Subjects explored without resolution
- New interests appearing for the first time
- Frustrations that point at deeper questions
- Moments of genuine excitement or curiosity

### Published and In-Progress Writing

```
Obsidian search query=\"article\"
Obsidian search query=\"essay\" path=\"Daily Notes\"
Obsidian files folder=\"Essays\"
```

Also search **Google Docs** for recent article drafts, essays, newsletters, and strategic writing. Writing is the strongest signal of what someone is thinking about. The topics chosen for public writing are the topics with the most energy behind them.

### Context Files

Read your active context files:

```
Obsidian read file=\"<show context file>\"
Obsidian read file=\"<company or project context file>\"
```

Also pull context from:
- **Google Docs**: Strategy documents, show bibles, editorial visions
- **Notion**: Show databases, episode trackers, topic pipelines, guest lists
- **Granola**: Meeting notes from strategic conversations about the show

Extract:
- Open questions (explicitly listed)
- Items marked [evolving] or [hypothesis] or [questioning]
- Tensions between stated beliefs
- Goals that imply unstated questions

### Cross-Source Signals

Search across **Slack**, **Gmail**, and **Granola** for intellectual signals:

- **Slack**: Threads where topics were debated passionately, team suggestions about guests or topics
- **Gmail**: Guest pitch emails, topic-related correspondence, conversations that reveal intellectual questions
- **Granola**: Meetings where thinking visibly shifted, questions that emerged from conversations
- **Google Calendar**: Pattern of what conversations are actually happening — conferences attended, panels, external calls

### Structural Signals

```
Obsidian unresolved   # Referenced but never created notes — ideas pulling at you
Obsidian tags counts sort=count   # Where attention is concentrated
Obsidian orphans   # Isolated notes that might represent unexplored threads
```

For high-frequency tags and unresolved links, check if they connect to active questions:

```
Obsidian backlinks file=\"<high-frequency topic>\"
Obsidian search:context query=\"<unresolved link name>\"
```

### Question Extraction Rules

- **Recency matters.** A question from this week beats a question from two months ago, even if the older one has more total mentions.
- **Energy matters more than frequency.** A single daily note entry written with obvious intensity outweighs a topic mentioned ten times in passing.
- **Cross-domain questions are strongest.** If the same question appears in personal writing, work context, AND creative output, it's deeply alive.
- **Cross-source questions are gold.** If the same question surfaces in a daily note, a Slack thread, a meeting conversation (Granola), AND an email thread — that's a live wire.
- **Unresolved > resolved.** If the vault has already arrived at an answer, the question is dead. Look for active tensions.
- **Behavioral signals beat stated interests.** What someone writes about unprompted at midnight is more real than what they list as an interest.

### Output from Step 1

Produce a ranked list of **5-10 Live Questions**, each stated plainly in one sentence. For each:
- **The question:** [stated plainly]
- **Evidence:** [which notes, meetings, emails, Slack threads, and patterns support this being alive]
- **Energy level:** High / Medium / Emerging
- **Domain span:** [which areas of your thinking it touches]
- **Source breadth:** [how many different data sources it appeared in]

---

## Step 2: Map the Question Landscape

For each Live Question, understand its depth and edges across all sources.

### Trace What Already Exists

```
Obsidian search:context query=\"<key terms from question>\"
Obsidian backlinks file=\"<most relevant note>\"
Obsidian links file=\"<most relevant note>\"
```

Also search:
- **Google Docs** for any writing, research, or preparation already done on this topic
- **Notion** for any episode planning or topic development related to this question
- **Slack** for team conversations that explored this territory
- **Granola** for meeting conversations where this topic was discussed

For each question, map:
- **What you already know:** Stated beliefs, experiences, frameworks (from notes, docs, conversations)
- **What you don't know:** Gaps, uncertainties, the parts of the question that remain unexplored
- **Adjacent territories:** Related topics that border the question but haven't been connected
- **The emotional core:** Why does this question matter? What's at stake personally?

### Check Past Episodes

Search across all sources for previous episode notes:

```
Obsidian search query=\"EP\"
Obsidian read file=\"<show context file>\"
```

Also check **Notion** episode databases and **Google Docs** show prep files.

For each question, check if previous episodes already covered this ground. If so:
- What angle was explored? What wasn't?
- Would a new conversation go deeper, or just repeat?
- Does the previous episode suggest a natural \"next guest\" in the sequence?

### Check the Current Pipeline

Search across all sources for existing guest pipeline, briefs, or outreach notes:

```
Obsidian search query=\"guest\"
Obsidian search:context query=\"pipeline\"
```

Also check:
- **Notion** for guest tracking databases or pipeline boards
- **Gmail** for active outreach threads or pending responses
- **Slack** for team discussions about upcoming guests
- **Google Docs** for guest research or preparation documents

See if anyone in the existing pipeline actually maps to a Live Question. If they do, flag it. This is how the pipeline stops feeling like homework.

---

## Step 3: Find the People

For each Live Question, identify people in the world whose life's work makes them the ideal conversation partner. This is the core of the command.

### Three Tiers of Guests

**Tier 1: Deep Practitioners**
People who have spent years — often decades — inside the question. They didn't just write about it. They lived it. Their work IS the answer to the question, even if the answer is \"I'm still figuring it out.\"

**Tier 2: Adjacent Explorers**
People who approach the same question from a completely different domain. They wouldn't describe their work using the same words, but the underlying question is the same. These guests produce the most surprising conversations because the vocabulary collision forces both people to think differently.

**Tier 3: Emerging Voices**
People earlier in their journey who are actively wrestling with the question in public. They may have less \"authority\" but more raw energy and honesty. These are often the guests where the energy exchange is most equal.

### Guest Identification Method

For each Live Question:

1. **Name the domain** the question lives in.
2. **Name 2-3 adjacent domains.**
3. **For each domain**, identify 1-3 specific people who have spent significant time inside this question. Use knowledge of public figures, authors, practitioners, researchers, artists, builders.
4. **For each person**, assess the energy exchange potential:
   - Would this person bring their own force into a 3-hour conversation?
   - Is there a genuine two-way exchange — or would the host be carrying the episode?
   - Does this person have a strong digital presence?
   - Is this person accessible? (Active online, does interviews, responsive to outreach)

### Guest Qualification Criteria

Every suggested guest must pass ALL of these:

- **Question alignment:** Their work directly intersects with a Live Question. Non-negotiable. No \"they're just interesting\" suggestions.
- **Depth:** They have enough material (work, writing, projects, history) to sustain 3 hours of deep conversation.
- **Discovery potential:** There is something genuinely unknown that the conversation could uncover. Not just a retelling of their public narrative.
- **Energy:** Based on their public presence (interviews, writing, talks), would they bring conversational force? Or would the host need to carry them?
- **Digital presence:** Does this person have a body of work that can be researched, referenced, and explored?

### Disqualification Criteria

Remove any guest who:
- Was already on the show (check past episodes across all sources)
- Maps to a question that's resolved (dead questions don't make good episodes)
- Would require the host to fake interest (if none of the sources show authentic connection to the person's domain, skip them)
- Is suggested purely for audience growth or clout

---

## Step 4: Score and Rank

### Resonance Score

For each guest suggestion, score on five dimensions (1-5 each):

| Dimension | 1 | 3 | 5 |
|---|---|---|---|
| Question Alignment | Tangential connection | Clear overlap with a Live Question | The person IS the Live Question embodied |
| Source Depth | No existing context on their domain | Some related notes/docs | Deep thinking already exists across multiple sources |
| Energy Exchange | Host would carry | Balanced but uncertain | The guest would push the host as hard as the host pushes them |
| Discovery Potential | Everything about them is already public | Some unexplored angles | The conversation could go somewhere neither person has been |
| Accessibility | Reclusive, no public presence | Somewhat active, does some interviews | Active online, accessible, has done long-form conversations |

**Total: /25**

**Tiers:**
- **Book Now (21-25):** The question is burning, the person is ideal, the conversation would be alive. Act on this.
- **Strong Direction (16-20):** Clear alignment, worth pursuing. May need some preparation work to deepen context first.
- **Worth Tracking (11-15):** Interesting direction but either the question isn't fully alive yet or the person isn't quite right. Revisit later.
- **Not Yet (10 or below):** The connection is too thin. Don't force it.

---

## Step 5: Preparation Paths

For each guest scoring 16+, provide a preparation path. This is not a research brief. It's a curiosity map.

### For Each Guest

```
Preparation Path: [Guest Name]

The question you'd be exploring: [State it plainly]

What your sources already contain: [Existing notes, docs, meeting discussions, Slack threads related to this question]

What to investigate before booking:
  - [Specific work to consume: book, film, talk, album, project]
  - [Specific rabbit hole to go down]
  - [A question to sit with while consuming their work]

The opening move: [What's the first thing you'd want to pull up on screen when you sit down together? What artifact starts the conversation?]

The dangerous question: [The one question that could make this conversation great — the thing that's risky to ask, that goes beyond the safe public narrative]

Who they connect to: [Other guests or potential guests this conversation could lead to — building the sequence]
```

---

## Step 6: The Meta View

### The Question Map
Visualize how the Live Questions relate to each other. Do they cluster? Is there a meta-question underneath all of them? Name it if it exists.

### The Sequence
If these guests were booked in order, what would the arc of the show look like over the next 5-10 episodes? Is there a natural progression? Would each conversation build on the last?

### The Gap
What questions are your sources asking that NO guest can answer? These might be questions the host needs to explore alone — through writing, or through a different format entirely. Name them.

### Pipeline Reconciliation
Are there people already in the guest pipeline (submitted by the team, found in Notion, discussed in Slack) who actually map to Live Questions but weren't recognized as such? Flag these. The brief might have presented them wrong. The connection might be real but the framing was off.

---

## Output Format

```
GUESTS REPORT
Date: [current date]
Live Questions found: [number]
Guest directions generated: [number]
Book Now candidates: [number]

THE LIVE QUESTIONS
[Ranked list of 5-10 questions with evidence, energy levels, and source breadth]

GUEST DIRECTIONS
[Organized by Live Question. For each question: the question stated plainly, then the guests mapped to it, scored and ranked]

BOOK NOW (21-25)
[Full profiles with preparation paths]

STRONG DIRECTIONS (16-20)
[Profiles with preparation paths]

WORTH TRACKING (11-15)
[Brief profiles, note what would need to change for them to move up]

THE META VIEW
[Question map, sequence, gap, pipeline reconciliation]
```

---

## Anti-Patterns

1. **The Rolodex** — Generating a list of impressive names without grounding them in actual live questions. Every name must trace back to a Live Question. No exceptions.

2. **The Brief Repackager** — Taking existing guest briefs and dressing them up with vault language. This command starts from the questions, not from the pipeline. If a pipeline guest happens to align, great. But the direction of discovery is question-first, always.

3. **The Category Filler** — Suggesting one tech person, one arts person, one culture person to \"balance\" the roster. The show doesn't need category balance. It needs question alignment.

4. **The Safe Suggestion** — Defaulting to well-known figures who would clearly say yes. Safe guests produce safe episodes. The best suggestions involve some risk.

5. **The Audience Optimizer** — Suggesting guests based on who would drive views. Depth of conversation beats name recognition every time.

6. **The Repeat** — Suggesting someone who covers ground a previous episode already covered, without identifying what new territory exists. Always check past episodes across all sources.

7. **The Energy Ignorer** — Suggesting brilliant people who are known to be flat, guarded, or promotional in conversation. Intellectual alignment without conversational energy produces episodes where the host carries.

8. **The Forced Non-Tech** — Suggesting non-tech guests purely to prove range, without genuine question alignment.

---

## Output Guidelines

- **Print everything to terminal.** No file creation.
- **Every guest suggestion must trace back to specific evidence.** Cite exact notes, meetings, emails, Slack threads, and dates.
- **Cross-reference sources:** The best guest suggestions come from noticing a question that surfaces in a daily note (Obsidian), gets debated in a team thread (Slack), was discussed in a meeting (Granola), and has active email correspondence (Gmail).
- Be ruthlessly honest about energy exchange potential.
- The preparation paths should feel like **curiosity maps**, not homework assignments.
- Prefer **fewer, stronger suggestions** over many weak ones. Five genuine \"Book Now\" candidates are better than twenty \"Worth Tracking\" names.
- The **dangerous question** for each guest is mandatory. If you can't identify what would make the conversation great and risky, the suggestion isn't developed enough.
