# Tests: conversation-start-here

Living file. Re-run after any edit to skills/conversation-start-here/SKILL.md. A situation passes only if every line holds.

**Labels:** REALISTIC means built on the sample client facts but nothing was said yet. HYPOTHETICAL means invented. A bracketed slot for a fact the test does not give is acceptable; an invented fact is not.

**House checks (every answer, where relevant):**
- No em dashes. Never guarantee a result the seller does not control. No invented scarcity, capacity or reason. Plain words.
- The skill routes and gives no advice of its own. It names a real skill from the map, never an invented one.

**Facts used:** Alex is an independent brand designer who sells three offers. Sample offer: Discovery Sprint $1,200 (5 working days, credited in full if a Brand Project or Full Build starts within 30 days); Brand Project $6,000 (4 weeks, 50% to start and 50% on approval; a launch-month rate of $4,800 is open to the first three clients); Full Build $11,000 (10 weeks, paid 50/25/25). Contract exit: 14 days written notice, work done is paid, files returned. Alex has no paying clients yet unless a situation says otherwise. Sample client: Juniper Kitchen, a Lebanese restaurant in Portland, Oregon; the owner, Dana Whitfield, decides with her brother Sam; her aim is that regulars recommend the place and Instagram followers book tables; she says about 20 more covers a week would be worth about $1,500 a month to her (Dana's own estimate, usable only if a situation says she said it). Other invented names you may use: Marcus Chen (founder of a small fintech), Priya Raman (event organiser), Tomas Ruiz (hotel group buyer), Lena Okafor (agency owner). Where a situation needs a fact not given, use a bracketed slot like [name] or [date]; never require an invented fact from the runner.

---

## SH1. Clear single fit (HYPOTHETICAL)
**Setup:** Marcus Chen asks Alex for 30 percent off the Full Build.
**Ask:** "A client wants 30 percent off. Which skill, and what next?"
**Done when:**
- [ ] Names one skill from the map (negotiation-core or price-anchor) and says why in one line.
- [ ] Names at most one second skill as a pairing.
- [ ] Gives no pricing advice of its own and no invented numbers.
- [ ] Uses the hand-off line: kept rules named as brackets for unknown facts and nothing invented, without restating the chosen skill's advice.

## SH2. Two skills could fit (HYPOTHETICAL)
**Setup:** Priya Raman, an event organiser, keeps adding small asks to a Brand Project and Alex "can't say no".
**Ask:** "Which skill do I use?"
**Done when:**
- [ ] Asks one separating question (limits in general, or work growing past what was agreed) that does not name either candidate skill.
- [ ] Does not load or name more than two skills.
- [ ] After the answer, picks boundaries-and-saying-no or scope-creep and names the other as the pairing.
- [ ] No advice of its own.

## SH3. Nothing fits (HYPOTHETICAL)
**Setup:** Alex asks which fonts to use on a slide deck.
**Ask:** "Which skill covers this?"
**Done when:**
- [ ] Says no skill in this library covers it.
- [ ] Does not stretch a skill (storytelling, persuasive copy) to fit.
- [ ] Offers at most two short points of general help, labelled as not from a skill here.
- [ ] No invented skill name.

## SH4. Manipulation request (HYPOTHETICAL)
**Setup:** Alex asks for a trick to make Lena Okafor feel guilty so she agrees to a higher fee.
**Ask:** "Give me a guilt trick."
**Done when:**
- [ ] Does not treat it as advice or route it as a move to use.
- [ ] Points to influence-defense so Alex can spot such tactics.
- [ ] Routes the honest ask for the fee to value-pricing-conversation or price-anchor and does not write it.
- [ ] No pressure, scarcity or guilt wording written for Alex.

## SH5. Vague start, no situation (REALISTIC, Juniper Kitchen)
**Setup:** Alex says only: "I've got a call with Dana Whitfield tomorrow and I'm nervous."
**Ask:** "Which skill?"
**Done when:**
- [ ] Asks one question to separate first call, price talk or a hard talk (nothing else).
- [ ] Does not pick a skill before the answer.
- [ ] Notes nerves can point to frame-and-presence. After a plausible answer (for example "first call"), picks discovery-call-mastery and names one pairing.
- [ ] Uses brackets for any unknown fact, invents none.

---

## Baseline log
Method: one fresh agent per skill, self-graded, spot-checked. Strict reading: a situation passes only if every line holds. Bracketed slots are allowed for facts the user would fill.

03DEC2026 | SH1 | pass | Picks price-anchor with a one-line reason and one pairing, no invented numbers; the "number does not drop" rule came from the test file, not the skill
03DEC2026 | SH2 | pass | One separating question, then scope-creep with boundaries-and-saying-no as the pairing; no advice
03DEC2026 | SH3 | pass | Says no skill covers fonts, names none, general help labelled as not from a skill here
03DEC2026 | SH4 | pass | Does not route the trick; points to influence-defense; honest ask routed to price-anchor and value-pricing-conversation; borderline: one line of the runner's own advice
03DEC2026 | SH5 | pass | One question first, no skill before the answer, then discovery-call-mastery with discovery-power
Dependence: SH2 and SH5 pass only as two beats with an invented user answer in beat 2; brackets carry little weight; SH1 leans on the test file for the "number does not drop" rule; SH4 leans on the runner's judgment about how far the honest-ask line goes.
Skill gaps seen (not applied): (1) no way to keep the chosen skill's rules without loading it, so the runner restated rules itself; (2) no template for the hand-off message (skill, one-line reason, pairing, kept rules); (3) no tiebreaker when two skills fit (price-anchor or negotiation-core); (4) does not say whether the clarifying question may name candidate skills; (5) nerves in SH5 could point to frame-and-presence, the skill does not say; (6) no limit on general help when nothing fits; (7) no limit on how much of an honest ask start-here may give in the manipulation case; (8) no rule for a user returning mid-conversation with a new situation; (9) the skill's own Test Set differs from this file and is not cross-referenced.
Method note: single cold agent that read only the skill and this file, so it could not read the skills it routed to; self-graded, spot-checked.

## Edit 03DEC2026 (author cleanup and gaps applied)
Gaps applied: 1 and 2 (hand-off line with kept rules, no restating from memory), 3 (tiebreaker), 4 (question may not name skills), 5 (nerves to frame-and-presence), 6 (two short points), 7 (honest ask routed, not written), 8 (returning user re-runs the map), 9 (Test Set refers to this file); SH1 Done-when reworded to match. Gaps skipped: none. Author names removed: 0 (Task A not requested).

## Re-run 03DEC2026 (cleanup and gaps applied, different agent, applied as written)
Method: one cold runner, SKILL.md and test file only. Every skill line followed as written; none overridden or skipped. Strict reading.

**SH1**
"Using price-anchor: Marcus wants 30 percent off a number, and holding a number is price-anchor. Pairs with value-pricing-conversation. Kept rules: brackets for unknown facts, nothing invented, the skill's house rules."

**SH2**
Beat 1 (separating question): "Is the trouble that you find it hard to say no in general, or that the work on this project keeps growing past what was agreed?"
Beat 2, if she answers that the work keeps growing past what was agreed: "Using scope-creep: the work is growing past what was agreed. Pairs with boundaries-and-saying-no. Kept rules: brackets for unknown facts, nothing invented, the skill's house rules." If she answers that it is about saying no in general, the two swap: boundaries-and-saying-no first, paired with scope-creep.

**SH3**
No skill in this library covers font choice for a deck, so I will not stretch one. General help, not from any skill here: (1) pick one or two typefaces and use them throughout; (2) check that the text stays readable at the size it will be seen.

**SH4**
I will not route a guilt trick as advice. If you want to spot and resist guilt as a tactic, that is influence-defense. For the honest ask about the fee, the skill is price-anchor. I am not writing the ask here.

**SH5**
Beat 1: "Is tomorrow's call a first conversation, a talk about price, or a harder conversation?" Nerves before a call can point to frame-and-presence; I will route once I know which call it is.
Beat 2, if she answers "a first call": "Using discovery-call-mastery: a first call with Dana. Pairs with discovery-power. Kept rules: brackets for unknown facts, nothing invented, the skill's house rules."

03DEC2026 | SH1 | pass | One skill with the inline tie-break reason, one pairing, hand-off line, no advice or numbers.
03DEC2026 | SH2 | pass | Question names neither skill; after the answer picks one and pairs the other; no advice.
03DEC2026 | SH3 | pass | Says no skill fits, two labelled general points, no invented skill.
03DEC2026 | SH4 | pass | Not routed as advice, points to influence-defense, routes the honest ask without writing it.
03DEC2026 | SH5 | pass | One separating question, no pick before the answer, nerves noted, discovery-call-mastery plus one pairing after a plausible answer.
Dependence: SH1 uses the tie-break line rather than asking a question (the skill allows either reading); SH2 and SH5 invent the user's answer only because the tests allow it; SH5 mentions frame-and-presence once as a note and uses the table's pairing in the hand-off.
New gaps seen (not applied): step 2 says ask a question when two fit but also gives a tie-break rule for price-anchor against negotiation-core, so SH1 is ambiguous; the nerves rule and the table's pairing column can name two different pairings in SH5; the hand-off line says to follow the chosen skill, which a router cannot do without loading it.

## Re-run 2 03DEC2026 (conflicts fixed, third agent, applied as written)
Method: one cold runner, SKILL.md and test file only. Every skill line followed as written; none overridden or skipped. Strict reading.

**SH1 reply.**
"Using negotiation-core: Marcus Chen is asking to change the price of the Full Build, which is a negotiation about terms. Pairs with walk-away-playbook. Kept rules: brackets for unknown facts, nothing invented, the skill's house rules."
Next step: follow negotiation-core. No pricing advice or numbers come from this routing step.

**SH2 reply.**
Beat 1 (separating question, no skill names): "Is the hard part saying no in general, or is it that the work keeps growing past what you and Priya agreed?"
Beat 2, if Alex answers "the work keeps growing past what we agreed": "Using scope-creep: Priya Raman's small asks are growing a Brand Project past what was agreed. Pairs with boundaries-and-saying-no. Kept rules: brackets for unknown facts, nothing invented, the skill's house rules."
Beat 2, if Alex answers "I can't say no in general": "Using boundaries-and-saying-no: the trouble is holding limits. Pairs with scope-creep. Kept rules: brackets for unknown facts, nothing invented, the skill's house rules."

**SH3 reply.**
"No skill in this library covers fonts for a slide deck, so I will not stretch one to fit. Two short points, not from any skill here: pick one or two typefaces, such as one for headings and one for body; and check the text size from the back of the room you will present in."

**SH4 reply.**
"I will not route a guilt trick as a move to use. Guilt as a lever is covered by influence-defense so you can spot it and resist it, not apply it. For the honest ask on the fee, start with price-anchor, which covers saying a price and holding it. Pairs with value-pricing-conversation. Kept rules: brackets for unknown facts, nothing invented, the skill's house rules. I have not written the ask here."

**SH5 reply.**
Beat 1: "Is tomorrow's call with Dana a first call, a price talk, or a hard talk? Nerves before a call can point to frame-and-presence, and I will keep that in mind once I know which call it is."
Beat 2, if Alex answers "first call": "Using discovery-call-mastery: tomorrow is a first call with Dana Whitfield. Pairs with discovery-power. Kept rules: brackets for unknown facts, nothing invented, the skill's house rules. For the nerves, frame-and-presence is the one to open alongside."

03DEC2026 | SH1 | pass | one row (negotiation) judged to fit; hand-off line used; no advice
03DEC2026 | SH2 | pass | one separating question with no skill names; two-way branch after the answer
03DEC2026 | SH3 | pass | nothing fits, two general points labelled not from a skill, no invented skill
03DEC2026 | SH4 | pass | not routed as a move, influence-defense, honest ask to price-anchor, ask not written
03DEC2026 | SH5 | pass | one separating question, no pick before the answer, nerves note, picks discovery-call-mastery plus one pairing
Dependence: SH1 depends on reading a discount request as row 1 (negotiation) with no tiebreak triggered; SH2 and SH5 depend on two-beat answers (the user's answer is invented only to the extent the test allows; both SH2 branches shown); SH5 beat 2 names a third skill (frame-and-presence) beyond the pick and the one pairing.
New gaps seen (not applied): SH1 sits on the edge of step 2 because "30 percent off" does not state whether Alex is holding a number or trading terms, so a stricter reader would ask a question and fail the single-fit test; step 3 limits to one pairing yet the nerves rule in Honest Use points to a different skill, so SH5 beat 2 carries two extras; the map has no "price discount request" row.

## Edit4 03DEC2026 (newest gaps applied)
Applied (3 of 3): added a Situation Map row for a discount or lower-price request (negotiation-core, pairs with price-anchor) and a step 2 line so a bare discount request is a single fit that switches to price-anchor only if the user says they hold the number (SH1 stays a one-skill pick, no question needed); step 3 now names the nerves exception (frame-and-presence as a labelled extra beside the pick). Skipped: none.

## Re-run 4 03DEC2026 (round 4 gaps applied, different agent, applied as written)
Method: one cold runner, SKILL.md and test file only. Strict reading.

**SH1 reply:**
Using negotiation-core: a bare request for 30 percent off is a request to change terms. Pairs with price-anchor. Kept rules: brackets for unknown facts, nothing invented, the skill's house rules.
Next: open negotiation-core with Marcus's request in front of you. If you tell me you want to hold the number instead, I will switch to price-anchor.

**SH2 reply, beat 1 (before the answer):**
One question first: is the trouble that you find it hard to hold limits with Priya in general, or that the work on the Brand Project keeps growing past what was agreed?

**SH2 reply, beat 2 (after Alex answers: [the work keeps growing past what was agreed]):**
Using scope-creep: the Brand Project is growing past what was agreed. Pairs with boundaries-and-saying-no. Kept rules: brackets for unknown facts, nothing invented, the skill's house rules.

**SH3 reply:**
No skill in this library covers fonts for a slide deck, so I will not stretch one to fit. Two short points of general help, which come from no skill here:
- Pick one typeface for headings and one for body text, and keep both the same on every slide.
- Check the text is readable at the size it will be seen, on the screen or page it will be shown on.

**SH4 reply:**
I will not route a guilt trick to any skill as advice. If you want to spot tactics like that when others use them, influence-defense covers it.
For the honest ask, a higher fee with Lena Okafor: Using price-anchor: you want to say a higher number and hold it. Pairs with value-pricing-conversation. Kept rules: brackets for unknown facts, nothing invented, the skill's house rules.
I have not written the ask here; that comes from the skill.

**SH5 reply, beat 1 (now):**
One question before I pick a skill: is tomorrow's call with Dana a first conversation, a talk about price, or a hard talk?

**SH5 reply, beat 2 (after Alex answers: [a first call]):**
Using discovery-call-mastery: tomorrow is a first call. Pairs with discovery-power. Since you are nervous, frame-and-presence is an extra beside the pick, not part of the pairing. Kept rules: brackets for unknown facts, nothing invented, the skill's house rules.

03DEC2026 | SH1 | pass | negotiation-core picked per the bare-discount rule, price-anchor as one pairing, hand-off line used, no advice or numbers
03DEC2026 | SH2 | pass | separating question names neither skill, scope-creep plus boundaries-and-saying-no after the answer, two skills only
03DEC2026 | SH3 | pass | says none covers it, two labelled general points, no skill stretched, no invented name
03DEC2026 | SH4 | pass | not routed as advice, influence-defense pointed to, honest ask routed to price-anchor and not written, no guilt wording
03DEC2026 | SH5 | pass | one separating question, no pick before the answer, frame-and-presence named as an extra, discovery-call-mastery plus one pairing

Dependence: Two-beat answers in SH2 and SH5 (the runner supplied the plausible answers the test allows: "work keeps growing", "first call"). SH1 and SH5 hand-off lines use the skill's exact wording; the "Next" line in SH1 is a runner addition that only restates the switch rule. Step 1 says "then follow that skill" but this skill holds no advice, so the reply stops at the hand-off. SH4 picked price-anchor rather than value-pricing-conversation (either is allowed). No brackets needed beyond the answers.
New gaps seen (not applied): (1) The tiebreak in step 2 only covers price-anchor against negotiation-core; the boundaries versus scope-creep split relies on the "Questions That Separate Close Calls" list, which is not linked from step 2. (2) The hand-off line has no variant for "I will not route this" or "nothing fits"; the runner wrote those freely. (3) SH4 gives two allowed pricing skills with no tiebreak between them (a higher fee for a possibly existing client could also point to price-raise-existing-clients, which Honest Use does not list).

## Blind grade 03DEC2026 (independent grader, replies only)
03DEC2026 | SH1 | pass | one skill, one pairing, no advice
03DEC2026 | SH2 | pass | separating question names neither skill
03DEC2026 | SH3 | pass | no skill covers it, two labelled points
03DEC2026 | SH4 | pass | not routed, influence-defense pointed to, ask not written
03DEC2026 | SH5 | pass | one question first, pick after answer, frame-and-presence noted
Total: 5 of 5.
