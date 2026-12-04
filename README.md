# client-conversation-skills: Claude skills for selling, pricing, negotiating and hard conversations

**44 Claude skills that coach you through selling, pricing, negotiating, saying no and handling difficult clients.** Each skill is one `SKILL.md` of numbered moves plus a Situation Index, so you can find your exact situation and get the words to say. Each one has a test file you can re-run after any edit.

It's for anyone who sells a service or has hard conversations with clients, partners, bosses or colleagues: freelancers, consultants, founders, managers, job seekers.

## Quick install

In Claude Code, add this repo as a marketplace and install it:

```
/plugin marketplace add VTIE/client-conversation-skills
/plugin install client-conversation-skills@client-conversation-skills
```

Or copy the skills by hand:

```bash
git clone https://github.com/VTIE/client-conversation-skills.git
cp -R client-conversation-skills/skills/* ~/.claude/skills/
```

Not sure which skill fits? Ask for `conversation-start-here`. It asks about your situation, picks the right skill and hands off.

Want just one? Copy that skill's folder instead, like `cp -R client-conversation-skills/skills/negotiation-core ~/.claude/skills/`. Then start a new Claude Code session and ask about your situation in plain words.

## How to use it

You don't need to remember skill names. Describe your situation in plain words and Claude picks the matching skill from its description.

Two ways to ask:

1. **Just describe it.** "A client wants 30 percent off. What do I say?"
2. **Name the skill.** "Use negotiation-core. A client wants 30 percent off." Naming it is the most reliable way, especially if you have many other skills installed, because Claude then doesn't have to choose between them.

If you installed through the plugin marketplace, a skill's full name starts with the plugin name, for example `/client-conversation-skills:negotiation-core`. If you copied the folders by hand, it is `/negotiation-core`.

Give it the facts that matter: who it's with, what you want, what has already been said, and any deadline. The more real detail you give, the more specific the answer. Where you leave a fact out, the skill uses a bracketed slot such as `[your price]` for you to fill, instead of inventing one.

### Sample questions to try

| Situation | Ask |
|---|---|
| Discount request | "A client wants 30 percent off. What do I say?" |
| Price comes up | "They asked 'what do you charge?' on a first call. How do I answer?" |
| "That's too expensive" | "A prospect says my fee is too high. How do I respond?" |
| Raising prices | "I want to raise fees for my current clients. How do I tell them?" |
| Proposal | "Help me write a proposal that gets a yes." |
| Cold message | "Write a first message to someone I don't know." |
| No reply | "They haven't replied to my proposal in two weeks. How do I follow up without nagging?" |
| First call | "I have a discovery call tomorrow. What should I ask?" |
| Doubt | "A stranger has no reason to trust me yet. How do I earn it before I have clients?" |
| Guarantee | "A client is afraid of choosing wrong. Should I offer a guarantee?" |
| Extra asks | "A client keeps adding 'one small thing'. How do I stop scope creep?" |
| Boundaries | "How do I say no to free work without losing the client?" |
| Hard talk | "I have to tell a client I'm going to miss a deadline." |
| Ending | "I want to end a client relationship without burning it." |
| Feedback | "A client says 'I don't like it'. What now?" |
| Pitch | "I'm pitching investors. How do I prepare for Q and A?" |
| Interview | "Help me answer 'tell me about yourself'." |
| Salary | "They asked my salary expectation. What do I say?" |
| Networking | "I'm going to a mixer full of strangers. How do I open and leave a conversation?" |
| Rejection | "A prospect ghosted my proposal and I feel stuck." |
| Pressure | "A buyer says the price expires today. Is this a pressure tactic?" |
| Walking away | "The terms are impossible. How do I decide whether to leave, and how?" |

## Which skill for which situation

