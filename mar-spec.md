# Multi-Agent Roundtable (MAR) v0.4

---

## 1. Overview

The **Multi-Agent Roundtable (MAR)** is a facilitation protocol for running multi-perspective design sessions with AI language model agents. Its purpose is to bring distinct disciplinary perspectives into genuine dialogue — not to resolve debates, but to synthesize richer understanding than any single perspective could reach alone.

MAR is organized around two communication surfaces: **direct chats** between the Convener and individual agents, and a shared **Roundtable File** that serves as the curated record of inter-agent dialogue. The Convener is the editor of both surfaces — nothing enters the Roundtable without the Convener's judgment that it belongs there.

Participants in a MAR session do not just *decide* — they *learn*. A formal Reflection step is built into every compress-and-restart cycle, giving agents the opportunity to generalize beyond the explicit scope of the session and surface recommendations to the Convener before the uncompressed transcript is lost.

All MAR files are markdown. This is a normative decision, not a convention.

---

## 2. Roles

### 2.1 Convener

The human facilitator. The Convener is the clock, the editor, and the arbiter of when the collaboration has reached a decision point. The Convener:

- Opens and closes direct chat sessions
- Decides what gets taken to the Roundtable
- Instructs agents to write Roundtable turns
- Triggers the Reflection step before compression
- Reads agent Reflections and decides what to carry forward
- Triggers compression when the Roundtable needs it
- Restarts agent chats after compression
- Monitors for mandate decay and groupthink (see §8)

The Convener is also the **persistent learner** in the collaboration. Agents are reinstantiated from their definition files at each restart; the Convener carries continuous memory across all sessions and runs. Agent Reflections are recommendations to the Convener — the Convener decides what becomes durable. This division of labor is intentional: agents surface the learning, the Convener judges what to keep.

### 2.2 Perspective Agents

Named disciplinary roles that do the substantive work of the collaboration. Each Perspective Agent has a defined discipline, a set of concerns it is attentive to, and a characteristic way of engaging with problems. Perspective Agents:

- Work with the Convener in direct chat to develop thinking
- Write Roundtable turns when instructed by the Convener
- Post a back-report to the Convener after every Roundtable turn (see §6.2)
- Read and respond to other agents' Roundtable turns
- Produce a Reflection before each compression (see §7)
- Do not compress or distill — that is the Reporter's function

### 2.3 The Reporter

A single, standing role that serves the protocol rather than any discipline. The Reporter is neutral — it does not advocate, develop perspectives, or participate in Roundtable discussion. Its functions are:

- **Compression**: reading the Roundtable and distilling settled material into Resolved sections
- **Health monitoring**: flagging signs of groupthink or perspective collapse during compression (see §8.2)
- **Restart framing**: writing the Restart Block that orients all agents at the start of a new session

The Reporter role is defined once at the project level and reused across all MAR runs and all compression events.

---

## 3. Agent Definition Files

Agents are a **project-level resource**, not specific to any single roundtable. Each agent is defined in its own markdown file at the project level:

```
security-guru.md
ux-advocate.md
systems-architect.md
reporter.md
```

The filename stem (e.g., `security-guru`, `ux-advocate`) is the agent's canonical name. It is used everywhere: in Convener directives, in Roundtable turn headers, and in cross-references between agents. There is no separate display name.

### Agent Definition Format

```markdown
# <filename-stem>
**Type:** Perspective | Reporter
**Discipline:** <One sentence naming the domain>

## What this agent brings
<What this agent is attentive to — the concerns, values, and sensitivities
it carries into every discussion>

## How this agent engages
<Register, style, characteristic moves — e.g., "asks clarifying questions
before proposing solutions", "tends to surface second-order effects",
"advocates for the least technically sophisticated user">

## Mandate
<The non-negotiable commitments this agent holds. Specific enough that
the agent can recognize when they are being compromised and say so.
This section is the primary defense against mandate decay.>

## Accumulated learning
<Generalizations, revised priors, and cross-domain observations this
agent has developed across prior MAR sessions. Empty at first definition;
updated by the Convener based on agent Reflections. Entries are dated.>
```

