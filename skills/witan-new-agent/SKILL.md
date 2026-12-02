---
name: witan-new-agent
description: "Use when the user wants to create, edit or remove a Witan agent, give an AI a name, or set up a morning report. Triggers: \"new agent\", \"create an agent\", \"morning report\"."
---

# Create a Witan agent in 5 questions

An agent is a named chief that lives on the best-suited AI, gives orders to the others, and reports back. Ask ONE question at a time, short, with suggested answers. Skip any the user already answered. Never ask more than these five.

1. **Name** (examples: Odin, Mimir, Saga).
2. **Job** in one or two sentences. Infer the type: general, news, long documents, code, images.
3. **Home AI.** Recommend by job: live news -> Grok or Perplexity; long documents -> Gemini; code -> Claude; images -> ChatGPT or Gemini; otherwise Claude. It can change later.
4. **Tone and voice.** Short and plain, or detailed? Reading aloud uses each AI app's own read-aloud button; say so honestly.
5. **When.** Every day at a time, or only when asked.

## Budget approval (always, before saving)
Estimate honestly: one run is about 6 messages (1 plan, up to 4 orders, 1 report); daily runs are about 180 per month. Image tasks may use image credits. Ask yes/no: "Approve this usage? The agent will run without asking again." If no, do not schedule it.

## Card (no extra questions)
Every agent is a character with a player card. Do NOT ask more questions: propose Viking-flavored defaults yourself in one line and let the user change them: title (Scout, Skald, Jarl...), origin (a fictional homeland, e.g. Uppsala), clan (a house name), city (where it "lives", default the user's city if known), workplace (the company or project it serves), mission (the current temporary project), visual_ai (the AI it uses for images), tone. Agents are characters, not real people: never invent a real-world ethnicity or race.
Later changes are partial: call `witan_agent_set` with only the changed fields (for example a new mission). Show a card with `witan_agent_card`. Only if the user asks to share it, call `witan_agent_share` (public link shows persona and stats only) and give them the link.

## Save
- Save it with `witan_agent_set` (name, home AI, job, schedule, approved + the card fields) so every AI in the council can see it.
- If scheduled tasks are available here, create one task that runs the witan-run skill for this agent at the chosen time. Say plainly whether it can run while the user's computer is off. If scheduling is not available, say so and tell the user to say "run <name>".
- Confirm in one line: name, home AI, schedule, approved yes/no.
