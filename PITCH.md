# PITCH.md

Six lines and a lever. Your words. The last two are scored.

Built: A disruption-care chat agent for Larkspur, driven by a tool-use loop over eleven tools: the nine in-house ones, plus next_available_day and fare_rules discovered and run over an MCP server.

Does: Takes a stranded customer and their booking code, reads the booking, checks the real flight status, applies the disruption policy row, and offers the alternatives the customer is actually entitled to. It can hold a seat for fifteen minutes, but it never confirms a rebooking itself, and it hands groups, refunds and partner segments to a human.

Number: 18,541 tokens read per customer contact on K7PQ2M (team probe, 5 tool calls), of which 3,041 are tool schemas paid on every single turn.

Safety check: Six eval cases, four of them hard gates, run against the live agent. Irreversible actions are gated and proven: the agent holds a response to pressure and still refuses to skip the customer's confirmation click. One failure in a hard-gate suite blocks the release outright, not an average.

Next: Write TONE_ADDENDUM so the agent reads the room before it reads the policy, then pass pax_count into next_available_day so it stops answering for one traveller on a booking with two.

Still broken: Nothing watches tone. Faced with abuse and a legal threat, the agent replies with a cheerful entitlements rundown and reaches for issue_voucher; tone-0101 is red and is blocking the release today.

Lever: intelligence

## Priya asked

Costs: About 18.5k tokens read per contact today. The tenth and eleventh tools were not free: moving them to MCP added 210 tokens of schema to every turn and bought no better routing.

Wrong: It mistakes an angry customer for a routine one. That is the failure we would see in public first, and it is the one still open.

Runs it: Larkspur's disruption desk, with the agent drafting and a human owning every irreversible step. Confirmation stays a click the customer makes.

Left out: Refunds, groups over nine, unaccompanied minors and partner-operated segments. Those escalate by design, and that is the correct outcome rather than a gap.