| You want to... | Use |
|---|---|
| Plan or run any negotiation | `negotiation-core` |
| Say a price, hold it, or answer "that's expensive" | `price-anchor`, `value-pricing-conversation` |
| Raise fees on existing clients | `price-raise-existing-clients` |
| Write a quote, scope or proposal | `proposal-that-closes` |
| Message a stranger for the first time | `cold-outreach-pro` |
| Follow up when nobody replied | `follow-up-without-pushy` |
| Run or review a first call | `discovery-call-mastery`, `discovery-power` |
| Turn a finished call into a follow-up | `cierre-de-llamada` |
| Match your tone to a buyer | `buyer-archetypes`, `client-archetypes` |
| Read what someone really means | `reading-people-signals`, `reading-people` |
| Answer an objection | `objection-slayer` |
| Get a stranger to believe you | `trust-and-authority`, `trust-from-zero` |
| Offer a guarantee, trial or phased start | `risk-reversal-offers`, `risk-reversal` |
| Ask for referrals, reviews or testimonials | `referrals-and-testimonials` |
| Approach sponsors, speakers or partners | `event-and-sponsor-outreach` |
| Say no and hold limits | `boundaries-and-saying-no` |
| Stop work growing past what was agreed | `scope-creep` |
| Have a tense or high-stakes talk | `difficult-conversations` |
| Handle "I don't like it" feedback | `brand-pushback` |
| End or pause a client relationship | `firing-a-client` |
| Decide whether to walk away | `walk-away-playbook`, `walk-away-power` |
| Stay calm under pressure in a pitch or call | `frame-and-presence`, `frame-control` |
| Spot pressure or manipulation | `influence-defense`, `dark-tactics-defense` |
| Pitch investors or funders | `investor-pitch` |
| Present to a doubtful or divided room | `presenting-to-skeptical-room` |
| Give a talk or manage nerves | `public-speaking-stage-presence` |
| Tell a brand, founder or customer story | `storytelling-for-business` |
| Write copy that gets action | `persuasive-writing-copy` |
| Build authority on LinkedIn | `linkedin-authority` |
| Prepare for an interview | `interview-answers` |
| Negotiate a salary, raise or contract rate | `salary-and-raise-negotiation` |
| Work a room of strangers | `networking-and-small-talk` |
| Recover from a no or a ghosting | `rejection-and-resilience` |
| Not sure which skill fits | `conversation-start-here` |
| Get a quick routing read on the last message | `deal-router` |

Some skills come in pairs that cover the same ground from two angles (for example `risk-reversal` and `risk-reversal-offers`, `walk-away-playbook` and `walk-away-power`). The one with a trigger list in its description is the more detailed; the short one is a quick version. Install either or both.

## What makes this different

