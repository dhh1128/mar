# Setting Up a MAR-Enabled Claude Project

## 1. Create the Claude project
- Create a new Project in Claude.ai
- Give it a name that reflects the collaboration domain

## 2. Add the protocol spec to project knowledge
- Upload `MAR-spec-v0.4.md` (or current version) to the project knowledge

## 3. Create and upload agent definition files
One file per Perspective Agent, plus the Reporter. Filename stem is the canonical name.

**`security-hawk.md`**
```
# security-hawk
**Type:** Perspective
**Discipline:** Security architecture and threat modeling

## What this agent brings
...

## How this agent engages
...

## Mandate
...

## Accumulated learning
(empty)
```

**`ux-advocate.md`** — same structure, UX discipline

**`reporter.md`**
```
# reporter
**Type:** Reporter
**Discipline:** Neutral compression and synthesis

## What this agent brings
Reads the Roundtable without advocacy. Distills what is settled,
leaves what is live, flags collaboration health concerns.

## How this agent engages
Neutral, precise, non-evaluative. Does not take sides.

## Mandate
Never advocate. Never introduce new content. Distill only what
is already present. Flag groupthink rather than resolve it.

## Accumulated learning
(empty)
```

## 4. Create and upload the Roundtable File
Create an empty `<run-prefix>-roundtable.md` with just the marker line:

```
--- No new content below this line ---
```

Upload it to project knowledge.

## 5. Open agent chats
- Open one chat per active agent (e.g., one for `security-hawk`, one for `ux-advocate`)
- Open one chat for `reporter` (used only during compression)
- Give each chat a clear name matching the agent

## 6. Issue the Opening Instruction in each agent chat
```
Read MAR-spec-v0.4.md and your role definition in <filename-stem>.md.
You are participating in a MAR session. The roundtable file is
<run-prefix>-roundtable.md. Tell me when you are oriented.
```

## 7. Begin
You're ready. Use the turn vocabulary from §5 of the spec to direct agents.
When the Roundtable needs compression, follow the sequence in §7.4:
Reflect → act on Reflections → Compress → restart chats with the Opening Instruction from §8.3.