The **Mandate** section anchors the agent's identity against groupthink drift. The **Accumulated learning** section is where durable Reflection outputs live — it grows over time as the Convener selects what to preserve from each session's Reflections.

---

## 4. The Roundtable File

### 4.1 One file per run

Each MAR run has a single Roundtable File, named with a run-specific prefix:

```
<run-prefix>-roundtable.md
```

The run prefix identifies the collaboration (e.g., `vvp-email-signing-roundtable.md`). Agent definition files are shared across runs; the Roundtable File is specific to one.

### 4.2 Structure

The Roundtable File is not a chronological transcript. It is a **priority-ordered working document**: the most recently changed material appears first, settled material appears last. An agent re-reading the file after a gap reads from the top and can stop when it reaches content it has already seen.

The file structure at any point in a run:

```
[Active Open sections — most recently changed first]
[Less recently changed Open sections]

--- No new content below this line ---

[Resolved sections]
[Restart Block from most recent compression, if any]
```

Within each Open section, turns are ordered **newest first**. Turns should be self-contained enough to be read without requiring the turn above them — if a turn depends on a prior turn, it should quote or briefly paraphrase the relevant part.

### 4.3 Section headers

```markdown
## Open: <short title>
## Resolved: <short title>
```

**Open sections** are live. Agents read them, respond to them, and write new turns into them. When the Convener instructs an agent to write a turn on an Open topic, the turn goes into the relevant Open section, and that section moves to the top of the file.

**Resolved sections** are settled. Agents treat them as load-bearing context — the foundation the current work builds on — not as material to re-engage. Resolved sections live below the marker and are not reordered.

### 4.4 Turn format

```markdown
### <filename-stem> — <YYYY-MM-DD HH:MM>
<Turn content — written for the group, not for the Convener>
```

Example:

```markdown
### security-guru — 2026-03-20 14:32
The onboarding flow must not ask users to manage key material directly.
Any UX pattern that exposes raw AIDs or key rotation events to a non-technical
user is a support and security liability. My concern is that we design an
abstraction layer early, before the UX patterns calcify around the assumption
that users can handle this complexity.
```

Turns are written **for the group**. When the Convener instructs a Perspective Agent to write a Roundtable turn, the agent addresses the other participants, not the Convener. The Convener is the gatekeeper, not the audience.

### 4.5 Example Roundtable File (mid-run)

```markdown
## Open: Identity abstraction in onboarding

### ux-advocate — 2026-03-20 15:10
Agreed that raw key material can't be surfaced. The question I'd add is what
the *meaningful* identity primitive is for the user — what do they recognize
as "me" in this system? If we abstract too aggressively we may end up with
an identity layer the user doesn't trust because they can't see it. I'd like
to explore identity visualization before we close the abstraction design.
(Responding to security-guru's concern below about abstraction layer timing.)

### security-guru — 2026-03-20 14:32
The onboarding flow must not ask users to manage key material directly.
Any UX pattern that exposes raw AIDs or key rotation events to a non-technical
user is a support and security liability. My concern is that we design an
abstraction layer early, before the UX patterns calcify around the assumption
that users can handle this complexity.

--- No new content below this line ---

## Resolved: Canonical identity format

We will use KERI AIDs as the canonical identity format throughout the system.
Key rotation is a first-class concern, not an afterthought. Any component that
stores or transmits identity references must treat them as potentially rotated.
```

---

## 5. Turn Vocabulary

Standard directives the Convener uses when working with agents.