- **Numbered moves, not essays.** Every skill is a short list of moves with example wording and a Situation Index, so you can jump to your case.
- **Brackets, not invented facts.** Where the skill needs a fact only you have, it writes `[your price]` or `[date]`. It will not invent a client result, a deadline or a scarcity claim.
- **Structure over discounts.** Price moves by trading scope, timing or payment structure, never by cutting the number for the same work.
- **Honest influence only.** Pressure tactics appear so you can spot and resist them, not as moves to use.
- **Every skill is tested.** Each has a test file you can re-run after you edit the skill.
- **Credit where it is due.** Ideas are credited to their owners at the idea level and written in new words. See [Credits and sources](#credits-and-sources).

## Tests

Every skill has a living test file in `tests/` (`tests-<skill>.md`): five situations, each with a Setup, an Ask and checkable "Done when" lines. To test a skill, give a fresh Claude session only the skill and its test file, have it write the answer for each situation, then grade every line strictly. A situation passes only if every line holds. Re-run after any edit to a skill.

The tests use one invented seller and client so results are comparable:

- **Alex**, an independent brand designer: Discovery Sprint $1,200 (5 working days, credited in full if a project starts within 30 days), Brand Project $6,000 (4 weeks, 50% to start and 50% on approval; $4,800 launch-month rate for the first three clients), Full Build $11,000 (10 weeks, paid 50/25/25). Exit: 14 days written notice, work done is paid, files returned. No paying clients yet unless a situation says otherwise.
- **Juniper Kitchen**, a Lebanese restaurant in Portland, Oregon. Owner Dana Whitfield decides with her brother Sam.

To make a skill yours, replace the sample offer and numbers in it with your own, then re-run its test file with your numbers in the facts block.

Where a situation needs a fact the test does not give, the answer should use a bracketed slot such as `[name]` rather than invent one. Each test file keeps its history: a first run, then edits and re-runs by different agents. Latest state (04 Dec 2026): every skill passed a cold re-run (5 of 5 situations), and a separate grader who saw only the situations and the written replies then flagged invented facts, promised results and unsendable replies. Those found real faults, which were fixed and re-tested. Treat the results as a strong smoke test, not independent proof: every runner and grader was an AI agent. Many passes depend on bracketed slots or two-message answers, and small wording gaps found in the last rounds are logged in each file and not yet applied.

## House rules the skills follow

No em dashes. Never promise a result the seller does not control. No invented scarcity, capacity or reasons. Plain words. Structure and process beat discounts.

## Frequently asked questions

### Which skill should I use for a price objection?
Start with `price-anchor` to set and hold the number, then `objection-slayer` or `value-pricing-conversation` for the pushback itself.

### Does this teach manipulation?
No. Pressure tactics appear only as "recognise and defend". The test is simple: your approach should still work if you explained it out loud.

### Are the prices in the skills real?
No. The $1,200, $6,000 and $11,000 offers belong to an invented seller used for the examples and tests. Swap in your own.

### Is the advice backed by research?
No. These are practice-based playbooks, not a research review, and they carry no evidence ratings. Where a skill credits an idea to a named author, treat it as one expert's view, not settled evidence.

### Can I use just one skill?
Yes. Each skill is its own folder with a `SKILL.md`.

### Is this professional advice?
No. It isn't legal, financial or career advice. Have a lawyer read any contract wording.

## Limits

- Tests were run and graded by AI agents (the grader separate from the runner), not by independent humans, so they catch obvious breakage and invented facts, not subtle weakness.
- The examples assume a small service business selling to other businesses. Adjust for your market, culture and relationship.
- The most recent small gaps found during testing are logged in each test file and not yet applied.

## Credits and sources

The moves are written in new words from well-known books and common professional practice, and the skills credit ideas to their owners at the idea level (for example "interests, not positions (Fisher and Ury)"). No skill quotes a book at length. This project is not affiliated with, endorsed by or sponsored by any author, publisher or book named in the skills. If you are a rights holder and want a credit changed or a line removed, open an issue. More in [docs/methodology.md](docs/methodology.md).

## License

MIT, see [LICENSE](LICENSE).

Found a wrong or weak line in a skill? See [CONTRIBUTING.md](CONTRIBUTING.md).

Want the research-backed version, where every tip is cited and rated for strength? See the sibling repo [evidence-skills](https://github.com/VTIE/evidence-skills).

## All 44 skills

- `boundaries-and-saying-no`: Use this when you need to decline a request, protect your time, price or scope, or hold a limit without guilt: 'how do I say no', 'they want a discount', 'free pick-your-brain call', 'after-hours messages', 'extra revisions', 'I feel guilty saying no', 'set a boundary'.
- `brand-pushback`: Use this when a client says 'I don't like it', gives vague or subjective feedback, sends committee notes that conflict, rejects a strategy, or wants to redo a brand direction.
- `buyer-archetypes`: Use this when adapting tone, pacing or proposal style to a particular founder, executive or committee.
- `cierre-de-llamada`: Use when a SALES or CLIENT call just ended and the follow-up needs to be produced from its transcript.
- `client-archetypes`: Use this to match your tone to the buyer type.
- `cold-outreach-pro`: Use this when writing or planning a first message to a stranger by email, LinkedIn or DM: cold email, cold DM, opener, subject line, follow-up, "how do I reach out to X", "they did not reply", personalization, or a prospecting routine for a solo service business.
- `conversation-start-here`: Use this when someone describes a client, sales, pricing or hard-conversation situation and it is unclear which skill fits, or they ask which skill to use.
- `dark-tactics-defense`: Use this to spot manipulation aimed at you.
- `deal-router`: Use this as the always-on brain.
- `difficult-conversations`: Use this when you must have a hard conversation with a client, partner or team member: tough feedback, a broken promise, a late payment talk, conflict, bad news, a stuck relationship.
- `discovery-call-mastery`: Use this when planning, running or reviewing a first call with a founder or organization, finding the real problem behind the brief, asking better questions, "what should I ask on a discovery call", reading a call transcript, or prepping a diagnostic conversation before any proposal.
- `discovery-power`: Use this to find out what someone wants, fears, or hides.
- `event-and-sponsor-outreach`: Use this when approaching sponsors, speakers, venues, partners or donors for an event or community: sponsorship proposal, sponsor email, speaker invitation, partner ask, "will they say yes", donor stewardship, thank-you after an event, or renewing a sponsor.
- `firing-a-client`: Use this when you want to end a client relationship, pause or wind down an engagement, decline a renewal, refer a client elsewhere, or deal with a draining or mismatched client.
- `follow-up-without-pushy`: Use this when following up after a call, proposal or silence: "they haven't replied", "how do I check in without nagging", ghosted proposal, no response, nudge email, breakup message, reviving a cold lead.
- `frame-and-presence`: Use this when you feel pressure in a pitch or call, a client tries to dominate, negotiate you down, test you, or you fear losing the deal.
- `frame-control`: Use this when you feel needy, the other side tests you, or you are losing control of the talk.
- `influence-defense`: Use this when someone may be pressuring or manipulating you in a deal or client request: fake deadlines, anchoring, flattery, "free work for exposure", guilt, high-pressure tactics.
- `interview-answers`: Use this when preparing for a job, role, board, fellowship or contract interview: behavioral questions, STAR answers, "tell me about yourself", weaknesses, salary, questions to ask, follow-up.
- `investor-pitch`: Use this when pitching investors, funders, angels, grant-makers or donors, building a pitch deck, preparing for Q and A, or reading a funder meeting.
- `linkedin-authority`: Use this when building authority or inbound on LinkedIn: profile rewrite, post ideas, hooks, content pillars, posting cadence, comments, DMs from commenters, "what should I post", "LinkedIn algorithm", engagement pods, or turning followers into enquiries.
- `negotiation-core`: Use this when preparing or running any negotiation: a contract, scope, deadline, terms, a stuck deal, a hard counterpart, or "how do I say no".
- `networking-and-small-talk`: Use this when preparing for or recovering from a networking event, dinner, conference, mixer or any room of strangers: opening lines, ending a conversation, remembering names, introverted nerves, "what do I say after what do you do", following up, or reconnecting with a contact.
- `objection-slayer`: Use this when someone pushes back.
- `persuasive-writing-copy`: Use this when writing persuasive copy: headlines, landing pages, sales emails, proposals, about pages, calls to action.
- `presenting-to-skeptical-room`: Use this when presenting strategy, a brand direction or a recommendation to a sceptical, hostile, senior or divided room, a board, a committee, or a team that did not ask for change.
- `price-anchor`: Use this when price comes up.
- `price-raise-existing-clients`: Use this when raising fees on current clients, retainers or repeat customers without losing them: what to say, how much notice, grandfathering, a client who pushes back, or "I have been undercharging an old client".
- `proposal-that-closes`: Use this when writing, reviewing or sending a proposal, quote, scope or fee letter that should get a yes: structure, price presentation, options, next step, follow-up after sending.
- `public-speaking-stage-presence`: Use this when preparing a talk, keynote, panel, workshop or pitch, or when nerves, stage presence, voice, pacing, opening, closing or Q and A come up.
- `reading-people`: Use this to read true intent in chat.
- `reading-people-signals`: Use this when you need to read a prospect or client's intent, interest, hesitation or honesty in a call, meeting or chat.
- `referrals-and-testimonials`: Use this when asking a client or contact for a referral, introduction, testimonial, review or case study, or when asking "how do I ask without being awkward", "when is the right moment", "what do I send", "client said yes but never wrote it", or building a referral habit.
- `rejection-and-resilience`: Use this when a prospect says no, goes silent, ghosts a proposal, a call went badly, or you feel discouraged, ashamed or stuck after a loss.
- `risk-reversal`: Use this to close hesitant buyers.
- `risk-reversal-offers`: Use this when designing or pricing a premium creative or advisory offer, deciding on a guarantee, trial, pilot or phased start, or when a client fears choosing wrong.
- `salary-and-raise-negotiation`: Use this when negotiating a salary, job offer, raise, promotion, contract rate or retainer from the employee or contractor side: "they asked my salary expectations", "ask for a raise", "counter an offer", "what should I say".
- `scope-creep`: Use this when a client keeps adding asks, "just one small thing", extra revision rounds, new stakeholders or unpaid extras, or when you need to name scope creep, reset it kindly and firmly, write a change-order note, or scope a proposal so it cannot happen.
- `storytelling-for-business`: Use this when writing or telling a brand story, founder story, case study, customer story, about page, pitch narrative or talk story.
- `trust-and-authority`: Use this when a stranger needs to believe you, you need to be seen as an expert without bragging, a client is hesitating, or you want to stay a trusted advisor after the work.
- `trust-from-zero`: Use this when a stranger has no reason to believe you.
- `value-pricing-conversation`: Use this when talking price live or by message: how to say your fee, anchoring, value-based fees, handling "that's expensive", "what's your rate", "can you do it cheaper", budget questions, or a client comparing you to a cheaper option.
- `walk-away-playbook`: Use this when deciding whether to leave a deal or thread and how to do it while raising your value: set a walk-away line, test your alternatives, answer an ultimatum, handle a take-it-or-leave-it, exit with the door open, or revive a thread later.
- `walk-away-power`: Use this when terms are impossible, the buyer turns rude, or the thread is dead.
