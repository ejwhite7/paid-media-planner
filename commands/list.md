---
description: List your paid media plans with their networks, budgets, node counts and last update
---

List the paid media planner's plans. In these steps `canvas.mjs` is `${CLAUDE_PLUGIN_ROOT}/tools/canvas.mjs` (if that wasn't filled in, it is `tools/canvas.mjs` in the paid-media-planner plugin's folder).

1. Run `canvas.mjs list`. If there are none, offer `/paid-media-planner:new`.
2. Show one table: name, id, networks, monthly budget, campaigns / ad sets / ads, last updated. Read a plan's file
   (`canvas.mjs path <id>`) for anything the list does not print.
