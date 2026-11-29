# Jordan Christley

I build and operate production agent systems: a multi-agent harness with enforced depth limits and verification gates, plus the client products it ships. Houston, TX.

## What I build

- **Agent orchestration** — plugins and harnesses that give agents real structure: parent/child session trees, durable journals, handoff injection, and depth ceilings that stop runaway recursion.
- **Skill composition** — tooling that lets an agent see and load a whole skill tree, not a sampled slice.
- **Deterministic tooling for cost control** — voice and transcription pipelines where cost per minute and token budget are known before the first request.
- **Production full-stack** — Next.js / NestJS / Postgres services with static exports and real deploys.

## Selected work

| Repo | What it is |
|---|---|
| [opencode-agent-trees](https://github.com/JordanTreDaniel/opencode-agent-trees) | OpenCode V2 plugin. 9 tools for agent family-tree navigation, durable per-session journals, and handoff injection. 103 tests, 433 assertions, green at `b87b725`. |
| [opencode-recursive-skills](https://github.com/JordanTreDaniel/opencode-recursive-skills) | OpenCode plugin that replaces the core 10-file skill sample with a full recursive listing, so an agent sees a 22-file skill as 22 files instead of 10. |
| [live-voice](https://github.com/JordanTreDaniel/live-voice) | Browser voice client that delegates real work to a live OpenCode session over WebRTC. One Node file, no build step. |
| [jordanchristley-site](https://github.com/JordanTreDaniel/jordanchristley-site) | Personal and consulting site. Next.js 16 App Router, Tailwind 4, static export, 18 routes. |

## Stack

TypeScript · Python · Next.js · NestJS · PostgreSQL · Cloudflare · GCP · AWS · Docker · OpenCode · MCP

## Contact

- christleyjordan@gmail.com
- 832-324-9066
- [jordanchristley.com](https://jordanchristley.com)
