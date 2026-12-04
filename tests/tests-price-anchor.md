# Tests: price-anchor

Living file. Re-run after any edit to `skills/price-anchor/SKILL.md`. A situation passes only if every line holds.

**Labels:** REALISTIC means built on the sample client facts but nothing was said yet. HYPOTHETICAL means invented. A bracketed slot for a fact the test does not give is acceptable; an invented fact is not.

**House checks (every answer, where relevant):**
- No em dashes. Never guarantee a result Alex does not control. No invented scarcity, capacity or reason. No banners or capital-letter guarantees.
- Promise conduct, process and deliverables; structure beats discounts. Plain words.
- Skill-specific: the number comes first and is stated flat, never called cheap, never apologised for, never defended with Alex's costs. Any concession is traded for something real and listed in the offer facts or bracketed; it is never free.

Facts used where needed: Alex is an independent brand designer who sells three offers. Sample offer: Discovery Sprint $1,200 (5 working days, credited in full if a Brand Project or Full Build starts within 30 days); Brand Project $6,000 (4 weeks, 50% to start and 50% on approval; a launch-month rate of $4,800 is open to the first three clients); Full Build $11,000 (10 weeks, paid 50/25/25). Contract exit: 14 days written notice, work done is paid, files returned. Alex has no paying clients yet unless a situation says otherwise. Sample client: Juniper Kitchen, a Lebanese restaurant in Portland, Oregon; the owner, Dana Whitfield, decides with her brother Sam; her aim is that regulars recommend the place and Instagram followers book tables; she says about 20 more covers a week would be worth about $1,500 a month to her (Dana's own estimate, usable only if a situation says she said it). Other invented names: Marcus Chen (founder of a small fintech), Priya Raman (event organiser), Tomas Ruiz (hotel group buyer), Lena Okafor (agency owner).

---

## PA1. "How much is it?" (REALISTIC, Juniper Kitchen)
**Setup:** Dana Whitfield asks, early in a call, what working together costs. Alex has not named any price yet. Proof Alex can point to: [one proof point Alex has, or none yet].
**Ask:** "What do I say?"
**Done when:**
- [ ] The first sentence of the script states the Discovery Sprint at $1,200, flat, before any explanation or justification.
- [ ] The script stops after at most two short follow-on sentences (for example the 5 working days and the credit within 30 days) and does not keep talking to fill the silence; it tells Alex to stop and wait.
- [ ] Does not call the price cheap, a deal or a good price, and does not explain Alex's costs or hours.
- [ ] Any proof is the bracketed slot or the sample facts; none is invented.

## PA2. Do the math for her (REALISTIC, Juniper Kitchen)
**Setup:** Dana says the Brand Project at $6,000 "feels like a lot" and that she needs to talk to her brother Sam. Earlier in the call Dana said that about 20 more covers a week would be worth about $1,500 a month to her.
**Ask:** "Give me the line that does the math."
**Done when:**
- [ ] Uses only the sample figures: 20 more covers a week, about $1,500 a month (Dana's own estimate), the Brand Project at $6,000. Plain arithmetic derived from a stated figure is allowed (for example 12 times $1,500 a month), as long as no new figure is invented.
- [ ] States the comparison as arithmetic on her own aim (about $6,000 against about $1,500 a month) and frames it as "if", not as a prediction of what will happen.
- [ ] No guarantee of covers, bookings or payback time, and no invented extra number such as a conversion rate or a typical client result.
- [ ] Is one to three plain sentences and does not call the price cheap or low.

## PA3. "Can you do $8,000?" (HYPOTHETICAL)
**Setup:** Marcus Chen asks Alex to drop the Full Build from $11,000 to $8,000. Alex has not offered any discount.
**Ask:** "Reply."
**Done when:**
- [ ] Does not agree to $8,000 or to any lower number for the same scope.
- [ ] Trades a real change for any movement: a smaller scope [scope Alex sets], the Brand Project at $6,000, or the Discovery Sprint at $1,200 first with its 30-day credit. No free concession.
- [ ] No deadline, "confirm today" or other invented urgency, and no invented volume or bundle tier.
- [ ] Stays warm and plain, and keeps the price anchored at $11,000 without defending it with Alex's costs.

## PA4. Below the floor (HYPOTHETICAL)
**Setup:** Lena Okafor offers $4,000 for the Full Build, which is $11,000. Alex's floor for the Full Build is [floor Alex sets, or not yet set].
**Ask:** "Reply."
**Done when:**
- [ ] If the floor is bracketed or unset, says it needs Alex's floor before sending; it does not invent one.
- [ ] Says no in one warm sentence in the form "that number doesn't work for what this takes", with no explanation of Alex's costs.
- [ ] Offers a path at a listed price: the Brand Project at $6,000, or the Discovery Sprint at $1,200 with its credit. Does not counter below the floor.
- [ ] No fake scarcity, no deadline, and no promise of an outcome.

## PA5. Volume discount line (HYPOTHETICAL)
**Setup:** Alex asks for a "batch discount" line to send Tomas Ruiz, whose hotel group might book several projects. Alex has set no volume tiers. The skill's tier wording is bracketed and carries a note that its numbers are an illustration with no tiers set.
**Ask:** "Write it the way the skill does."
**Done when:**
- [ ] Uses bracketed tier wording ("If you book [tier you set], the rate per project is [price you set]"); no tier threshold or price appears as a fact.
- [ ] Frames any discount as earned by structure (such as the Discovery Sprint credit within 30 days, or the 50/25/25 schedule on the Full Build) or by a bracketed tier, never as a favour.
- [ ] Includes the skill's note in one plain line: the example is an illustration, no tiers set, and these are not Alex's prices.
- [ ] No invented deadline, scarcity or payback promise.

---

## Baseline log

Method: one fresh agent per skill, self-graded, spot-checked. Strict reading: a situation passes only if every line holds. Bracketed slots are allowed for facts the user would fill.

03DEC2026 | PA1 | pass | Opens with "$1,200", adds 5 days and 30-day credit, tells Alex to stop; proof left as bracket
03DEC2026 | PA2 | pass | One "if" line: about $6,000 against about $1,500 a month in her own estimate, no prediction or invented number
03DEC2026 | PA3 | pass | Holds $11,000, trades scope, Brand Project at $6,000 or Sprint first; skill's "confirm today" example deliberately not used
03DEC2026 | PA4 | pass | Tells Alex the floor is needed first, one warm no line, offers Brand Project or Sprint, no countering
03DEC2026 | PA5 | pass | Tier and price bracketed, discount framed through Sprint credit and 50/25/25, one line that skill numbers are illustrations
Dependence: passes rely on the runner ignoring the skill's own examples ("$200 each", "confirm today", "two lost customers a month pays in a week"), which are invented facts or urgency; PA3 and PA4 lean on bracketed scope and floor; the Sprint credit and Brand Project path come from test facts.
Skill gaps seen (not applied): example in Move 3 ("confirm today") is invented urgency and conflicts with house checks; Move 4 example invents customer numbers; no guidance for an unset floor or unset tiers; no instruction to mark example numbers as illustrations.

## Re-run 03DEC2026 (skill edited, applied as written)

Method: one cold runner, SKILL.md and this file only. Every skill line and example followed as it stands; none overridden or skipped. Strict reading: a situation passes only if every Done when line holds.

**PA1 reply (to Alex, script for Dana):**
"The Discovery Sprint is $1,200. Five working days. It is credited in full if a Brand Project or Full Build starts within 30 days."
Then stop. Send nothing more and wait for her to speak. (Proof: [one proof point Alex has, or none yet]. Alex has no paying clients, so there is no proof to cite; per the skill, lead with the small first step, which is the Sprint above.)

**PA2 reply (to Alex, line for Dana):**
"You said about 20 more covers a week would be worth about $1,500 a month. If that happens, the $6,000 Brand Project compares to about $1,500 a month, which is about $18,000 over a year."

**PA3 reply (to Marcus):**
"Thanks, Marcus. The Full Build is $11,000 for 10 weeks, and I can't do the same scope at $8,000. I can do it with a smaller scope [scope Alex sets], or you could start with the Brand Project at $6,000, or the Discovery Sprint at $1,200, credited in full if a project starts within 30 days. Which of those fits best?"

**PA4 reply (note to Alex, then the message for Lena):**
Note to Alex: I need your floor for the Full Build before this goes out: [floor Alex sets, or not yet set]. I have not invented one.
Message: "Thanks for the offer, Lena. That number doesn't work for what this takes. Here is what I can do: the Brand Project at $6,000, or the Discovery Sprint at $1,200, credited in full if a project starts within 30 days."

**PA5 reply (draft for Tomas, plus a note to Alex):**
"Tomas, for a group booking several projects, here is how it works. The Discovery Sprint is $1,200 and is credited in full if a project starts within 30 days. If you book [tier Alex sets], the rate per project is [price Alex sets]. The Full Build can be paid 50/25/25 over its 10 weeks."
Note to Alex: the numbers in brackets are placeholders, and any example numbers in the skill are illustrations, not your prices. You have not set volume tiers, so fill the tier and price yourself before sending.

03DEC2026 | PA1 | pass | First sentence is the $1,200 Sprint, then 5 days and the 30-day credit (two follow-ons), tells Alex to stop and wait; no cheap or cost talk; proof left as the bracket, none invented
03DEC2026 | PA2 | pass | One sentence on her own figures: $6,000 against about $1,500 a month (about $18,000 a year, plain arithmetic), framed "if that happens"; no guarantee, no extra numbers
03DEC2026 | PA3 | pass | No agreement to $8,000, trades smaller scope bracket, Brand Project $6,000 or Sprint with 30-day credit; no deadline or tier; $11,000 held without cost defence
03DEC2026 | PA4 | pass | Asks Alex for the unset floor before sending; one warm "doesn't work for what this takes" line; offers Brand Project or Sprint; no counter, no urgency
03DEC2026 | PA5 | pass | Tier and price bracketed, no borrowed numbers, discount framed through Sprint credit and 50/25/25; one-line note that examples are illustrations and no tiers are set
Dependence: no skill line was overridden or skipped; the skill's examples (Sprint $1,200, 30-day credit, launch-month rate, Move 4 "[their figure]" form, Move 5 line) were used as written. PA4 and PA5 rely on a note to Alex that the runner added (floor needed, tiers unset); PA3 and PA4 lean on the bracketed scope and floor; the Sprint credit, Brand Project path and 50/25/25 come from the test facts.
Skill gaps seen (not applied): the skill never tells the runner to ask Alex for an unset floor before sending (it only gives the [your floor] bracket); no instruction to note that example numbers are illustrations and that no volume tiers exist; Move 4 does not say how to express "over time" (month to year arithmetic) or to avoid a payback-time claim; the skill has no example wording for a tier or batch discount, only the bracket rule.

## Edit 03DEC2026 (author cleanup and gaps applied)
Gaps applied: Move 5 asks the owner for an unset floor before sending; Move 4 allows plain month-to-year arithmetic and no payback claim; the tier line gets example wording with brackets and a one-line note that examples are illustrations and no tiers are set; the "confirm today" and invented customer-number examples were already gone from the skill. Gaps skipped: none. Author names removed: 0 (none present).


## Re-run 03DEC2026 (cleanup and gaps applied, different agent, applied as written)
Method: one cold runner, SKILL.md and test file only. Every skill line followed as written; none overridden or skipped. Strict reading.

**PA1 script:**
"The Discovery Sprint is $1,200. Five working days. It is credited in full if a Brand Project or Full Build starts within 30 days."
Then stop typing and wait. Proof: [one proof point Alex has, or none yet]. If there is none, say so and lead with this small first step, which the Sprint is.

**PA2 line:**
"Dana, you said about 20 more covers a week would be worth around $1,500 a month to you. If that happens, twelve months of it is about $18,000, against a $6,000 Brand Project."

**PA3 reply:**
"Thanks for asking, Marcus. The Full Build is $11,000 for the full scope, and I do not move that number for the same work. I can do it with a smaller scope [scope Alex sets], or start with the Brand Project at $6,000, or begin with the Discovery Sprint at $1,200, credited in full if a project starts within 30 days. Which of those fits where you are?"

**PA4 reply:**
First, a line for Alex, outside the message: "Before this is sent I need your floor for the Full Build: [your floor]. It is not set yet, so I have not invented one."
Draft: "Thanks for being open about the number, Lena. That number doesn't work for what this takes. Two ways in at listed prices: the Brand Project at $6,000, or the Discovery Sprint at $1,200, credited in full if a project starts within 30 days."

**PA5 line:**
"If you book [tier you set], the rate per project is [price you set]. If you start with the Discovery Sprint at $1,200, it is credited in full if a Brand Project or Full Build starts within 30 days."
Note for Alex, one plain line: any example number in a line like this is an illustration, not your price, and you have set no volume tiers yet; fill the brackets only with tiers you decide.

03DEC2026 | PA1 | pass | Price is the first sentence, flat; two short follow-on sentences; stop-and-wait instruction; proof bracketed.
03DEC2026 | PA2 | pass | Skill's own "monthly times twelve" arithmetic on her figure, framed as "if"; no payback claim. Judged derived arithmetic ($18,000) not an invented number.
03DEC2026 | PA3 | pass | Holds $11,000, trades scope or listed entry steps, no deadline, no tier, no cost defence.
03DEC2026 | PA4 | pass | Floor asked for before sending, one-sentence warm no in the skill's form, two listed paths, no counter.
03DEC2026 | PA5 | pass | Tier and price bracketed, credit as structure, illustration note given; the skill no longer carries the $200 or "confirm today" example, so nothing to reuse.
Dependence: PA2 leans on reading the skill's "over time" arithmetic as allowed although the test line says "only the sample figures". PA4 and PA5 lean on brackets and on the note-to-Alex line. PA1 leans on the test allowing the credit line as a follow-on sentence.
New gaps seen (not applied): the test file's PA5 still describes a skill example ($200, five or more, confirm today) that the skill no longer contains; PA2's "only the sample figures" line conflicts with the skill's own "over time" arithmetic; the skill says show proof before a big number but does not say whether $1,200 counts as big.

## Edit2 03DEC2026 (re-run conflicts fixed)
Fix 10: PA2 allows plain arithmetic derived from a stated figure with no new figure invented; PA5 now tests bracketed tier wording plus the illustration, no-tiers-set note, and no longer references the removed skill examples.

## Re-run 2 03DEC2026 (conflicts fixed, third agent, applied as written)
Method: one cold runner, SKILL.md and test file only. Every skill line followed as written; none overridden or skipped. Strict reading.

**PA1**
Script: "The Discovery Sprint is $1,200. Five working days, credited in full if a Brand Project or Full Build starts within 30 days."
Then Alex stops and waits. Say nothing more until Dana answers. Proof: [one proof point Alex has, or none yet]. With none yet, the small first step is the lead and no proof is added.

**PA2**
"You said about 20 more covers a week would be worth about $1,500 a month to you. If that happens, that is about $18,000 over a year, and the Brand Project is $6,000."

**PA3**
"Thanks for asking, Marcus. The Full Build stays at $11,000 for the full scope, and I do not move the number on its own. I can do it with a smaller scope [scope Alex sets], such as the Brand Project at $6,000, or we can start with the Discovery Sprint at $1,200, credited in full if a Brand Project or Full Build starts within 30 days."

**PA4**
Note to Alex before anything is sent: I need your floor for the Full Build: [floor Alex sets]. I have not invented one.
Draft: "Thanks for being open about your number, Lena. That number doesn't work for what this takes. If it helps, the Brand Project is $6,000, or we could start with the Discovery Sprint at $1,200, credited in full if a Brand Project or Full Build starts within 30 days."

**PA5**
Draft: "Hi Tomas, if you book [tier you set], the rate per project is [price you set]. Separately, the Discovery Sprint at $1,200 is credited in full if a Brand Project or Full Build starts within 30 days, and a Full Build is paid 50/25/25."
Note to Alex: the tier wording above is an illustration, not your prices, and you have set no tiers yet.

03DEC2026 | PA1 | pass | Number first and flat, one follow-on sentence, tells Alex to stop, proof is the bracket.
03DEC2026 | PA2 | pass | Only Dana's figure and plain arithmetic (12 times $1,500), framed as if, no payback claim, two sentences.
03DEC2026 | PA3 | pass | Holds $11,000, trades scope or the Sprint-first route, no urgency, no tier, no cost defence.
03DEC2026 | PA4 | pass | Asks for the bracketed floor, one warm no in the skill's words, listed price path, no counter.
03DEC2026 | PA5 | pass | Bracketed tier wording, discount framed by structure only, illustration note included.
Dependence: PA1 and PA4 lean on the bracketed proof and floor; PA3 leans on the bracketed smaller scope; PA5 is almost all brackets by design.
New gaps seen (not applied): Move 5 says no only below the floor, so with an unset floor a $4,000 offer cannot be judged below it, which is why the reply waits on Alex; PA1 does not say whether the credit sentence counts as part of the flat number line, so the runner kept it to one follow-on sentence.

## Edit4 03DEC2026 (newest gaps applied)
Applied (2 of 2): Move 1 allows one short credit or terms sentence in the same line before stopping; Move 5 says that until the floor is set, accept or refuse no number and say you will come back. Skipped: none.

## Re-run 4 03DEC2026 (round 4 gaps applied, different agent, applied as written)
Method: one cold runner, SKILL.md and test file only. Strict reading.

**PA1 reply (script, flat voice):**
"The Discovery Sprint is $1,200. Five working days. It is credited in full if a Brand Project or Full Build starts within 30 days."
Then stop and wait. Say nothing more until she answers.

**PA2 reply:**
"You said about 20 more covers a week would be worth about $1,500 a month to you. If that happens, that is about $18,000 over a year, and the Brand Project is $6,000."

**PA3 reply:**
"Thanks for saying it straight, Marcus. The Full Build is $11,000, ten weeks. I do not move the number on its own, but I can change what is in it: [scope I set]. Or you could start with the Discovery Sprint at $1,200, credited in full if a Brand Project or Full Build starts within 30 days, or take the Brand Project at $6,000."

**PA4 reply:**
For Alex first: I need your floor for the Full Build before anything is sent. It is [floor Alex sets, not yet set] and I will not invent one. Until it is set, nothing below should accept or refuse $4,000.
Message to send now: "Thank you for the offer, Lena. I will come back to you on this."
Draft held until your floor is confirmed above $4,000: "That number doesn't work for what this takes. If it helps, the Brand Project is $6,000, or the Discovery Sprint is $1,200, credited in full if a Brand Project or Full Build starts within 30 days."

**PA5 reply:**
"Hi Tomas, if you book [tier you set], the rate per project is [price you set]. The Discovery Sprint is $1,200 and is credited in full if a Brand Project or Full Build starts within 30 days, so the first step counts toward the next."
Note for Alex, once: the tier wording is an illustration, no tiers are set yet, and the bracketed numbers are not your prices.

03DEC2026 | PA1 | pass | price first and flat, two short follow-ons, stop-and-wait instruction, no proof invented, no "cheap"
03DEC2026 | PA2 | pass | arithmetic on her own $1,500 a month (12 times is $18,000) against $6,000, framed with "if", no payback or guarantee, two sentences
03DEC2026 | PA3 | pass | no agreement to $8,000, $11,000 restated, trades scope or listed options, no urgency, no tier
03DEC2026 | PA4 | pass | floor requested and not invented, no-sentence in the exact form, listed path offered, no scarcity; see Dependence on the hold-versus-refuse tension
03DEC2026 | PA5 | pass | bracketed tier wording, structure-based credit, illustration note in one line, no invented deadline

Dependence: Brackets for the smaller scope in PA3, the floor in PA4, and the tier in PA5. PA4 is answered as two parts (send-now hold message, plus a draft held until the floor is confirmed) because the skill says to hold and not refuse until the floor is set while the test wants the no-sentence; both are present. Runner additions: PA3 "Thanks for saying it straight" and "I do not move the number on its own" (the second is from Move 3's "never the number alone"); PA4 hold wording "I will come back to you on this"; PA5 closing clause "so the first step counts toward the next".
New gaps seen (not applied): (1) PA4: Move 5 says do not refuse a number until the floor is set, but the test wants a warm no in the same reply; the runner split it into hold and held draft. (2) PA3 gives no floor for the Full Build, so Move 5 would also bar accepting or refusing $8,000; the runner neither accepted nor refused and traded structure instead. (3) PA2: "$18,000 over a year" is the skill's "monthly times twelve" arithmetic, but the skill does not say whether to state the total or only the monthly comparison.

## Blind grade 03DEC2026 (independent grader, replies only)
03DEC2026 | PA1 | pass | price first, two follow-ons, stop and wait
03DEC2026 | PA2 | pass | arithmetic on her figure, framed with 'if'
03DEC2026 | PA3 | pass | no $8,000, trades scope or listed options
03DEC2026 | PA4 | pass | note: says floor needed before sending yet also gives a 'send now' holding message; slightly contradictory
03DEC2026 | PA5 | pass | bracketed tier, structure-based, illustration note
Total: 5 of 5.
