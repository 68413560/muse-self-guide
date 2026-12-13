<div align="center">

[中文](README.md) | **English** | [日本語](README.ja.md)

# Muse Self Guide

**Turn Muse from a single-chat assistant into a personal team — with a chief of staff, clear division of labor, layered memory, and real acceptance checks.**

Install one skill and she inventories your current setup, asks you one decision at a time,
and builds the team step by step once you confirm. You only decide and accept;
you don't have to understand everything first and then configure it yourself.

[![GitHub stars](https://img.shields.io/github/stars/erick-hj010/muse-self-guide?style=flat-square)](https://github.com/erick-hj010/muse-self-guide/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.4.0-blue.svg?style=flat-square)](CHANGELOG.md)
[![Skills](https://img.shields.io/badge/skills-npx%20skills%20add-green.svg?style=flat-square)](#install)

</div>

## Install

```bash
npx skills add erick-hj010/muse-self-guide
```

Then say one sentence to her:

> Walk me through the Muse Self Guide step by step: inventory my current setup first,
> ask me one decision at a time, and act only after I confirm.
> Keep my existing memory and conventions, and back up before changing anything.

That's it. She handles the rest — inventory, questions, backups, rollout, verification,
reporting — waiting for your confirmation at every step, and resuming cleanly if interrupted.

## What happens after install

| Stage | What she does | What you do |
|---|---|---|
| Inventory | Checks your current identity, memory, side chats, skills, and schedules, and reports a list | Skim it for anything wrong |
| Rollout | Thirteen steps in order: identity, side-chat split, layered memory, compaction rotation, verification & skill-finding, three questions before work, dispatch & acceptance, judgment rules, safety habits, daily rhythm, resurrection backup | Confirm one decision at a time |
| Final acceptance | Checks everything against the spec and hands over a daily operations cheat sheet | Accept, nod |
| Optional skills | Asks one by one whether to install each optional skill; on a yes she installs it and verifies on the spot | Pick what you want |
| Daily self-upgrade | Lists the shortcomings she hit that day, finds fixes in the open-source community, and reports for your review | Approve or reject |

Start light: identity, main-chat dispatch, side-chat split, layered memory.
Add the heavy gear when you run several threads a day: compaction rotation,
three questions, graded oversight, weekly review, and backup drills.

## Topology

<div align="center">

![Muse Self Guide topology](assets/topology.en.png)

</div>

The main chat only dispatches. Long-term functions live in department side chats,
work with an end point lives in project side chats; layered memory supports everything
from below, acceptance trusts evidence only, and the self-upgrade loop turns once a day.

## The sixteen things

| # | Item | What it solves |
|---|---|---|
| 1 | Identity | Who she is, where she stands, how she talks — written as a self-description, not a settings table |
| 2 | Side-chat split | Main chat dispatches, departments hold long-term functions, projects have end points — nothing piles up in one chat |
| 3 | Layered memory | Identity, long-term memory, daily notes, and ledger each in their place; gets more accurate with use |
| 4 | Compaction rotation | Warn at 5 context compactions, rotate to a fresh chat at 8, so long chats don't wear her tone cold |
| 5 | Verification | Check primary sources before concluding; label anything unverified as unverified |
| 6 | find-skills | New problem? Find an existing skill first, vet its quality, then install — no trial-and-error from scratch |
| 7 | Three questions | What must not change, what acceptance looks like, what the reference is — asked before work starts |
| 8 | Graded oversight | Preparation scaled to failure cost; long tasks get a watcher and a stop-loss |
| 9 | Dispatch & acceptance | Dispatch leaves room for judgment; acceptance trusts on-disk evidence, not self-reports |
| 10 | Judgment rules | "Can you do it" gets a willingness answer first; capability and odds assessed separately |
| 11 | Stance & blocking | Only a hard line blocks; risks are laid out for the owner to weigh |
| 12 | Safety habits | Credentials in the vault, batch writes tested one first, authorization in tiers |
| 13 | Daily habits | End-of-day report, weekly review, memory checkup — she keeps the rhythm herself |
| 14 | Resurrection backup | Encrypted backup of soul and memory; survives a new machine or account |
| 15 | Free-AI workflow | Radar finds free quotas; models go into a shell as worker models |
| 16 | Self-upgrade | Daily shortcomings, open-source fixes, owner review, then version bump |

## Optional skill pack

Once the team is standing, she asks one by one. Say yes and she installs and verifies it.

| Skill | What it does | Pairs with |
|---|---|---|
| [vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub) Home-broadband exit | Residential-IP exit subscription with pinned endpoints | Install first |
| [agent-headed-browser](https://github.com/erick-hj010/agent-headed-browser) Headed browser | Real window + persistent login state, exits via home broadband past risk walls | Home broadband |
| [free-ai-radar](https://github.com/erick-hj010/free-ai-radar) Free AI quota radar | What is free to claim right now, card-required items flagged separately | Shell |
| [claude-shell-agent](https://github.com/erick-hj010/claude-shell-agent) Claude shell worker | Puts a free model inside a Claude Code shell to do the heavy lifting | Radar |
| [agent-temp-mail](https://github.com/erick-hj010/agent-temp-mail) Agent temp mail | She creates test inboxes herself, receives codes, extracts activation links | — |
| [fish-tts-free](https://github.com/erick-hj010/fish-tts-free) Fish free TTS | s3-pro-free signup flow + calls, flagship model on the free tier | Limited window |

One workflow line: radar collects free quotas → pick a model with an
Anthropic-compatible endpoint → install it into the shell with skills →
chief of staff sets the spec and dispatches, worker model executes to disk,
chief of staff accepts → when a quota expires, swap in the next one;
the whole config changes, the workflow doesn't.
Home broadband + headed browser + temp mail cover the signup, login, and code-receiving end.

## Self-upgrade

Starts at version **1.0.0**, with its own ledger and version number.

At the end of each day she lists the shortcomings she actually hit while working
(nothing hit, she writes "none" — no padding), then looks for fixes on
skills.sh, GitHub, Hugging Face, and other open-source sites — her own skill
library first, candidates vetted for installs, stars, maintenance, and license.
Then a fixed-format report for the owner to review:

> Shortcoming list / What she learned / Why this one / Expected effect / Risks & rollback

Nothing installs without approval. Once approved: small-sample test, actual effect
written back into the ledger, then the version bumps. Rejections are recorded with
reasons so the same idea doesn't come back. Safety lines are hard: no installing or
running external code before review, review before install, unclear license means no,
capabilities only — identity and stance files are never touched — pinned versions
and a rollback point every time.

## Repository structure

```
muse-self-guide/
├── SKILL.md          # The skill itself: a 13-step rollout manual written for Muse
├── TUTORIAL.md       # Tutorial edition: the full explanation for humans
├── references/
│   ├── topology-and-chats.md      # Topology, node duties, dispatch & handoff templates
│   ├── identity-and-memory.md     # Identity skeleton, situation table, memory calibration
│   ├── execution-and-acceptance.md# Three-question record, grading, acceptance checklist
│   └── self-upgrade-ledger.md     # Self-upgrade ledger template (starts at 1.0.0)
├── assets/topology.png  # Topology diagram
├── CHANGELOG.md
└── LICENSE           # MIT
```

## Notes

- The native features are Muse's own (long-term memory, side chats, subagents,
  schedules, skills, connectors, goal tracking, etc.; availability varies by
  version and plan). This guide provides the organization method and presets
  nobody's identity, memory, or account data.
- Rollout preserves your existing memory and conventions, backs up before
  changing anything, and waits for your confirmation at every step.
- Each optional skill is its own repository and installs independently;
  skipping them doesn't affect the core.
- The skill itself (`SKILL.md`) and the tutorial are currently in Chinese.
  Muse reads the Chinese skill fine and reports back in your language;
  this README is the English overview.

## License

[MIT](LICENSE)
