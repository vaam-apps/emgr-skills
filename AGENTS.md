# Agent guide: emgr-skills

`CLAUDE.md` is a symlink to this file. Edit `AGENTS.md` only.

## What this is

Agent skills for EmgR, an imgproxy-compatible image resizing service in Rust. The
repository is `emgr-skills`; the project they describe lives in `vaam-apps/image-resizer`.
Nine skills sit under `skills/` (`emgr` is the entry point and routes to the rest). Other
repositories install them with `npx skills add https://github.com/vaam-apps/emgr-skills --skill emgr`.
`README.md` and `CONTRIBUTING.md` hold the details.

## How we work

This repository follows AA-SSDLC. Load the `aa-ssdlc` skill before any change. It holds the
gates, the risk tiers and the documentation rules. Install or update the skills with
`npx skills add vaam-apps/aa-ssdlc`, pinned in `skills-lock.json`.

Rules of this repository that override the skills:

- None.

## Commands

```sh
node tools/verify-coverage.mjs /path/to/image-resizer   # the docs parity gate (verify.yml)
npx --yes prettier@3 --check "**/*.{md,json,yml}"        # the format check (verify.yml)
```

## Commits

Conventional Commits, with the skill as scope when one skill changes, such as
`docs(emgr-url-api): ...`.
