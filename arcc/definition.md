# Definition

An **ARCC** (Agent Responsibility and Collaboration Card) is a one-page contract for one agent. It states what the agent is responsible for, how much it may decide on its own for each responsibility, what it uses, and who it works with. Anything not on the card is not allowed.

It describes responsibility, not implementation. It says nothing about the model, framework or prompt.

## Terms

| Term | Meaning |
|---|---|
| **Agent** | A component that uses a model to choose its own steps within the access it has. A fixed model step with a fixed input and output is part of an agent, not an agent of its own. |
| **Responsibility** | A short statement of the form verb plus object ("books available tables"). One line per responsibility. |
| **Autonomy** | How much a person is involved in one responsibility: SUGGEST, APPROVE, NOTIFY or AUTO. Set per responsibility, not per agent. |
| **Uses** | Systems, tools and data the agent touches, each marked read or write. |
| **Works with** | Those who hand work to the agent or receive work from it, each labelled HUMAN or AGENT. |
| **Default deny** | A responsibility, tool or data source that is not listed is not allowed. |
| **Critical handoff** | A handoff where a mistake or a miss causes harm. It needs a receiver, an acknowledgement and a fallback if nobody acknowledges. |
| **Enforcement** | The mechanism, outside the agent where possible, that makes a limit true. "Instruction only" means that only the prompt holds the rule. |

## The four autonomy levels

| Level | A person ... |
|---|---|
| SUGGEST | decides and acts. The agent only proposes. |
| APPROVE | approves before the agent acts. |
| NOTIFY | is informed after the agent acts and can intervene. |
| AUTO | is not routinely involved. Actions are logged. |

These four levels are the scale of this card. Common terms such as human-in-the-loop or human-on-the-loop are used differently across sources, so read any mapping to them as a rough comparison, not an equivalence.

## What the card is not

- It does not enforce anything by itself. The system has to make it true, for example with write permissions.
- It is not a security review, a threat model or a compliance document.
- It is not a registry entry and does not describe how an agent is discovered or called.

## Parts

- **Front:** name, owner, purpose, responsibilities with levels, uses, works with, and the default-deny line. See [card-template.md](card-template.md).
- **Back:** enforcement, boundary tests, trust in inputs, critical handoffs, approvals, success measure, triggers, memory, stop and override, failure handling.
