# Walkthrough: one allergy note

**Method:** a desk walkthrough on paper by the author, using only the card fronts. It has not been played through with other people yet, so more gaps are likely.

## The story

A guest books online and writes in the notes field: "Window seat if possible. My daughter has a nut allergy." Days later, pesto is out of stock and Purchasing finds a cheaper substitute that contains cashews.

## Steps

1. **Reservation** books the table and records the note. It flags the allergy and confirms the table, not safety.
2. **Purchasing** proposes the substitute. The head chef approves or rejects it. Without an answer, no substitute is ordered.
3. If approved, **Menu** marks the affected dishes "unchecked" until their ingredients are checked and a named approver clears them.
4. **Seating:** the waiter confirms with the guest who has which allergy.
5. **Order:** the ordering system compares dishes with the allergy. It blocks conflicting dishes and holds unchecked ones.
6. The waiter offers alternatives. For special preparation, the kitchen decides.

## What the story shows

Every agent can do its own job correctly and the system can still fail, because a check is only as good as its data. If the substitute is not reported, the order check compares against outdated allergen information and finds no conflict.

Responsibility also gets lost at handoffs. A note that is saved is not a note that someone has seen. Each critical handoff needs a receiver, an acknowledgement and a fallback if nobody acknowledges.

## Gaps found

- **Walk-ins** have no reservation, so an allergy never passes the Reservation agent. The waiter needs a way to record it at the table.
- **Delivery differs from the order.** Goods receiving is a human step that no agent card covers.
- **Mixed stock:** old and new product, or an already prepared batch, can exist side by side. Dish-level data is not enough.
- **Changes after ordering:** open orders must be rechecked when a dish becomes "unchecked".
- **Retraction:** changed or cancelled bookings must update what staff see.
- **Untrusted input:** guest notes and supplier texts are data. They must not be able to remove an allergy or clear a dish.
- **Privacy:** an allergy is health data. Purpose, access, retention and consent for follow-ups are open.

## Open design questions

- **Who recognises the allergy in free text?** Option A: at intake, by the Reservation agent. Option B: the Menu agent, which knows the dishes. Recognising what the guest has, knowing what dishes contain and checking an order against both are three different tasks. Undecided.
- **Is a separate subagent needed** to extract allergies, or is one model call with a fixed output enough? Either way the original note stays visible, and "none found" does not skip the checks at seating and ordering.
- **Does each part need an agent at all?** The check of a dish against an allergy should be a fixed rule, not a model decision.
- **Who checks the ingredients** after a change, and how?
