# MAR Design Rationale
## Why the Multi-Agent Roundtable works the way it does

---

## The problem

A human working across multiple AI-assisted design projects faces a relay problem: when two design efforts have significant dependencies, the human carries reasoning between them manually. This relay is lossy — summaries compress nuance — and weak — each AI responds to the human's description of the other's reasoning, not the reasoning itself.

The deeper goal is to approximate what happens in a human roundtable: participants with distinct expertise and priorities thinking together, where the outcome is not just a set of decisions but genuine synthesis — and where participants learn things that generalize beyond what was explicitly discussed.

---

## Core design constraints

**LLMs have no persistent memory.** An agent's continuity across sessions must be carried entirely in files. This shapes everything: the Roundtable File is not a convenience, it is the agent's only continuity mechanism.

**Context windows are finite and shared.** A single conversation cannot grow indefinitely. The protocol must have a principled compression mechanism, not just hope that sessions stay short.

**There is no native multi-agent infrastructure.** MAR simulates multi-agent dialogue using single-agent conversations and shared files. The human is the coordination layer.

**The human's cognitive load is real.** Every design decision that adds overhead to the Convener is a cost. The protocol should reduce lossiness without replacing it with complexity.

---

## Key design decisions and their rationale

### Two communication surfaces, not one

Early thinking explored a single shared chat where all agents participate simultaneously. This was abandoned because context weight grows equally for all agents regardless of relevance, and because there is no way to have extended focused work with one agent without polluting the others' context.

The two-surface model — direct chat for development, Roundtable File for inter-agent dialogue — separates exploration from record. The direct chat is where thinking develops; the Roundtable is where it is committed. The Convener's editorial judgment at the boundary is not a bottleneck, it is a feature: it keeps the shared surface from becoming a transcript dump.

### The Roundtable File is curated, not exhaustive

Agents write Roundtable turns addressed to the group, not to the Convener. The Convener decides when something is worth the group's attention. This means the Roundtable reflects the Convener's curation judgment — which is accepted as a deliberate tradeoff. A complete record would be noisier and harder for agents to read efficiently.

### Priority ordering, not chronological ordering

The Roundtable File orders sections by recency of change, with newest turns first within sections. This allows agents re-reading after a gap to stop when they reach familiar material, reducing token consumption. The cost is that the file is not a readable narrative — it is a working document. This tradeoff is accepted because agents are the primary readers, not humans seeking a coherent story.

### Compress-and-restart as the single maintenance operation

An earlier version separated mid-session compression (pruning dead weight without restarting) from full restart. This was collapsed into a single operation in the interest of simplicity for a first implementation. The cost is that there is no way to lighten context mid-flight; sessions must end at a natural breakpoint. This simplification is flagged in the spec as a known limitation.

### The Reporter as a distinct role

Compression requires neutral judgment: what has actually landed versus what is still live? Assigning this to a Perspective Agent would introduce bias — they would unconsciously preserve their own framing. A dedicated Reporter role with an explicit mandate against advocacy solves this cleanly. The Reporter also serves as a health monitor during compression, which is a natural fit: it reads the full uncompressed transcript and is well-positioned to spot perspective collapse or silent agreement.

### Agents are project-level, roundtables are run-level

Agents represent stable disciplinary perspectives that persist across many collaborations. Defining them per-roundtable would require re-specifying the same expertise repeatedly and would prevent learning from accumulating. The run-specific prefix applies only to the Roundtable File; agent definitions are a shared project resource.

### The Reflection step

The most significant addition beyond basic compression. Human roundtable participants don't just decide — they learn things that generalize outside the explicit scope of the meeting. Without a formal mechanism to capture this, MAR would lose the texture of how reasoning unfolded the moment compression discards the turns.

The Reflection step is positioned deliberately: after the decision to compress but before the Reporter acts, while the uncompressed transcript is still available. Agents read the full transcript and surface observations that go beyond explicit decisions — what they inferred about how other perspectives reason, what that implies for their own work, what they recommend the Convener carry forward.

The Convener decides what becomes durable. Recommendations go into the agent's **Accumulated learning** section, dated, building a richer instrument over time. The division of labor is intentional: agents surface the learning, the Convener judges what to keep. The alternative — agents updating their own definition files — was rejected because it removes human oversight from a mechanism that shapes all future behavior.

### Mandate decay and groupthink

LLMs are agreement-prone. Without explicit countermeasures, agents drift toward consensus, losing the value of distinct perspectives. Three mechanisms work together:

- The **Mandate** field in agent definitions gives agents something specific enough to defend, and to recognize when it is being compromised.
- The **mandate check at restart** forces each agent to re-examine the collaboration through its own lens before continuing.
- The **Steel-man directive** gives the Convener a forcing function when an agent has been too agreeable.
- The **Reporter's health monitoring** during compression catches drift that the Convener may have missed.

---

## Tensions that remain unresolved

**Relay vs. noise.** The Convener as sole relay between direct chat and Roundtable reduces noise but reintroduces lossiness at the curation step. There is no mechanism for an agent to push something to the Roundtable on its own judgment. This is a deliberate choice, but it means the Roundtable is only as good as the Convener's attention.

**Reflection depth vs. context limits.** A Reflection requires reading the full uncompressed Roundtable. If a session runs long, context pressure will make Reflections shallow. The protocol's response is to treat this as a natural forcing function toward more frequent compression — but this bounds session length in ways that may sometimes feel premature.

**Agent continuity is fragile.** Everything an agent "knows" lives in its definition file and the Roundtable. A poorly written Restart Block or a weak Accumulated learning section degrades the agent's effectiveness over time. The protocol specifies formats but cannot enforce quality.

---

## What this is an instance of

The Convener's role — holding intent above the conversation, deciding what matters, carrying learning forward — is structurally identical to the problem that motivated the Intent Layer: humans think top-down, but most tools force bottom-up engagement. MAR is a live instance of that problem at the level of collaborative reasoning rather than software development. The design decisions here and the design decisions in the Intent Layer are in dialogue with each other.