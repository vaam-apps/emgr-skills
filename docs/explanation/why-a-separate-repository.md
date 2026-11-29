# Why a separate repository

Two reasons, and the second is the load-bearing one.

A skill is **installed, not cloned**. `npx skills add` fetches one directory
into `.agents/skills/` and pins its hash in `skills-lock.json`. That works for
any project that _calls_ emgr — someone building signed URLs from a CDN edge
worker gets `emgr-url-api` and `emgr-security` without vendoring the whole
tree.

And skills must be able to **move at a different speed from the code**. A
skill is not documentation-of-record; it is a briefing, and a briefing that has
to clear the full CI gate to be corrected is a briefing nobody corrects.

The cost of that separation is drift, and drift is what [the gate](the-parity-rule.md) exists
to refuse.
