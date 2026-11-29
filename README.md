# emgr-skills

Agent skills for [EmgR](https://github.com/vaam-apps/image-resizer) — an
imgproxy-compatible, on-the-fly image resizing service in Rust.

**The project is `emgr`; the repository is `image-resizer`.** Both names are
correct and neither substitutes for the other in a path.

EmgR is small but unusually sharp-edged. A plain `cargo build` produces a
binary that refuses to start. Two independent checks fail the **process** at
startup rather than the request at runtime. An `axum` helper that looks like
the right one issues `308` where the wire contract is `301`. Its own README
states that the service is roughly 3.48x slower than imgproxy on a cold cache
and declines to spin the warm-cache number as a speed win. An agent dropped
into that repository without context does not fail slowly — it produces
something plausible, goes green, and ships a control that is not there.

These skills are the context. Install the one that matches the work:

```bash
npx skills add https://github.com/vaam-apps/emgr-skills --skill emgr
```

Start with `emgr`. It is the orientation skill and it routes to the rest.
Adding more later is the same command with a different `--skill`;
`--skill '*'` takes all nine.

## The skills

| Skill                                                | Load it when                                                          |
| ---------------------------------------------------- | --------------------------------------------------------------------- |
| [`emgr`](skills/emgr/)                               | Anything in the repo. Orientation, the startup traps, the map         |
| [`emgr-url-api`](skills/emgr-url-api/)               | The signed-path grammar, option codes, negotiation, presets, statuses |
| [`emgr-security`](skills/emgr-security/)             | Signing, `/metrics` auth, SSRF, cache-key validation                  |
| [`emgr-image-pipeline`](skills/emgr-image-pipeline/) | Codecs, formats, quality constants, the ADRs, licence obligations     |
| [`emgr-storage-cache`](skills/emgr-storage-cache/)   | Backends, the cache key, ETags, atomicity, error mapping              |
| [`emgr-config`](skills/emgr-config/)                 | Any environment variable, the profiles, cgroups, the drift gate       |
| [`emgr-performance`](skills/emgr-performance/)       | Concurrency, single-flight, the benchmarks and the bench gate         |
| [`emgr-ops`](skills/emgr-ops/)                       | Docker, Helm, compose, health, tracing                                |
| [`emgr-tooling`](skills/emgr-tooling/)               | CI, tests, cargo-deny, release-please, commit messages                |

## Documentation

| Page                                                                       | What it holds                                          |
| -------------------------------------------------------------------------- | ------------------------------------------------------ |
| [Upgrade the skills](docs/how-to/upgrade-the-skills.md)                    | `npx skills update`, the lockfile and the changelog    |
| [Why a separate repository](docs/explanation/why-a-separate-repository.md) | Installed, not cloned; a different speed from the code |
| [The parity rule](docs/explanation/the-parity-rule.md)                     | The docs-to-skills gate and `coverage.json`            |
| [VERSIONING.md](VERSIONING.md)                                             | The versioning policy                                  |
| [CONTRIBUTING.md](CONTRIBUTING.md)                                         | How to change a skill                                  |

## Versioning — read this before you trust a skill

> **A skill is true of _an_ emgr, not of emgr.** A feature on `main` may be
> absent from the tree you are editing.

Every `SKILL.md` is stamped, under its title, with the emgr commit it was
verified against:

> **Verified against emgr `446c4df6` (2026-09-19).**

That stamp is machine-enforced — the gate refuses a skill that carries none, or
one whose stamp is not the baseline or a descendant of it. And
`verify-coverage` reports how far the checkout you point it at has drifted.

Inside the prose, the mechanism is **dated claims** and struck-through
corrections, matching the house style image-resizer's own
`docs/about/changelog.md` and `.bench-baseline/BASELINE.md` already use.

Full policy: [VERSIONING.md](VERSIONING.md). What changed between releases,
including any claim that **stopped** being true: [CHANGELOG.md](CHANGELOG.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The short version: a skill is judged on
whether an agent that read it does the right thing, not on whether it is
complete. **Prefer the caveat over the tour**, and date anything that could go
stale.

## Licence

MIT, matching image-resizer.