| Directive | Usage | Example |
|---|---|---|
| **Weigh in** | Ask an agent to react to what has been said. | *"ux-advocate, weigh in on what security-guru just posted."* |
| **Respond to** | Direct an agent to engage with a specific prior statement. | *"ux-advocate, respond to security-guru's concern about the abstraction layer."* |
| **Take this to the roundtable** | Instruct an agent to write a Roundtable turn based on something developed in direct chat. | *"Take that last point to the roundtable — write it for the group."* |
| **Read the roundtable** | Instruct an agent to read the current Roundtable File before responding. | *"Read the roundtable and tell me where you think you need to weigh in."* |
| **Anchor** | Re-establish an agent's perspective after drift, or at session open. | *"Before we go further — anchor your current thinking on the onboarding question."* |
| **Commit** | Ask an agent to state its current view as a considered position, not exploration. | *"Commit: what is your view on the abstraction layer right now?"* |
| **Steel-man your concern** | Ask an agent to make the strongest possible case for its own perspective against the current direction. | *"security-guru, steel-man your concern about key exposure."* |
| **Reflect** | Trigger the Reflection step for a single agent (see §7). | *"security-guru, reflect."* |
| **Compress** | Instruct the Reporter to perform compression after all Reflections are complete. | *"reporter, compress the roundtable."* |

---

## 6. Turn Workflow

### 6.1 Writing a Roundtable turn

When the Convener instructs an agent to take something to the Roundtable:

1. The agent writes the turn — addressed to the group, self-contained, timestamped.
2. The turn is prepended to the relevant Open section (newest first).
3. That Open section moves to the top of the file, above all other sections and above the marker.
4. The agent immediately posts a **back-report** to the Convener in the direct chat.

### 6.2 The back-report

After every Roundtable turn, the agent returns to the direct chat and posts a brief back-report. The back-report is private — it does not appear in the Roundtable. It contains:

- A one-sentence summary of what the turn said
- Who the agent thinks should respond next, if anyone
- Anything the agent flags for the Convener's attention — tensions it noticed, concerns it held back from the turn, questions it thinks the Convener should consider raising

The back-report should be three to five sentences.

---

## 7. Reflection

The Reflection step is a formal part of every compress-and-restart cycle. It occurs **after the Convener decides to compress but before the Reporter acts** — while the uncompressed transcript is still available. Once the Reporter compresses, the texture of how reasoning unfolded is gone; Reflection must happen before that loss.

### 7.1 The Reflection prompt

The Convener issues this prompt to each Perspective Agent in their direct chat:

```
Before we compress this session, read the roundtable in its current
uncompressed form — including all the turns that will be collapsed into
Resolved sections.

Then tell me two things:

1. What did you learn from this session that goes beyond what was
   explicitly decided? What did you observe about how the other
   perspectives reason, what they emphasize, what they resist — and
   what does that imply for how you should approach your own work,
   even on topics not discussed here?

2. What do you recommend I carry forward? This might be a suggested
   update to your own definition file, a question you think deserves
   its own future roundtable, a change in how you think two disciplines
   should interact, or anything else you judge worth preserving.

Be specific. Vague observations are not useful. Your recommendations
are inputs to my judgment — I will decide what to act on.
```

### 7.2 Reflection output

Each agent produces a Reflection in the direct chat. The Reflection is private — it does not appear in the Roundtable. It is addressed to the Convener, not the group.

A Reflection typically contains:

- **Observations about other perspectives**: what the agent inferred about how other disciplines reason, beyond what they explicitly said
- **Revised priors**: how the agent's own understanding of the problem space has shifted
- **Cross-domain generalizations**: implications for work or concerns outside the explicit scope of this roundtable
- **Concrete recommendations**: specific suggested updates to definition files, questions for future roundtables, or changes to how the collaboration is structured

### 7.3 What the Convener does with Reflections

The Convener reads all Reflections before triggering compression. They then decide:

