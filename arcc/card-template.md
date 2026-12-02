# ARCC card template (v0.2)

## Front

```text
+----------------------------------------------------------------+
| <AGENT NAME>                                     Owner: <who>  |
| Purpose: <one sentence: the outcome it owns>                   |
+----------------------------------------------------------------+
| RESPONSIBLE FOR                                    AUTONOMY    |
| - <verb + object>                                  <LEVEL>     |
| - <verb + object>                                  <LEVEL>     |
+-------------------------------+--------------------------------+
| USES                          | WORKS WITH                     |
| <system or data> (read/write) | [HUMAN|AGENT] <name>: <what>   |
+-------------------------------+--------------------------------+
| Anything not listed on this card is not allowed.               |
+----------------------------------------------------------------+
```

### Autonomy levels

| Level | Meaning |
|---|---|
| SUGGEST | The agent proposes; a person decides and carries it out. |
| APPROVE | The agent acts only after a person approves. |
| NOTIFY | The agent acts, then informs a person who can intervene or correct. |
| AUTO | The agent acts without routine human involvement; actions are logged. |

Autonomy is set per responsibility, not per agent.

## Back

- **Success measure:** how do we know it does its job?
- **Triggers and inputs:** what starts it, what does it read?
- **Decision and planning limits:** when must it stop and hand over?
- **Memory:** what does it keep, for how long, who can see it?
- **Critical handoffs:** receiver, acknowledgement, fallback if nobody acknowledges.
- **Approvals:** who approves, how long to wait, what happens without an answer.
- **Enforcement:** how default deny and each approval are enforced; write "instruction only" where nothing but the prompt holds the rule.
- **Trust in inputs:** which inputs may contain untrusted text.
- **Boundary tests:** tempting or likely requests the agent must refuse.
- **Stop and override:** who can stop it, and how quickly it takes effect.
- **Failure handling and observability:** what happens when it fails, and what is logged.
