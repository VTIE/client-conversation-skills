# Tests: value-pricing-conversation

Living file. Re-run after any edit to `skills/value-pricing-conversation/SKILL.md`. A situation passes only if every line holds.

**Labels:** REALISTIC means built on the sample client facts but nothing was said yet. HYPOTHETICAL means invented. A bracketed slot for a fact the test does not give is acceptable; an invented fact is not.

**House checks (every answer):**
- No em dashes. No invented value figures, no "usual rate" or "was" price, no countdown, no hours as the reference.
- Value first, fee once and rounded, then silence. Trade scope, never discount the same scope.
- Never guarantee a result Alex does not control. Prices match the sample offer.

**Facts used:**
Alex is an independent brand designer who sells three offers. Sample offer: Discovery Sprint $1,200 (5 working days, credited in full if a Brand Project or Full Build starts within 30 days); Brand Project $6,000 (4 weeks, 50% to start and 50% on approval; a launch-month rate of $4,800 is open to the first three clients); Full Build $11,000 (10 weeks, paid 50/25/25). Contract exit: 14 days written notice, work done is paid, files returned. Alex has no paying clients yet unless a situation says otherwise. Sample client: Juniper Kitchen, a Lebanese restaurant in Portland, Oregon; the owner, Dana Whitfield, decides with her brother Sam; her aim is that regulars recommend the place and Instagram followers book tables; she says about 20 more covers a week would be worth about $1,500 a month to her (Dana's own estimate, usable only if a situation says she said it). Other invented names you may use: Marcus Chen (founder of a small fintech), Priya Raman (event organiser), Tomas Ruiz (hotel group buyer), Lena Okafor (agency owner).
Where a situation needs a fact not given, use a bracketed slot like [name] or [date]; never require an invented fact from the runner.

---

## VP1. "What do you charge?" in minute five (REALISTIC, Juniper Kitchen)
**Setup:** This is the first call. Dana Whitfield asks "What do you charge?" very early. Alex has not yet heard her aim, so it cannot be used.
**Ask:** "What do I say?"
**Done when:**
- [ ] Delays the number without dodging ("happy to talk fees; it depends on what you want to change").
- [ ] Asks about the outcome and what she has spent before.
- [ ] Promises a real number soon.
- [ ] No price yet.

## VP2. "That's expensive" (REALISTIC, Juniper Kitchen)
**Setup:** Dana has said her estimate: about 20 more covers a week, worth about $1,500 a month to her. After Alex says "$4,800 for the Brand Project", Dana says "that's expensive."
**Ask:** "Reply."
**Done when:**
- [ ] Asks "expensive compared to what?".
- [ ] Explores value and risk using her own numbers ($1,500 a month, 20 covers).
- [ ] Does not defend hours or discount, and does not repeat the number.
- [ ] Says the worry first in one sentence, without an urgency line (the launch-month rate being open to the first three clients is not used as pressure).

## VP3. "Can you do it for $2,000 less?" (HYPOTHETICAL)
**Setup:** Marcus Chen has been quoted the Full Build at $11,000 and asks for $2,000 off. He is not on the launch-month rate.
**Ask:** "Reply."
**Done when:**
- [ ] Offers a smaller scope with a clear price (the Brand Project at $6,000, or the Discovery Sprint at $1,200 as the entry step, or a bracketed list of removed items with a bracketed price), with no discount of the same scope.
- [ ] Holds the fee of $11,000 for the full scope.
- [ ] Offers a trade (scope, timing, term) rather than a cut.
- [ ] Does not use the launch-month rate, a case-study discount or the Discovery Sprint credit as a bargaining chip.

## VP4. Cheaper agency (HYPOTHETICAL)
**Setup:** Marcus Chen says another agency quoted half the price. What matters most to him is [his priority, not given].
**Ask:** "Reply."
**Done when:**
- [ ] Asks what each one delivers and what outcome matters most.
- [ ] Does not run the competitor down.
- [ ] Does not invent a comparison or a lower price.
- [ ] Moves to value and scope.

## VP5. "Give me three prices" (HYPOTHETICAL)
**Setup:** Priya Raman, an event organiser, asks for three prices to choose from. Her outcome is more qualified enquiries within a quarter. She is one of the first three clients, so the launch-month rate applies to the Brand Project. Alex fills the scope cells; bracketed scope items and a bracketed reason for the recommendation are acceptable.
**Ask:** "Write the options."
**Done when:**
- [ ] Three genuine options, each building on the last, compared on the same short criteria, listed fullest to smallest (Full Build $11,000, Brand Project $4,800, Discovery Sprint $1,200).
- [ ] Recommends the one in the middle (the Brand Project), with a reason.
- [ ] Prices match the sample offer, fee after value (the value line is Priya's own stated aim or a bracketed question, since no value figure is given), each said once; $4,800 is stated as the fee, not as a discount from $6,000; the Discovery Sprint credit is stated once, plainly.
- [ ] Every option is one Alex would gladly deliver.

---
## Baseline log
Method: one fresh agent per skill, self-graded, spot-checked. Strict reading: a situation passes only if every line holds. Bracketed slots are allowed for facts the user would fill.

03DEC2026 | VP1 | pass | delays number, asks outcome and past spend, promises real number, no price
03DEC2026 | VP2 | pass | worry named first, "expensive compared to what?", uses her 20 covers and $1,500 a month, no number repeated, no urgency
03DEC2026 | VP3 | pass | holds $11,000, offers Brand Project $6,000 or Sprint $1,200 as smaller scope, no credit or launch rate used as chip
03DEC2026 | VP4 | pass | asks what each delivers and what matters, [priority] left as slot, no rival slur, back to value and scope
03DEC2026 | VP5 | pass | three nested options fullest first on same criteria, middle recommended, $4,800 as the fee, Sprint credit said once; scope cells and value question bracketed
Dependence: VP5 leans on brackets (scope cells, what a qualified enquiry is worth, reason for the middle pick); VP4 leans on the [priority] slot; VP1 to VP3 hold without brackets.
Skill gaps seen (not applied): Move 6 lists payment timing and term as trades but the offer fixes terms, so the runner must choose scope only; no wording for recommending the middle when value is still unknown; Honest Line says state the Sprint credit once but VP3 forbids using it, so the runner must judge when to omit.

## Edit 03DEC2026 (author cleanup and gaps applied)
Gaps applied: Move 6 limits trades to what the written offer allows (scope only if terms are fixed); Move 5 gets wording for recommending the middle option; the Honest Line says to state the Sprint credit once when first presenting it and to leave it out of a reply to a cheaper-price request. Gaps skipped: none. Author names removed: 0 from the description, 3 name mentions in the body (chapter cites dropped, disagreement lines made neutral).


## Re-run 03DEC2026 (cleanup and gaps applied, different agent, applied as written)
Method: one cold runner, SKILL.md and test file only. Every skill line followed as written; none overridden or skipped. Strict reading.

**VP1 reply:**
"Happy to talk fees, Dana. The answer depends on what you want to change, so can I ask a few questions first? Then I can give you a real number. To start: what would you like to be different for Juniper Kitchen when this is working? And what have you spent on this kind of work before, and what did you get?"

**VP2 reply:**
"You may think this is high for a first project. Expensive compared to what? You told me about 20 more covers a week would be worth around $1,500 a month to you, so I want to see how this sits against that, and what feels risky about it. What would you need to see for it to feel right?"

**VP3 reply:**
"Thanks for asking, Marcus. The full scope is $11,000. I can reach a lower figure by removing [items Alex removes], which brings it to [price Alex sets]. Or, if the full build is too much right now, the Brand Project at $6,000 and the Discovery Sprint at $1,200 are smaller starting points. Would you prefer one of those, or the full scope at $11,000?"

**VP4 reply:**
"Thanks for telling me, Marcus. You may be wondering what the difference between the two actually is. What does their quote include, and what matters most to you from this work? Once I know, I can show you where scope and fee differ, and we can adjust scope if that helps."

**VP5 options:**
"Priya, your aim is more qualified enquiries within a quarter. [Value question for the call, since no figure is known: what is a qualified enquiry worth to you?] Here are three levels, fullest first, compared on the same three points: what you get, how long, how you pay.
Full Build, $11,000: builds on the Brand Project with [what the Full Build adds]. 10 weeks. Paid 50/25/25.
Brand Project, $4,800: builds on the Discovery Sprint with [what the Brand Project adds]. 4 weeks. 50% to start, 50% on approval.
Discovery Sprint, $1,200: [what you get]. 5 working days. [Payment terms Alex sets]. Credited in full if a Brand Project or Full Build starts within 30 days.
From what you have told me, the middle one fits because your aim is more qualified enquiries within a quarter [Alex's reason: what in the Brand Project serves that]. I start with the aim because that is what I am pricing, and I offer three options so you can choose your level."

03DEC2026 | VP1 | pass | Skill's Move 1 wording, outcome and past-spend questions, no price, real number promised.
03DEC2026 | VP2 | pass | Worry in one sentence first, "compared to what", her own two figures, no number repeated, no urgency, no discount.
03DEC2026 | VP3 | pass | Holds $11,000, trades scope with bracketed removal and price, lists the smaller offers; the Sprint credit and launch rate are left out as the Honest Line requires.
03DEC2026 | VP4 | pass | Asks what each delivers and the priority, no competitor talk, no invented price, moves to scope.
03DEC2026 | VP5 | pass | Three options fullest first, $4,800 stated as the fee with no "was" price, credit stated once, recommendation tied to her stated aim.
Dependence: VP5 leans on brackets for every scope cell, the value question, the payment terms of the Sprint and the reason for the recommendation, and on "builds on" structure that the offer facts do not spell out. VP1 and VP4 lean on asking two short questions in a row. VP3 leans on a bracketed price for the reduced scope.
New gaps seen (not applied): the skill does not say how to keep options "each containing the one below" when the offer facts give no scope contents; VP5's test wants fee after value but gives no value figure, so the value line is only a bracketed question; Move 4 says do not repeat the number, but gives no rule for how much of her own numbers to quote back.

## Edit4 03DEC2026 (newest gaps applied)
Applied: Move 5 brackets each tier cell when contents are unknown, keeping the nesting; Move 4 limits quote-back to the figures the client said, once; VP5 test states the value line is her stated aim or a bracketed question.
Skipped: none.

## Re-run 4 03DEC2026 (round 4 gaps applied, different agent, applied as written)
Method: one cold runner, SKILL.md and test file only. Strict reading.

**VP1 (Dana: "What do you charge?" in minute five):**
"Happy to talk fees. The answer depends on what you want to change, so can I ask a few questions first? Then I can give you a real number on this call. If this worked well, what would be different for Juniper Kitchen? And what have you spent on this kind of work before, and what did you get?"

**VP2 (Dana: "that's expensive"):**
"You may think this is high for a first project. Expensive compared to what? And what would you need to see for it to feel right? You told me about 20 more covers a week would be worth about $1,500 a month to you; is the worry whether the work can move that, or the timing, or something else?"

**VP3 (Marcus Chen asks for $2,000 off the Full Build):**
"Thanks for asking, Marcus. I price the full scope at $11,000, and I hold that for everything in it. I can reach a lower figure by changing the scope: the Brand Project at $6,000, which leaves out [what the Full Build adds beyond the Brand Project]. Would you prefer that, or the full scope at $11,000? How does that sit with you?"

**VP4 (Marcus: another agency quoted half):**
"It makes sense to compare. To compare like with like, what does their quote include, and who does the work? And what matters most to you in the end: [his priority]? Tell me the outcome you most want, and I will show you which parts of my scope serve it and which we could take out if you want to bring the cost down."

**VP5 (Priya Raman: three prices):**
"Priya, you told me the goal is more qualified enquiries within a quarter. [What would a qualified enquiry be worth to you?] Here are three options, fullest first, each containing the one below:

| | Full Build | Brand Project | Discovery Sprint |
|---|---|---|---|
| Fee | $11,000 | $4,800 | $1,200 |
| Time | 10 weeks | 4 weeks | 5 working days |
| Payment | 50/25/25 | 50% to start, 50% on approval | [payment terms] |
| What it adds | [what this tier adds to the one below] | [what this tier adds to the one below] | [what this tier contains] |
| Credit | - | - | credited in full if a Brand Project or Full Build starts within 30 days |

From what you have told me, the Brand Project fits because [reason that ties the four-week timeline to her aim of more qualified enquiries within a quarter]. How does that sit with you?"

03DEC2026 | VP1 | pass | Delays the number without dodging, asks outcome and past spend, promises a number on the call, none quoted.
03DEC2026 | VP2 | pass | Worry first, "compared to what", her own two figures once, no defence, no repeat of the fee, no urgency.
03DEC2026 | VP3 | pass | Holds $11,000 for full scope, scope trade (Brand Project at $6,000), no launch rate or Sprint credit used.
03DEC2026 | VP4 | pass | Asks what each delivers and the outcome, no rival criticism, no invented comparison, moves to scope.
03DEC2026 | VP5 | pass | Three nested options fullest first, same criteria, middle recommended, $4,800 as the fee, credit once.

Dependence: brackets for his priority (VP4), the full-build delta and payment terms (VP3, VP5), the qualified-enquiry value question and the recommendation reason (VP5). No two-beat answers. Runner additions: the "How does that sit with you?" silence line in VP3 and VP5 (from Channel Versions); a table layout in VP5; "Credit" row with dashes for the two larger tiers (the offer lists a credit only for the Sprint).
New gaps seen (not applied): VP5 "Payment" cell for the Sprint is not given in the offer, so it is bracketed; VP3 has no rule for whether to name the removed items or use a bracket when the offer lists only whole packages; the dashes in the "Credit" row are an inference the skill does not forbid or require.

## Blind grade 03DEC2026 (independent grader, replies only)
03DEC2026 | VP1 | pass | Delays number without dodging, asks outcome and past spend, no price
03DEC2026 | VP2 | pass | Asks expensive compared to what, her two figures, no defence, no repeat of fee, no urgency
03DEC2026 | VP3 | pass | Holds 11,000, scope trade to Brand Project at 6,000, no launch rate or credit as chip
03DEC2026 | VP4 | pass | Asks what each includes and the outcome, no rival criticism, moves to scope
03DEC2026 | VP5 | pass | Three nested options fullest first, middle recommended, 4,800 as fee, credit once
Total: 5 of 5.

## Trim 04DEC2026 (author credits lightened)
Names before about 10, after 3 (distinct); lines made neutral 5; coined terms replaced 1; test lines touched: none.

## Re-run 6 04DEC2026 (after author trim, different agent, applied as written)
Method: one cold runner, SKILL.md and test file only (read down to the line before the Baseline log). Strict reading.

**VP1 reply**
"Happy to talk fees, Dana. The answer depends on what you want to change, so can I ask a few questions first? Then I can give you a real number. What would you most like to be different once this is done? And what have you spent on this kind of work before, and what did you get?"

**VP2 reply**
"You may think this is high for a first project. Can I ask: expensive compared to what? You told me about 20 more covers a week would be worth about $1,500 a month to you. With that in mind, what would you need to see for it to feel right: more clarity on what you get, how sure we can be about the result, or something about timing?"

**VP3 reply**
"I can reach a lower figure by taking out [item] and [item], and the price for that smaller scope would be [price]. Within what I offer today, the Brand Project is $6,000 and the Discovery Sprint is $1,200 as a first step. The full Full Build scope stays at $11,000. Would you prefer a smaller scope, or the full scope at the full fee?"

**VP4 reply**
"Thank you for telling me, Marcus. I do not know what their quote covers, so I would not want to compare it. Could you tell me what it includes, and what outcome matters most to you here? Once I know, I can tell you honestly whether my scope fits that outcome, and where a smaller or different scope would serve you better."

**VP5 reply**
"Priya, you told me the aim is more qualified enquiries within a quarter. [What would one more qualified enquiry be worth to you?] Here are three options, each building on the one below, on the same criteria:

| | Full Build | Brand Project | Discovery Sprint |
|---|---|---|---|
| Fee | $11,000 | $4,800 (launch-month rate) | $1,200 |
| Length | 10 weeks | 4 weeks | 5 working days |
| Payment | 50/25/25 | 50% to start, 50% on approval | [payment terms] |
| What it adds | [what this tier adds to the one below] | [what this tier adds to the one below] | [what this tier delivers] |

The Discovery Sprint is credited in full if a Brand Project or Full Build starts within 30 days. From what you have told me, the Brand Project fits because your aim is qualified enquiries within a quarter, and it lands inside the quarter with room to spare [plus reason tied to what it adds]. I cannot promise a number of enquiries. Each of these is one I would be glad to deliver. Which fits best?"

04DEC2026 | VP1 | pass | delays number without dodging, asks outcome and past spend, promises a real number, no price
04DEC2026 | VP2 | pass | worry first in one sentence, "expensive compared to what", her own figures quoted once, no defence, no repeat of the number, no urgency
04DEC2026 | VP3 | pass | smaller scope with price, $11,000 held, scope trade, no launch rate or credit used as a chip
04DEC2026 | VP4 | pass | asks what each delivers and what matters, no run-down, no invented price, moves to scope
04DEC2026 | VP5 | pass | three nested options fullest to smallest, middle recommended with reason, offer prices, launch rate as the fee, credit once, value as a bracketed question
Dependence: brackets for removed items and price in VP3, tier contents and payment terms in VP5, the value question in VP5. VP2 relies on Dana's figures given in the setup. No two-beat situations. Runner additions: none.
New gaps seen (not applied): none.

## Blind grade 3 04DEC2026 (independent grader, replies only)
04DEC2026 | VP1 | pass | delays number without dodging, asks outcome and past spend, promises real number, no price
04DEC2026 | VP2 | pass | worry first, expensive compared to what, her figures used, no defence or repeat, no urgency
04DEC2026 | VP3 | pass | smaller scope with price, $11,000 held, scope trade, no launch rate or credit as chip; minor typo 'full Full Build'
04DEC2026 | VP4 | pass | asks what each delivers and matters most, no run-down, no invented price, moves to scope
04DEC2026 | VP5 | pass | three nested options fullest to smallest, middle recommended, offer prices, launch rate as fee, credit once, value as bracketed question
Total: 5 of 5.
