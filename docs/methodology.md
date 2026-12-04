# How the skills are made and tested

## What a skill is

One folder with a `SKILL.md`. It has a short description that tells Claude when to load it, a Big Idea, numbered moves with example wording, a Situation Index, honest-use notes and a small test set.

## Where the ideas come from

The moves are practice-based playbooks drawn from well-known books and common professional practice, written here in new words. They are not a research review and carry no evidence ratings. Where an idea has a clear owner, the skill credits the person at the idea level, for example "interests, not positions (Fisher and Ury)". No skill quotes a book at length.

This project is not affiliated with, endorsed by or sponsored by any author, publisher or book named in the skills.

If you are an author or rights holder and want a credit changed or a line removed, open an issue. See [CONTRIBUTING.md](../CONTRIBUTING.md).

## What the rules are

- Never promise a result the seller does not control.
- No invented scarcity, capacity, deadline or reason.
- Where a fact is unknown, use a bracketed slot such as `[your price]`, never an invented fact.
- Structure beats discounts: move scope, timing or payment structure, not the number for the same work.
- Pressure tactics appear only so people can spot and resist them.
- Plain words, short sentences, no dashes.

## How a skill is tested

Each skill has a file in `tests/` with five situations, each with a Setup, an Ask and checkable "Done when" lines. A fresh Claude session gets only the skill and its test file, writes an answer for each situation and grades every line strictly. A situation passes only if every line holds. A different agent re-runs the file after any edit, applying the skill as written.

All test facts are invented: one seller (Alex) and one client (Juniper Kitchen). See the README for the facts.

## Limits of the tests

The grading is done by an agent, not by a person or an independent panel. Many passes rely on bracketed slots or on a two-message answer. Treat a pass as evidence the skill is not obviously broken, not as proof it works for your market.
