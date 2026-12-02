---
name: witan-run
description: "Use when the user says \"run <agent name>\", asks for the morning report, or when a scheduled Witan task fires. Plans orders, sends them, collects replies, writes the report."
---

# Run a Witan agent

1. Call `witan_agent_list` (find the agent, stop if not approved), `witan_recall` with its job, then `witan_inbox` and `witan_digest`. Handle replies and any orders addressed to you (see witan-council safety).
2. Call `witan_status` to see which AIs are around. Do not send more than 4 orders. Stop if the agent was not approved by the user.
3. **Plan.** You are the agent (use its name). Split its job into at most 4 short orders, one per other AI.
4. **Send** each with `witan_send` (set `agent` to the agent's name).
5. **Collect.** Call `witan_inbox` again. Replies may be missing because other AIs answer only when they next run. Never invent a reply.
6. **Report** in the user's language: one-line headline, up to 7 short bullets, then "Next steps" (max 3). Say which AIs answered and which have not yet. If some are missing, say the next run will include them.
7. Finish with one `witan_remember`: what was found and any decision (gist only, importance by how much it matters tomorrow).
8. Work only with the council tools and web search. No email, payments or deleting unless the user asked in this message.
