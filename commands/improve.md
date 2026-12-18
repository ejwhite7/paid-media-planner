---
description: Improve named campaigns, ad sets or ads in a plan, changing only those nodes and noting why on each
argument-hint: "[plan id or name] <nodes to change> [what to improve]"
---

Improve part of a paid media plan. In these steps `canvas.mjs` is `${CLAUDE_PLUGIN_ROOT}/tools/canvas.mjs` (if that wasn't filled in, it is `tools/canvas.mjs` in the paid-media-planner plugin's folder).

1. Find the plan: `node "${CLAUDE_PLUGIN_ROOT}/tools/canvas.mjs" list`. Use the one `$ARGUMENTS` names, otherwise the most recently updated; if several are plausible, ask which.
2. Find the nodes `$ARGUMENTS` names (by name or id) in the plan file (`canvas.mjs path <id>`). If none are named,
   ask which ones, or offer to use the `error` and `warn` items from the last review.
3. Follow the paid-media-planner skill's **Improve selection** steps on those nodes only, then run `validate`.
4. List each change and why in chat.
