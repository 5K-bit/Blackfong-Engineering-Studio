<div align="center">

<img src="assets/studio-banner.svg" alt="Blackfong Engineering Studio — Local-first tools. Evidence included." width="1200">

**Local-first tools. Evidence included.**

[Portfolio](https://5dossier.netlify.app) · [O.B.E.O.S.](https://github.com/5K-bit/O.B.E.O.S) · [Tools](#engineering-tools) · [How I build](#how-i-build)

</div>

---

I'm **Louis Boddie (5K)**, and Blackfong Engineering Studio is where I build software that runs on your own machine. No account, no server, no telemetry. Each engineering tool ships with a demonstration recorded from a real run, its tests, and a plain list of what it can't do.

## The system

**[O.B.E.O.S.](https://github.com/5K-bit/O.B.E.O.S)** is the studio's centre: an offline-first intelligence environment with one governing spine (Blackfong), one shared memory system, the D.A.I.S.E. assistant and the native Blackfong Workspace shell. Stage: release candidate, gated.

## Engineering tools

Small, single-purpose tools from the OBEOS projects. Each works on its own. All are pre-release.

**Security and investigation**

| Tool | What it does |
|---|---|
| [Casefile](https://github.com/5K-bit/Casefile) | Turns Nmap scans and logs into an investigation: findings tied to the exact evidence, with the unknowns written down |
| [PacketStory](https://github.com/5K-bit/PacketStory) | Reads a pcap or pcapng capture and tells what happened in plain sentences, each citing its packets |
| [Copycat](https://github.com/5K-bit/Copycat) | Docker-based Kali Linux sandbox with 40 guided labs, 12 auto-graded, and a troubleshooting mode |

**Operations and recovery**

| Tool | What it does |
|---|---|
| [Blackbox](https://github.com/5K-bit/blackbox) | Flight recorder for one machine: config changes, service failures and resource spikes on one timeline, with incident reports |
| [RestorePoint](https://github.com/5K-bit/RestorePoint) | Deduplicated, hash-verified folder snapshots with restore drills |
| [Dockyard](https://github.com/5K-bit/Dockyard) | Packs a Docker Compose app and its images into one verified file and installs it with no internet |

**Engineering assurance**

| Tool | What it does |
|---|---|
| [ProofBoard](https://github.com/5K-bit/ProofBoard) | Ties claims about a project to sealed evidence, and flags when that evidence changes or goes stale |
| [BenchForge](https://github.com/5K-bit/BenchForge) | Benchmarks commands, Python functions and local Ollama models, with significance tests to separate regressions from noise |

**Apps**

| Tool | What it does |
|---|---|
| [ShiftLedger](https://github.com/5K-bit/ShiftLedger) | Offline shift and pay ledger with weekly overtime, in the browser. [Live demo](https://5k-bit.github.io/ShiftLedger/) |

## More builds

| Build | What it does |
|---|---|
| [Night-watch-OS](https://github.com/5K-bit/Night-watch-OS) | Local-first Linux dashboard for shift logging, task tracking, focus mode and system status |
| [QuietDrop](https://github.com/5K-bit/QuietDrop) | Local-first file intake: watches folders, then lets you review, tag, rename and archive what lands there |
| [Blackfong-Installer](https://github.com/5K-bit/Blackfong-Installer) | Installer and deployment path for Blackfong and O.B.E.O.S. systems |

## How I build

- **Local first.** The Python tools have no runtime dependencies and make no network calls unless you configure one.
- **Evidence over claims.** Demonstrations come from real runs on synthetic lab data, and the transcripts are checked into each repo.
- **Limits up front.** Every tool README has a Limitations section next to its quick start.
- **CI on every tool.** Tests run on every push to main and every pull request; the badges on each README show the current state.

Stack: Python, TypeScript, Docker, Kali Linux, SQLite, GitHub Actions.

## Also in the studio

EarthGlass (geospatial visualization) and Sentinel (a local-first security lab) are in private development. Write-ups are on my [portfolio](https://5dossier.netlify.app).

## Open to work

I'm looking for IT support, desktop support, security systems support and junior software engineer roles in the NYC area.
