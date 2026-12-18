---
description: Build a paid media campaign plan from a short description, sized to the budget across the right networks, with finished ad copy
argument-hint: "<what the campaign is for, budget, audience and networks if known>"
---

Build a new campaign plan from chat. In these steps `canvas.mjs` is `${CLAUDE_PLUGIN_ROOT}/tools/canvas.mjs` (if that wasn't filled in, it is `tools/canvas.mjs` in the paid-media-planner plugin's folder).

1. If `$ARGUMENTS` is empty, ask what the campaign is for, the monthly budget, the audience and the networks if known.
2. Create the plan: `canvas.mjs new "<short name>"`.
3. Follow the paid-media-planner skill's **Build from prompt** steps on that plan, using `$ARGUMENTS` as the brief.
4. Run `canvas.mjs validate <id>` and `canvas.mjs layout <id>`, then summarise the structure (campaigns, ad sets,
   ads, budget per network) and any validation errors.
5. Offer `/paid-media-planner:open` to see it on the canvas, or `/paid-media-planner:review` for a critique.
