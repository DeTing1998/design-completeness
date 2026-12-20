# Design Completeness

[中文版](README.md) · **English**

An original design principle by [DeTing1998](https://github.com/DeTing1998).

> A design should logically cover the whole of what it is intended to design.

The Design Completeness Principle is about **choosing how to divide a whole, keeping each level complete, and making that completeness self-evident**. It applies to product structures, evaluation frameworks, and other designs that start from a whole.

- **How to divide it:** The purpose determines what judgment the design must support. The viewpoint determines where to look from.
- **How to keep it complete:** Start with the whole. At each level, the parts must collectively cover their immediate parent in full.
- **How deep to go:** Different parts need different levels of detail, so they can stop at different levels.
- **How to see that it is complete:** The structure itself should show the basis and boundaries of the division.

[Read the full principle, examples, and counterexamples](skills/design-completeness-en/SKILL.md). A dictionary shows how to choose a division; a deck of cards shows how to keep each level complete. Two sets of counterexamples show common structural mistakes.

## Use it in Codex

Copy the [`design-completeness-en`](skills/design-completeness-en) folder into the user-level skill directory `~/.agents/skills/` or into `.agents/skills/` in a single repository. Select **Design Completeness Principle** or invoke it explicitly with `$design-completeness-en`.

Try this:

> Use `$design-completeness-en` to design an evaluation framework for a desktop tool.

This skill contains only the principle and examples. It has no scripts or runtime dependencies. You can read it on its own or invoke it when a task calls for a structured breakdown.

[Codex Skills documentation](https://learn.chatgpt.com/docs/build-skills)
