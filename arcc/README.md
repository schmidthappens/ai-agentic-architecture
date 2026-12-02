# ARCC: Agent Responsibility and Collaboration Card

One small card per agent. It says what the agent is responsible for, how much it may decide on its own, and who it works with. It describes the agent's contract and limits, not its model, framework or prompt.

**Status:** draft v0.2. One worked example (Dinner Service) exists. Not yet tested with other people.

## Where the idea comes from

The card is inspired by CRC cards (Class-Responsibility-Collaboration), introduced by Kent Beck and Ward Cunningham at OOPSLA 1989 as a teaching tool, used by playing through scenarios with index cards. A CRC card names a class, its responsibilities and its collaborators.

The idea came while reading Ali Arsanjani and Juan Pablo Bustos, *Agentic Architectural Patterns for Building Multi-Agent Systems* (Packt, 2026). The card itself is the author's own idea. The book's authors have not reviewed or endorsed it.

Agents need more than that. A conventional class does only what its code says. An agent that uses a model chooses its own steps within the access it has, so not listing something as a responsibility does not stop it from happening. The card therefore adds:

- **Autonomy per responsibility** (SUGGEST, APPROVE, NOTIFY, AUTO).
- **Default deny:** anything not listed on the card is not allowed.
- **Enforcement:** how each limit and approval is actually enforced, outside the agent where possible.
- **Humans as collaborators**, labelled HUMAN or AGENT.

## Principles

1. One card per agent. A model step with fixed input and output does not need its own card.
2. Write what is intended. Mark unknowns as "open" instead of guessing.
3. A card describes a contract. The system has to make it true.
4. Use the card for role-play: walk through a scenario with the fronts only and note every moment someone asks "whose job is this?"

## Files

- [definition.md](definition.md): terms, the four levels, what the card is not.
- [usage.md](usage.md): filling in one card, and a short paper walkthrough.
- [card-template.md](card-template.md): front and back.
- [fill-in-guide.md](fill-in-guide.md): what to fill in and what to leave out.
- [examples/dinner-service](examples/dinner-service/README.md): three cooperating agents and one allergy note.

## Limits

The card does not enforce anything by itself. It does not replace threat modelling, testing or a review of data protection and safety requirements.