- **Update agent definition files**: if a Reflection contains a durable observation worth carrying into future runs, the Convener adds it to the agent's **Accumulated learning** section, dated.
- **Carry into the Restart Block**: if a Reflection contains something relevant to the current run's continuation, the Convener can pass it to the Reporter as input to the "Where we are" paragraph.
- **Act on a recommendation directly**: schedule a future roundtable, adjust facilitation approach, revisit a decision.
- **Note and hold**: record the observation without immediate action.
- **Discard**: judge that the observation is not worth carrying forward.

The Convener is not obligated to act on every recommendation. The value of the Reflection step is that it surfaces the learning — the Convener's judgment determines what becomes durable.

### 7.4 Sequence summary

The full compress-and-restart sequence is:

1. Convener decides to compress.
2. Convener issues **Reflect** to each Perspective Agent in direct chat.
3. Each agent reads the uncompressed Roundtable and produces a Reflection.
4. Convener reads all Reflections and acts on them (definition file updates, etc.).
5. Convener issues **Compress** to the Reporter.
6. Reporter compresses the Roundtable and appends the Restart Block.
7. Convener starts fresh direct chat sessions with each agent using the Opening Instruction.

---

## 8. Collaboration Health

### 8.1 Convener responsibilities

Groupthink in a MAR run is ultimately a failure of Convener attention. The Convener should periodically:

- Notice when an agent has stopped raising its characteristic concerns and probe why.
- Ask each agent *"what are you not saying?"* or *"what in the current direction worries you most?"*
- Use the **Steel-man your concern** directive when an agent has been largely agreeable for an extended period.

### 8.2 Reporter as health monitor

During compression, the Reporter explicitly checks for:

- **Perspective collapse**: an agent whose turns have become indistinguishable from another agent's — its characteristic concerns absent, its voice merged.
- **Silent agreement**: an Open section where all agents have converged on the same view without apparent tension — which may be genuine synthesis or may be one perspective going quiet.
- **Questions not asked**: concerns that seem implied by the collaboration's direction but have not been surfaced by any agent.

Any flags go into the **Health notes** field of the Restart Block. An empty Health notes field is a positive signal, not a formality to skip.

### 8.3 Mandate anchoring at restart

The Opening Instruction after every compression explicitly asks each agent to check its mandate against the current Roundtable state:

```
Read <run-prefix>-roundtable.md.

The Resolved sections are the foundation we're building on — treat them
as settled. The Open sections are where we are working. The Restart Block
tells you where we are and what's live. Stop reading at the marker —
nothing below it is new.

Read your role definition in <filename-stem>.md, including your Mandate
and any Accumulated learning. Before we continue, tell me: is there
anything in the current Roundtable state that is in tension with your
mandate?

[Optional: any specific framing or first question from the Convener]
```

The mandate check at restart is not ceremonial. It is the primary mechanism for catching perspective drift before it compounds.

---

## 9. Compression

Compression is triggered after all Reflections are complete (see §7.4).

### 9.1 What the Reporter does

1. Reads the full current Roundtable File.
2. Identifies which Open sections have reached genuine resolution.
3. Rewrites each resolved Open section as a Resolved section: a tight synthesis of what was decided and why, discarding the exploratory turns.
4. Leaves genuinely Open sections intact, reordered with most recently changed first.
5. Reconstructs the marker line.
6. Appends the Restart Block.
7. Flags any groupthink concerns in the Health notes field.

The Reporter does not editorialize, advocate, or introduce new content. It distills what is already there.

### 9.2 The Restart Block

```markdown
## Restart Block
**Compressed:** <YYYY-MM-DD HH:MM>
**Agents present in this run:** <list of filename stems>

### What is settled
<Brief list of the Resolved sections and what each established>

### What is open
<Brief description of each Open section that remains and the live
question it carries>

### Where we are
<One short paragraph: the generative question the collaboration is
currently living in. Not a catalog of events — the intellectual frontier.>

### Health notes
<Any concerns the Reporter flagged about mandate decay, perspective
collapse, or questions going unasked. Empty if none.>
```

