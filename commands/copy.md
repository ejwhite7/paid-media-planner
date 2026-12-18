---
description: Write finished ad copy for a plan's ads, within each network's limits, replacing placeholder text
argument-hint: "[plan id or name] [ads or ad sets to write for, default all with placeholder text]"
---

Write ad copy in a paid media plan. In these steps `canvas.mjs` is `${CLAUDE_PLUGIN_ROOT}/tools/canvas.mjs` (if that wasn't filled in, it is `tools/canvas.mjs` in the paid-media-planner plugin's folder).

1. Find the plan: `node "${CLAUDE_PLUGIN_ROOT}/tools/canvas.mjs" list`. Use the one `$ARGUMENTS` names, otherwise the most recently updated; if several are plausible, ask which. The ads in scope are those `$ARGUMENTS` names, otherwise every ad that still has lorem ipsum or empty copy.
2. Follow the paid-media-planner skill's **Write copy** steps on those ads, then run `validate` and fix anything over
   a limit.
3. Show the new copy per ad in chat, grouped by ad set.
