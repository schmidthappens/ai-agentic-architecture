# Fill-in guide for the card front (v0.2)

| Field | Fill in | Leave out | Test question |
|---|---|---|---|
| Name, owner, purpose | role name; accountable person or role; one sentence on the outcome | model, framework, prompt | Can an outsider say why this agent exists and who answers for it? |
| Responsible for | duties as verb plus object, for example "cancels a guest's own reservation"; limits inside the wording, for example "up to 8 guests" | vague verbs such as "handles", "manages", "supports"; tool names; other roles' duties | What is left undone if this agent does not do it? |
| Autonomy | one level per line | one level for the whole agent | Who can still intervene, and how? |
| Uses | systems, tools and data, marked read or write | humans or agents who take on or receive work | Does it only supply data or carry out a fixed operation? |
| Works with | humans and agents who give or receive work, labelled HUMAN or AGENT, with what is exchanged | databases and APIs | Who has to act next? |

## Rules

- One card per agent. Many unrelated responsibilities may mean more than one agent.
- Anything not listed is not allowed. Be precise: a vague line allows almost anything.
- Capability is not responsibility. "Uses" shows what the agent can access; "Responsible for" shows what it must achieve.
- Every APPROVE line needs a named approver on the card.
- Mark unknowns "open".
- A memory that outlives one run is data: list it under "Uses" as read or write, and describe what it keeps on the back.

## Building blocks as a check

If you know the usual building blocks of an agent, use them to look for gaps. The table shows where each one lives on the card, or why it is left out.

| Building block | Where it lives on the card | Gap check |
|---|---|---|
| Goals | Purpose, Responsible for | What is left undone if the agent stops? |
| Sensing | Back: Triggers and inputs; front: Uses (read) | What starts the agent? |
| Reasoning | Left out on purpose: no model, framework or prompt | Shown only through autonomy levels and decision limits |
| Planning | Back: Decision and planning limits | When must it stop and hand over? |
| Acting | Responsible for; Uses (write) | What may it change, and on its own? |
| Memory | Back: Memory; front: Uses, if it persists beyond one run | What does it remember, for how long, who can see it? |
| Coordination | Works with; back: Critical handoffs | Who does it need to coordinate with? |

The building blocks come from Ali Arsanjani and Juan Pablo Bustos, *Agentic Architectural Patterns for Building Multi-Agent Systems* (Packt, 2026).

## Test the guide

Ask two people to fill in a card for the same agent separately, using the same description and only this guide. Where their cards differ, the guide or the description is unclear.