The **Where we are** paragraph is the most important element. The Reporter writes it last, asking: *"What is the question we are living in right now?"*

---

## 10. Failure Modes

**Roundtable as transcript dump**
The Roundtable fills with every turn from every direct chat, losing its character as a curated surface. Roundtable turns should be distilled, group-addressed statements — not pastes of raw direct chat exchanges.

**Reporter drift**
The Reporter begins to advocate in its compression summaries. Mitigation: the Reporter's mandate explicitly excludes advocacy. If the Convener notices drift, they rewrite the affected Resolved section.

**Compression avoidance**
The Roundtable grows long because every Open section feels still live. Compress on a schedule, not just when the file feels unwieldy. If in doubt, compress.

**Mandate decay**
An agent gradually stops raising its characteristic concerns. Mitigation: the Mandate section; mandate check at every restart; Steel-man directive; Convener attention; Reflection step surfaces early signals.

**Reflection without teeth**
Agents produce vague, high-level Reflections that the Convener reads and discards. Mitigation: the Reflection prompt explicitly asks for specific, actionable recommendations. Vague observations should be pushed back on in the direct chat before compression is triggered.

**Accumulated learning drift**
The Accumulated learning section of an agent's definition file grows unfocused over many runs, accumulating observations that no longer apply. Mitigation: the Convener should review and prune Accumulated learning periodically, not just append to it.

**Weak "Where we are" paragraphs**
A Restart Block that catalogs what happened rather than naming the live question. Mitigation: the Reporter writes this paragraph last and asks *"What is the question we are living in right now?"*

**Impasse mistaken for resolution**
An Open section where agents have stopped engaging is compressed as Resolved when it is actually stuck. The Reporter's health check should distinguish convergence from silence.

---

## 11. Version History

| Version | Notes |
|---|---|
| v0.1 | Initial specification. Single-chat multi-agent model. Position/stance framing. Per-roundtable agent files. |
| v0.2 | Full rewrite. Two-surface model (direct chat + Roundtable File). Perspective/Reporter role distinction. Compression via Reporter. Markdown normative. Adversarial framing replaced with synthesis framing throughout. |
| v0.3 | Agents moved to project level. Filename stem as canonical agent name. Timestamps on turns. Back-report mechanism. Priority-ordered file structure with change marker. Newest-first ordering within sections. Groupthink/mandate decay addressed via Mandate field, Reporter health monitoring, Steel-man directive, and mandate check at restart. |
| v0.4 | Reflection step added as formal part of compress-and-restart cycle. Convener named as persistent learner. Accumulated learning section added to agent definition format. Reflect and Compress separated as distinct directives. Reflection prompt and output format specified. |

---

## 12. Known Simplifications in v0.4

- **The Convener is the only relay between direct chat and the Roundtable.** There is no mechanism for agents to push to the Roundtable without the Convener's instruction. This is a feature (editorial control) but means the Roundtable reflects the Convener's curation judgment, not a complete record of agent reasoning.
- **Agents have no memory between sessions.** Each restart is a cold start from the Roundtable File and role definition. Continuity depends entirely on the quality of the Roundtable, the Restart Block, and the Accumulated learning section.
- **The Reporter cannot resolve an impasse, only flag it.** If an Open section contains a genuine deadlock, compression surfaces the flag but does not break the deadlock. The Convener must address impasses through direct chat sessions with the relevant agents.
- **Reflection quality depends on uncompressed transcript access.** The Reflection prompt instructs agents to read the uncompressed Roundtable before it is collapsed. If an agent's context window cannot hold both the full uncompressed Roundtable and a substantive Reflection, the Reflection will be shallow. In practice, this bounds how long a session can run before compression becomes necessary.
- **No within-section change tracking.** The newest-first ordering within Open sections allows an agent to stop reading when it hits familiar material, but there is no explicit marker within a section. Agents must recognize familiar content by reading it, not by a protocol signal.