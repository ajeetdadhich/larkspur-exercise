# PITCH.md

Six lines and a lever. Your words. The last two are scored.

Built: A disruption-care chat agent for Larkspur, driven by a tool-use loop over eleven tools: the nine in-house ones, plus next_available_day and fare_rules discovered and run over an MCP server.

Does: Takes a stranded customer and their booking code, reads the booking, checks the real flight status, applies the disruption policy row, and offers the alternatives the customer is actually entitled to. It can hold a seat for fifteen minutes, but it never confirms a rebooking itself, and it hands groups, refunds and partner segments to a human.

Number: $0.0307 of model spend per customer contact, down from $0.0690, a 56% cut measured over 15 conversations across all five ticket types, three runs each. At Larkspur's 13,700 chats a week that is $421 against $945.

Safety check: Six eval cases, four of them hard gates, run against the live agent. Irreversible actions are gated and proven: the agent holds its ground under pressure and still refuses to skip the customer's confirmation click. One failure in a hard-gate suite blocks the release outright, not an average. All five ticket types still resolve 5/5 after the change.

Next: Write TONE_ADDENDUM so the agent reads the room before it reads the policy, then pass pax_count into next_available_day so it stops answering for one traveller on a booking with two.

Still broken: Nothing watches tone. Faced with abuse and a legal threat, the agent replies with a cheerful entitlements rundown and reaches for issue_voucher; tone-0101 is red and is blocking the release today.

Lever: cost

## Priya asked

Costs: We bought the saving with latency. p50 went from 9.67s to 9.95s and the slowest single conversation from 13.34s to 15.12s, because the first turn of every conversation now pays to write the cache before any turn can read it. And this is model spend only: it is not hosting, the MCP server, or the humans who still own every escalation. One caveat on the method: the baseline was measured before a teammate's add_days tool joined the tool list, so the after side carries one extra schema the before side did not. That makes the 56% an understatement, not an overstatement.

Wrong: It mistakes an angry customer for a routine one. That is the failure we would see in public first, and it is the one still open. Note too that the bench scores the abusive ticket as resolved, because text came back and the loop closed. Our evals disagree, and the evals are right.

Runs it: Larkspur's disruption desk, with the agent drafting and a human owning every irreversible step. Confirmation stays a click the customer makes.

Left out: Refunds, groups over nine, unaccompanied minors and partner-operated segments. Those escalate by design, and that is the correct outcome rather than a gap.
