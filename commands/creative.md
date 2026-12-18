---
description: Make finished creative for a plan's produced ads with the image, video or design tools this session has, and attach it to each ad
argument-hint: "[plan id or name] [ads to make creative for, default all produced ads]"
---

Make creative for a paid media plan. In these steps `canvas.mjs` is `${CLAUDE_PLUGIN_ROOT}/tools/canvas.mjs` (if that wasn't filled in, it is `tools/canvas.mjs` in the paid-media-planner plugin's folder).

1. Find the plan: `node "${CLAUDE_PLUGIN_ROOT}/tools/canvas.mjs" list`. Use the one `$ARGUMENTS` names, otherwise the most recently updated; if several are plausible, ask which. The ads in scope are those `$ARGUMENTS` names, otherwise every `produced` ad with no media. Creator-led
   (`ugc`) ads stay empty.
2. Say which tools this session has for images and video before you start. If it has none, say so and stop: the
   placeholders stay.
3. Follow the paid-media-planner skill's **Design creative** steps. Look at every output before you attach it with
   `canvas.mjs attach <plan> <ad id> <file>`.
4. List what was attached and what was skipped, with the reason.
