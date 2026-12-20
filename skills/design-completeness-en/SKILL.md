---
name: design-completeness-en
description: "Use when designing or reviewing a structure, feature classification, or evaluation framework that calls for a systematic breakdown. Not for routine code changes."
---

# My Design Philosophy: The Design Completeness Principle

An original design principle by [DeTing1998](https://github.com/DeTing1998).

**A design should logically cover the whole of what it is intended to design.**

The purpose determines what judgment the design must support. The viewpoint is that of the person who needs to make that judgment. Anything that would change the judgment or how a case is handled should be visible in the structure.

Start with the design object as a whole and decompose it from the top down, one level at a time. The top level is the entire object as defined by the scope of the design.

**Completeness must hold at every level.** The parts of each whole must together cover that whole in full. Different parts call for different amounts of detail, so the breakdown can stop at different levels.

**The completeness of a design should be self-evident.** The structure itself should show what the groups are based on and where their boundaries lie. It should not need an explanation added after the fact to make it look complete.

## Example 1: A dictionary shows how to choose a division

- **You have heard a Chinese character pronounced but do not know how it is written.** You know its pronunciation, so it makes sense to look it up by pinyin.
- **You see a Chinese character but do not know how to pronounce it.** You know its written form, so it makes sense to look it up by radical, the component used to index it.

The dictionary and the goal of looking up a character are the same. It can even be the same reader. **What the reader already knows changes which entry point and structure are appropriate.**

**Viewpoint is about more than who is looking. It also concerns where they start, what they already know, and what they need to find out.**

## Example 2: A deck of cards shows how to keep every level complete

**The whole: a 54-card deck, including both jokers.**

- **Division 1: By whether a card has a suit.**
  - Has a suit (52 cards): hearts, diamonds, spades, and clubs, 13 cards each.
  - Has no suit (2 cards): big joker and little joker, one card each.
- **Division 2: By whether a card has a standard rank from ace to king.**
  - Has a standard rank (52 cards): ace through king, 13 groups of four cards each.
  - Has no standard rank (2 cards): big joker and little joker, one card each.

Both divisions cover the same deck. Whenever a group is divided further, its subgroups together cover that group in full.

## Counterexamples 1: The same deck of cards

| Mistake | Example |
|---|---|
| **Mixing levels** | The first level is supposed to distinguish cards with and without a suit, but lists “suited cards, big joker, little joker.” No cards are missing, yet the two jokers belong one level down, under “cards without a suit.” |
| **Switching criteria at the same level** | Divide the suited cards into “hearts, diamonds, spades, club face cards, club non-face cards.” All 52 cards are present, but the first three groups follow suit alone while clubs are split again by rank. |
| **Leaving a gap** | List only hearts, diamonds, and spades under “suited cards.” All 13 clubs are missing. |
| **Complete but not self-evident** | The actual groups are red cards, black cards, and jokers, but the result only says “Group 1: 26 cards; Group 2: 26 cards; Group 3: 2 cards.” No cards are missing, yet the basis of the division is invisible. |

## Counterexamples 2: Five ways to misstructure the same support center

**Baseline:** The top level is organized by what the customer wants to do: “Start a service request” or “Check request status.” Under “Start a service request” are “Request a return,” “Request an exchange,” and “Request a repair.”

| Mistake | Example |
|---|---|
| **Mixing levels** | Move the return, exchange, and repair request options up beside “Check request status.” No feature is missing, but the intended hierarchy has been flattened. |
| **Switching criteria at the same level** | Add “Expedited” beside “Return,” “Exchange,” and “Repair.” The first three are service types; “Expedited” is a priority that could apply to any of them. |
| **Leaving a gap** | Let customers start return and exchange requests, but omit repair requests. |
| **Complete but not self-evident** | All three services are available, but they are hidden under “Order Details,” “Contact Support,” and “Manage Devices.” The entry points alone do not show which services are available. |
| **Forcing two classifications into a single hierarchy** | Both “Start / Check status” and “Return / Exchange / Repair” can cover the whole support center, but the design puts **all returns, exchanges, and repairs** under “Start.” Checking a return's status belongs to returns, but not to starting a request. “Request a return” can go under “Start”; “All returns” cannot. |
