---
description: Run the planner's checks on a plan and list what blocks launch and what to fix, node by node
argument-hint: "[plan id or name]"
---

Check a paid media plan. In these steps `canvas.mjs` is `${CLAUDE_PLUGIN_ROOT}/tools/canvas.mjs` (if that wasn't filled in, it is `tools/canvas.mjs` in the paid-media-planner plugin's folder).

1. Find the plan: `node "${CLAUDE_PLUGIN_ROOT}/tools/canvas.mjs" list`. Use the one `$ARGUMENTS` names, otherwise the most recently updated; if several are plausible, ask which.
2. Run `canvas.mjs validate <id>`.
3. List the results grouped by severity (`error` first), each with the node it is on and the fix. If there are none,
   say the plan passes the checks and that these are structural checks, not a strategy review
   (`/paid-media-planner:review` does that).
