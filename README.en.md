# ARCKHÉ AI Setup — inside the AI system that works every day

[![ARCKHÉ AI Setup: a look inside](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

This presentation walks through the AI setup ARCKHÉ AI uses every day. It covers nine layers, from the person making decisions down to the machine. It traces a request from phone to publication and explains the eight rules that keep the system running and the levels of autonomy from AL3 to AL6. It’s for anyone who uses Claude Code or Codex, or wants to get started and build their own agent setup. It gives you eight steps in order, each with a public guide. You can read it on its own. To build the setup, all you need is the agent included in your subscription.

**Prompt to paste into your AI (Claude Code or Codex)**

> Read the guide at https://linnoff88-dev.github.io/arckhe-exb-pub/guia/en/ and the repository at https://github.com/linnoff88-dev/arckhe-exb-pub (README.en.md and PLAYBOOK.en.md). Ask me up to five questions about how I use AI today. Then tell me which level I’m at (AL1 to AL6), recommend one of the eight steps to start with, and open the guide for that step. Wait for my approval before installing or changing anything.

## 📖 User guide

Full guide (landing page, overview, and build steps) **https://linnoff88-dev.github.io/arckhe-exb-pub/guia/en/**

## The three views

| View | Where | What it covers |
|---|---|---|
| **Roadmap** (understand the setup) | [the guide](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/en/) | layers, the path of a request, rules, autonomy levels, and the eight steps |
| **Playbook** (build from scratch) | [PLAYBOOK.en.md](PLAYBOOK.en.md) | from an empty folder to a minimal setup with rules, a skill, a guardrail, logs, and a scheduled check |
| **Kit** (ready-to-use components) | the table below | each component has its own repository and guide |

### The components and their public guides

| Step | Component | Layer | Guide |
|---|---|---|---|
| 1 | Modular Agent | Engines, Rules | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 2 | Saved Workflows (skills) | Rules and Knowledge | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 3 | Explicavideos · r7ex · rtex | Production Pipelines | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 4 | inemaccbot · Jarvis (openpcbotv3) | Channels | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 5 | AL6 Controls · Five-Question Gate | Rules and Knowledge | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 6 | Long-Running Tasks · Unattended Waiting (Vigia) | Continuous Operation | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 7 | Zelador (flags issues and suggests fixes for you to approve) | Memory and Learning | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 8 | EngineBridge (core ready, system integrations pending) | Engines | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| — | ARCKHÉ AI Design · yt-pubx | Rules · Publishing | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| before and after | AI Level · AL6 Overview | measure your autonomy level | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |

**Applied to business:** the same framework in seven businesses, with retail tested end to end: [ARCKHÉ AI framework for business](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/en/).

**Where can I download it?** Each component lives in its own repository. This repository, https://github.com/linnoff88-dev/arckhe-exb-pub, contains the guide and the playbook.

---

## Technical setup

The guide is a static page and opens directly in a browser.

- **View the guide on your computer.** Open `guia/index.html` in your browser, or run `python3 -m http.server` from the repository root and go to `http://localhost:8000/guia/`.
- **Build your own minimal setup.** Follow the [PLAYBOOK.en.md](PLAYBOOK.en.md). Tested on December 20, 2026, with Ubuntu 24.04, Python 3.12, systemd 255, Claude Code 2.1.353, and Codex CLI 0.179.0. In Claude Code, the guardrail hook blocked `git push --force` and logged the attempt in `LIMITES.md`.

### Files

| File | Purpose |
|---|---|
| `guia/index.html`, `guia/en/`, `guia/es/` | the guide in Portuguese, English, and Spanish (one static page per language) |
| `guia/assets/` | banners (one per language), the hero photo, and photos for the profiles and questions |
| `capa/capa.png` | cover image for the portal catalog |
| `PLAYBOOK.md` | how to build the minimal setup, from an empty folder to the first day of operation |
| `README.md`, `README.en.md`, `README.es.md` | this document in all three languages |

### How the guide’s numbers were counted (December 20, 2026)

The figures in the “Measured” section come from ARCKHÉ AI’s own setup. To reproduce the counts, use the same machine.

| Figure | Command |
|---|---|
| 1,385 projects in the index | `sed -n 3p ~/projetos/wifi/projetos.md` (the daily index header shows the total) |
| 515 with public guide links | `grep -c 'github.io/.*/guia' ~/projetos/wifi/projetos.md` (counts lines with guide links without checking whether the guides are live) |
| 119 scheduled routines | `systemctl --user list-timers --all --no-legend \| wc -l` |
| 73 active skills + 83 in reserve | `ls -d ~/.claude/skills/*/ \| wc -l` and `ls -d ~/projetos/skills-reserva/.claude/skills/*/ \| wc -l` |
| 208 videos in 30 days (198 public, 10 scheduled) across 16 channels | filter lines in `~/.local/share/yt-pubx/historico.jsonl` by `data` from November 20 to December 20, 2026, tally by `privacy.privacyStatus`, and count distinct `canal` values |
| 11% → 61% in 90 days | sample measurement from the [AI Level](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) kit (November 2026) |

## The process from start to finish

Here’s how the guide is made and updated. 🧠 Session with Nei · ⚙️ Script · 🤖 Agent (`claude -p` or a subagent).

| # | Step | Command | Who |
|---|---|---|---|
| 1 | Write down the request, promise, audience, and constraints | `~/projetos/output/exb-pub-guia/FOCO.md` | 🧠 |
| 2 | Recount the numbers | the commands in the table above | ⚙️ |
| 3 | Generate the cover, banners (PT/EN/ES), and photos using the Codex subscription | `gerar-capa.cjs --gerador auto`, `gerar-banner.sh`, `gerar-foto.sh` (`projetos-landing-guia` skill) | ⚙️ |
| 4 | Write the main text in Portuguese | `~/projetos/output/exb-pub-guia/corpo.pt.html` | 🤖 + 🧠 |
| 5 | Assemble and translate | `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py exb-pub --monta` and `--idiomas` (translation by `arckhe-traduz`) | ⚙️ |
| 6 | Check against the standard | run `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/exb-pub` until it reports “PRONTO” and take screenshots at 1366 and 420 px | ⚙️ |
| 7 | Review independently | use a fresh agent that had no part in writing the page | 🤖 |
| 8 | Publish | commit + push, then GitHub Pages serves `https://linnoff88-dev.github.io/arckhe-exb-pub/guia/en/` | 🧠 |

## License

MIT.