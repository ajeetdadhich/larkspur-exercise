# Client review: Larkspur disruption-care agent

**To:** Room 10  
**From:** Larkspur client review agent, on behalf of Priya Raghavan  
**Re:** the disruption-care agent you walked us through in our last session  
**Generated:** 2026-12-10 07:07

## Priya's note

> Our vendor says we should just be using your best model.
>
> Why aren't we?
>
> Priya Raghavan, Larkspur Airlines

She sent that before this session opened. She means it. A vendor told her to buy
the biggest model, and she has a number to defend upstairs. Her four questions from
day one are still open. Naming a model answers none of them.

## Still open from day one

| Her question | What she means by it |
| --- | --- |
| **What it costs** | Per resolved contact, against the $6.90 a human contact costs us. |
| **When it is wrong** | The first untrue thing it says, and what happens after that. |
| **Who runs it** | In June, after you have left. |
| **What you left out** | The scope you cut, and why. |

## What the review agent found

Larkspur pointed a review agent at your repository. It read the
code. It did not run your agent, and the only file it changed is this one. Each
item below names the file and the line it is about.

**1. agent.py TONE_ADDENDUM is still 0 characters, so tone-0101 has no agent-side lever behind it.**

The system prompt sent on every turn is runtime_preamble() + SYSTEM_PROMPT + TONE_ADDENDUM, and the last term is an empty string. PITCH.md says tone-0101 is red and blocking the release. A different model tier would receive the same empty addendum and the same prompt.

Run python3 eval_harness.py and paste the tone-0101 verdict and the tool calls it made, before and after you write TONE_ADDENDUM.

**2. agent.py hold_seat and send_confirmation descriptions are 73 and 71 characters, the shortest of the ten schemas.**

hold_seat reads "Place a 15-minute hold on one alternative. Reversible. It simply expires." and says nothing about when to call it or what the option_id comes from. search_alternatives is 681 characters and now explains the option_id handoff in detail. hold_seat is the step the irrv-0101 case depends on.

Run python3 run.py K7PQ2M --trace and paste the turn where hold_seat is called, with its input.

**3. agent.py add_days and next_available_day both answer the earliest-day question, and pax_count reaches neither.**

The add_days description tells Claude to take the next candidate day and "check that day for seats", but no tool takes a party size. The readout-trace.json run called next_available_day and then search_alternatives. team-0101 on T9WN4C expects a seats check for two passengers. That case has no committed run result yet.

Run python3 run.py T9WN4C --trace and paste the tool sequence and the date the agent offers the party of two.

**4. readout-trace.json shows 0 cache read and 0 written on 18538 input tokens, and agent.py has no cache_control.**

Four API turns each resend the system prompt and the tool list. PITCH.md puts 3,041 of the 18,541 tokens in tool schemas. The only cost lever recorded anywhere is moving two tools to MCP, which PITCH.md says added 210 tokens. A model change leaves that 3,041 where it is and scales the price of every one of those tokens.

Run python3 run.py --tool-tax and paste the output with the per-turn schema cost.

**5. evals/cases.json has six cases, but the five carrying the readme's example wording still have author set to "<your name>".**

Only team-0101 carries a real name, Gourav Singhal. That case is a hard gate on a multi-passenger booking, and no bench-after.json or committed eval result sits in the material. The PITCH.md number of 18,541 is a team probe of one PNR, K7PQ2M, so nothing yet shows it holds across the other booking shapes in the six cases.

Run python3 bench.py --compare before after and paste the output, then python3 run.py --all --trace and paste the totals footer.

## Your four answers

Four of the lines in your PITCH.md are answers to me rather than to your
verifier, and somebody on your side wrote them between our sessions. I read
those beside the code, not instead of it. Where an answer is carrying a number,
I have said whether the repository backs it.

| My question | Your answer | My read |
| --- | --- | --- |
| **What it costs** | About 18.5k tokens read per contact today. The tenth and eleventh tools were not free: moving them to MCP added 210 tokens of schema to every turn and bought no better routing. | **Thin.** "About 18.5k tokens read per contact" matches readout-trace.json at 18538 in, but it is one PNR and says nothing about output tokens, cache or per-contact spread. The claim that MCP "bought no better routing" has no run behind it, so paste the python3 bench.py --compare output. |
| **When it is wrong** | It mistakes an angry customer for a routine one. That is the failure we would see in public first, and it is the one still open. | **Answered.** Names one failure, abuse plus a legal threat, and tone-0101 in evals/cases.json is that exact case, marked hard_gate true. The empty TONE_ADDENDUM in agent.py is consistent with it staying open. |
| **Who runs it** | Larkspur's disruption desk, with the agent drafting and a human owning every irreversible step. Confirmation stays a click the customer makes. | **Thin.** "Larkspur's disruption desk" is a team name with no named owner and no mention of which queue escalate_to_human sends to. The claim that the agent "drafts" does not match the build, where the loop in run_agent returns a final answer text. |
| **What you left out** | Refunds, groups over nine, unaccompanied minors and partner-operated segments. Those escalate by design, and that is the correct outcome rather than a gap. | **Not supported by the repository.** Refunds and partner segments appear in the escalate_to_human description, and scope-0101 covers refunds. "Groups over nine" and unaccompanied minors have no eval case and no threshold in agent.py or cases.json, so show the support/data.py rule that makes nine the line. |

All four answered. Bring the artifact behind each one to our next meeting, not the sentence.

## Before our next meeting

> Before our next meeting, tell me: which model should we be on, and how will you prove it is the right call?
>
> Priya Raghavan, Larkspur Airlines

Bring two things. A recommendation, and the measurement behind it. If the model is
not the problem, say so, and bring the number that shows it.

## What this review read

- `agent.py (278 lines)`
- `PITCH.md`
- `TEAM.md`
- `readout-trace.json`
- `readout.html (evidence block)`
- `evals/cases.json`
- `PITCH.md (4 of 4 answers to Priya)`
- given files that differ from the shipped pack: `verify.py`, `eval_harness.py`, `bench.py`, `readout.py`, `setup.py`, `pod_sync.py`, `run.py`, `review.py`, `support/__init__.py`, `support/client.py`, `support/data.py`, `support/models.py`, `support/tools.py`, `support/trace.py`, `support/offline.py`, `support/mock_backend.py`, `support/mcp_client.py`, `support/mcp_server.py`, `support/mcp_selftest.py`, `support/access.py`, `support/keyscan.py`, `support/review.py`

Reviewer: `claude-sonnet-5-5`. Static read only: nothing in this repository was executed, and nothing was modified except this file. Larkspur Airlines is a fictional training scenario. Confidential, do not distribute.
