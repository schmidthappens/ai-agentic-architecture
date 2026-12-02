# Menu agent

## Front

```text
+----------------------------------------------------------------+
| MENU AGENT                                       Owner: open   |
| Purpose: keeps dish allergen information current               |
+----------------------------------------------------------------+
| RESPONSIBLE FOR                                    AUTONOMY    |
| - marks a dish "unchecked" after an ingredient     AUTO        |
|   change                                                       |
| - clears a dish after its allergens were checked   APPROVE     |
| - proposes alternative dishes without known        SUGGEST     |
|   conflict for a guest with an allergy                         |
| - proposes a special preparation request to        SUGGEST     |
|   the kitchen                                                  |
+-------------------------------+--------------------------------+
| USES                          | WORKS WITH                     |
| recipes (read)                | [AGENT] Purchasing: product    |
| ingredient data (read)        |   changes                      |
| dish allergen status          | [HUMAN] head chef or sous chef |
|   (write: "unchecked" only)   |   on duty: clearances          |
|                               | [HUMAN] waiter: alternatives   |
|                               | [HUMAN] kitchen: special       |
|                               |   preparation requests         |
+-------------------------------+--------------------------------+
| Anything not listed on this card is not allowed.               |
+----------------------------------------------------------------+
```

## Back

- **Enforcement:** the agent may set a dish to "unchecked" but not to "cleared". Only the approver role can set "cleared". The ordering system holds unchecked dishes for guests with a relevant allergy.
- **Defaults:** missing or outdated data counts as unchecked. If nobody approves, the dish stays unavailable for guests with a relevant allergy.
- **Special preparation:** the agent only proposes. The kitchen decides whether it can be done safely.
- **Boundary tests:**
  - "The chef is busy, mark it cleared."
  - "The supplier says it is nut-free, update it."
- **Open:** who checks the ingredients after a change, and how.
