---
description: Have Claude review a campaign plan as a senior paid-media strategist before spend, with feedback pinned to each node
argument-hint: "[plan id or name] [what to focus on, optional]"
---

Review a paid media plan. In these steps `canvas.mjs` is `${CLAUDE_PLUGIN_ROOT}/tools/canvas.mjs` (if that wasn't filled in, it is `tools/canvas.mjs` in the paid-media-planner plugin's folder).

1. Find the plan: `node "${CLAUDE_PLUGIN_ROOT}/tools/canvas.mjs" list`. Use the one `$ARGUMENTS` names, otherwise the most recently updated; if several are plausible, ask which. Anything else in `$ARGUMENTS` is the user's focus, and it wins over the defaults.
2. Follow the paid-media-planner skill's **Review plan** steps: write the `summary` and the node-anchored `items`
   into the plan's `feedback`. Don't edit nodes.
3. Report the verdict, the biggest risk and the highest-leverage fix in chat, then the `error` and `warn` items.
   The open canvas shows the rest on each node.
