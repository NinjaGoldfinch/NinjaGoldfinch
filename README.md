## Heya!

I'm a programmer from Dunedin, New Zealand. Most of what I build is League of Legends tooling in Rust, plus the self-hosted infrastructure that keeps it running.

**Live:** [ninjagoldfinch.lol](https://ninjagoldfinch.lol) (League of Legends stats) · **Site:** [ninjagoldfinch.nz](https://ninjagoldfinch.nz)

---

### League of Legends

| Project | What it is | Built with |
| --- | --- | --- |
| [ninjagoldfinch-lol](https://github.com/NinjaGoldfinch/ninjagoldfinch-lol) | The source for [ninjagoldfinch.lol](https://ninjagoldfinch.lol), a server-rendered stats site with player lookups and champion win rates. | SvelteKit |
| [riot-proxy](https://github.com/NinjaGoldfinch/riot-proxy) | A single static binary in front of the Riot Games API. Keeps the Riot key off clients, stays inside rate limits, caches, archives matches, crawls the ranked ladder and serves champion analytics. All state lives in one SQLite file. | Rust, SQLite |
| [kage-recorder](https://github.com/NinjaGoldfinch/kage-recorder) | The recorder of Kage, and the successor to ninja-recorder: a Windows app that records games automatically, tags the timeline with in-game events, and has a review player built for improving rather than editing. In development; no release yet. | Rust, Tauri, Svelte 5 |

### Design

| Project | What it is | Built with |
| --- | --- | --- |
| [ninja-design](https://github.com/NinjaGoldfinch/ninja-design) | The design tokens and written design rules for ninjagoldfinch.lol and kage-recorder: one source for colours, type and spacing, installed as a small package. | Design tokens, CSS, Tailwind 4 |

### Infrastructure

| Project | What it is | Built with |
| --- | --- | --- |
| [ninja-monitor](https://github.com/NinjaGoldfinch/ninja-monitor) | A tiny daemon that watches one Linux VPS: CPU, memory and disk for the host and each systemd service, served as JSON, with Discord alerts. About 2 MiB on disk and in memory. | Rust |
| [ninja-actions](https://github.com/NinjaGoldfinch/ninja-actions) | The shared CI/CD pieces for riot-proxy, ninja-monitor and ninjagoldfinch-lol: test reporting, release deploys, health checks and automatic rollback. | GitHub Actions, Shell |
| [claude-code-lxc](https://github.com/NinjaGoldfinch/claude-code-lxc) | One script that turns a Proxmox VE host into a Debian LXC container running Claude Code in Remote Control server mode. | Shell |
| [ninja-proxmox](https://github.com/NinjaGoldfinch/ninja-proxmox) | A self-hosted control plane for a Proxmox VE cluster: a safe HTTP API and operator web UI over the Proxmox API. Currently in planning. | Design docs |

### Minecraft

| Project | What it is | Built with |
| --- | --- | --- |
| [ninja-minecraft](https://github.com/NinjaGoldfinch/ninja-minecraft) | A small server plugin: TPS and MSPT in the tab list, a stats scoreboard, per-player `/subscribe` toggles and sleep messages. | Paper |

### Archive

- [riot-proxy-deprecated](https://github.com/NinjaGoldfinch/riot-proxy-deprecated): riot-proxy v1 (Fastify, Redis, Postgres, BullMQ), replaced by the Rust rewrite.
- [ninja-recorder](https://github.com/NinjaGoldfinch/ninja-recorder): the recorder kage-recorder was seeded from. Its releases stay available under GPL-2.0.
- [ninja-recorder-v2-plan](https://github.com/NinjaGoldfinch/ninja-recorder-v2-plan): the design documents, decision log and measurements behind ninja-recorder v2.
- [ninja-recorder-deprecated](https://github.com/NinjaGoldfinch/ninja-recorder-deprecated): the original ninja-recorder repository, kept for history.
- [libobs-recorder](https://github.com/NinjaGoldfinch/libobs-recorder): my fork of the capture library ninja-recorder v1 used.

---

### Get in touch

- Email: [contact@ninjagoldfinch.nz](mailto:contact@ninjagoldfinch.nz)
- Website: [ninjagoldfinch.nz](https://ninjagoldfinch.nz)
- Discord: [message me](https://discordapp.com/users/408429879852400651)
