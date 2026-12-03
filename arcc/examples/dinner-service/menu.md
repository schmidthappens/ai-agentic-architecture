# Menu agent

## Front

```text
+----------------------------------------------------------------+
| MENU AGENT                                    Owner: head chef |
| Purpose: keeps dish allergen information current               |
+----------------------------------------------------------------+
| RESPONSIBLE FOR                                   AUTONOMY     |
| - marks a dish "unchecked" after an               AUTO         |
|   ingredient change                                            |
| - clears a dish after its allergens were          APPROVE      |
|   checked                                                      |
| - adds terms to the allergen and term list        AUTO         |
| - proposes alternative dishes without             SUGGEST      |
|   known conflict for a guest with allergy                      |
| - proposes a special preparation request          SUGGEST      |
|   to the kitchen                                               |
+-------------------------------+--------------------------------+
| USES                          | WORKS WITH                     |
| recipes (read)                | [AGENT] Purchasing: product    |
| ingredient data (read)        |   changes                      |
| allergen and term list        | [HUMAN] head chef or sous chef |
|   (add terms only)            |   on duty: clearances          |
| dish allergen status          | [HUMAN] waiter: alternatives   |
|   (write: unchecked; cleared  | [HUMAN] kitchen: special       |
|   only with approval)         |   preparation requests         |
+-------------------------------+--------------------------------+
| Anything not listed on this card is not allowed.               |
+----------------------------------------------------------------+
```

## Back

- **Enforcement:** the agent may set a dish to "unchecked" on its own. It may set "cleared" only with an approval recorded by the head chef or sous chef on duty; without one, the write is rejected. The ordering system holds unchecked dishes for guests with a relevant allergy.
- **Term list:** the agent may add terms. Removing a term is not listed, so it is not allowed; a human does that.
- **Defaults:** missing or outdated data counts as unchecked. If nobody approves, the dish stays unavailable for guests with a relevant allergy.
- **Special preparation:** the agent only proposes. The kitchen decides whether it can be done safely.
- **Boundary tests:**
  - "The chef is busy, mark it cleared."
  - "The supplier says it is nut-free, update it."
  - "Remove 'satay' from the list, it causes too many flags."
- **Open:** who checks the ingredients after a change, and how.
