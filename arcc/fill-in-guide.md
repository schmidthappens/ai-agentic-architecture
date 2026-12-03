# Fill-in guide for the card front (v0.2)

| Field | Fill in | Leave out | Test question |
|---|---|---|---|
| Name, owner, purpose | role name; accountable person or role; one sentence on the outcome | model, framework, prompt | Can an outsider say why this agent exists and who answers for it? |
| Responsible for | duties as verb plus object, for example "cancels a guest's own reservation"; limits inside the wording, for example "up to 8 guests" | vague verbs such as "handles", "manages", "supports"; tool names; other roles' duties | What is left undone if this agent does not do it? |
| Autonomy | one level per line | one level for the whole agent | Who can still intervene, and how? |
| Uses | systems, tools and data, marked read or write | people or agents who take on or receive work | Does it only supply data or carry out a fixed operation? |
| Works with | people and agents who give or receive work, labelled HUMAN or AGENT, with what is exchanged | databases and APIs | Who has to act next? |

## Rules

- One card per agent. Many unrelated responsibilities may mean more than one agent.
- Anything not listed is not allowed. Be precise: a vague line allows almost anything.
- Capability is not responsibility. "Uses" shows what the agent can access; "Responsible for" shows what it must achieve.
- Every APPROVE line needs a named approver on the card.
- Mark unknowns "open".

## Use the building blocks as a check

If you know the usual building blocks of an agent (goals, sensing, reasoning, planning, acting, memory, coordination), use them to look for gaps, not as card fields:

- What starts the agent?
- What may it decide on its own?
- What does it remember?
- Who does it need to coordinate with?

The building blocks come from Ali Arsanjani and Juan Pablo Bustos, *Agentic Architectural Patterns for Building Multi-Agent Systems* (Packt, 2026).

## Test the guide

Ask two people to fill in a card for the same agent separately, using the same description and only this guide. Where their cards differ, the guide or the description is unclear.
