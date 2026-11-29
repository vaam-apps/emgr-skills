# The parity rule

> **Every feature lands in three places or it has not landed: the code, the
> docs, and the skills.**

A document that lags is worse than none, because people trust it. A skill that
lags is worse still, because an agent does not merely trust it — it **acts** on
it, at machine speed, across every session that loads it.

So this repository ships a gate, and it fails in **both** directions:

```bash
node tools/verify-coverage.mjs /path/to/image-resizer
```

- **docs → skills.** An emgr documentation page — a page in the mkdocs tree
  under `docs/`, an `adr/*.md`, a `helm/*/Chart.yaml`, or a `.roo/rules/*.md`
  — that no skill claims fails the gate. That is the half that catches a
  feature shipping with no briefing.
- **skills → docs.** A path claimed in `coverage.json` that no longer exists
  in image-resizer fails the gate. That is the half that catches a skill still
  describing something that moved or was deleted.

A one-directional gate rots in the direction nobody looks.

`coverage.json` is the map. An entry earns its place by prose that actually
covers the path — **the gate checks the claim exists; a reviewer checks it is
true.** Green means "every documentation page is claimed by some skill and no
skill cites a dead path". It cannot read prose, so it does **not** mean the
claiming skill says anything true about that page.

CI runs the gate against image-resizer's `main` daily and on every push, so a
merge there that outruns this repository shows up here as a red build rather
than as a confidently wrong agent three weeks later. The checkout is
full-depth, deliberately — the gate asks git _when_ a page was added.
