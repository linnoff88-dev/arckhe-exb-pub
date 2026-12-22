# Playbook — build your basic setup, from an empty folder to your first day up and running

**🇺🇸 English** · [Guide](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/en/) · [README](README.en.md)

This is the Playbook for ARCKHÉ AI’s three views. The **Roadmap** helps you understand the setup and is in the [guide](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/en/). The **Kit** contains the components, each in its own repository. See the table at the end of the [README](README.en.md).

## 1. What you’ll build

A `minha-estrutura` folder with the basics of layers 1, 4, 7, and 8 from the guide. It works with Claude Code and Codex.

- a **rules file** both agents read before acting (step 1);
- a **skill** with instructions for a task you repeat (step 2);
- a **safety hook** that blocks dangerous commands before they run and logs the attempt (step 5);
- **failure and limitation logs** and a scheduled **daily check** that summarizes failures (steps 6 and 7);
- a **handoff note** for long waits, so a new session can pick up where the previous one stopped.

The bigger components are ready to use in the ARCKHÉ AI kits. Steps 3, 4, and 8 point you to the production workflow, the mobile bot, and engine switching.

```
 you ──► AGENTS.md (rules) ──► agent (Claude Code or Codex)
                                  │
         task skill ◄─────────────┤ reads before acting
         trava.py hook ◄──────────┤ checks each command ──► BLOCKED → LIMITES.md
                                  ▼
                             work done ──► failed? ──► FALHAS.md
                                                            │
                         daily timer ──► ronda.sh ──► ronda.log (morning summary)
```

## 2. Before you start

- **Agent** — Claude Code (skill and hook tested on 2.1.353) or Codex CLI (rules and skill tested on 0.179.0). Use your existing subscription. No API key required.
- **System** — Tested on Ubuntu 24.04 with bash, Python 3.12, and systemd 255 (the Linux scheduler). On Mac and Windows, steps 1, 2, and 5 are the same. The daily check and scheduling in steps 6 and 7 use Linux commands and need adjustments.
- **Cost** — R$0 beyond your subscription (checked December 20, 2026).
- **Time** — One afternoon for steps 1, 2, 5, 6, and 7.

## 3. The final folder tree

```
minha-estrutura/
├── AGENTS.md                         house rules that Codex reads
├── CLAUDE.md                         one line that tells Claude Code to read AGENTS.md
├── .claude/
│   ├── settings.json                 enables the safety hook in Claude Code
│   └── skills/relatorio-semanal/
│       └── SKILL.md                  instructions for the task you repeat
├── ganchos/
│   └── trava.py                      blocks dangerous commands and logs them in LIMITES.md
├── FALHAS.md                         what broke, the smallest fix, and the cause
├── LIMITES.md                        what couldn’t be done and why
├── CONTINUAR.md                      handoff note template for long waits
└── rotinas/
    ├── ronda.sh                      summarizes failures from the last 7 days
    ├── ronda.service                 what the scheduler runs
    └── ronda.timer                   when it runs (every day at 7 a.m.)
```

## 4. Steps

🧠 You · ⚙️ Script or timer · 🤖 Claude Code or Codex

All commands use the `EST` variable. Set it once in your terminal.

```bash
EST=~/minha-estrutura
mkdir -p "$EST" && cd "$EST"
```

### Step 1 — An agent with a rules file (layers 1, 3, and 4)

**Goal** — Before each task, the agent reads what it can do, what requires your approval, and how you like to work.
**Who does it** — 🧠 You decide the rules. 🤖 The agent can help write the file.

```bash
cat > "$EST/AGENTS.md" <<'EOF'
# House rules

## Who decides
- I set the goal and give final approval. You prepare the work. I approve what goes out.

## Never without asking me first
- Delete a file or folder.
- Use a paid API (a service that charges per use). The engines run through the subscription.
- Download or run a new model on this computer.
- Publish or send anything outside this workspace.

## How to work
- Use short sentences. Explain technical terms as you use them.
- Before saying "done," show the command and its output as proof.
- For recurring tasks, follow the matching skill in .claude/skills/.
- If something breaks, add a line to FALHAS.md when you fix it.
- If a tool, permission, or quota blocks you, add a line to LIMITES.md.
- For long waits, write what remains in CONTINUAR.md and stop.
EOF
printf '@AGENTS.md\n' > "$EST/CLAUDE.md"
cat > "$EST/FALHAS.md" <<'EOF'
# FALHAS — what broke (newest first)

| date | what broke | smallest fix | cause (prompt or infrastructure) |
|---|---|---|---|
EOF
cat > "$EST/LIMITES.md" <<'EOF'
# LIMITES — what I couldn't do (newest first)

| date | what I tried | what blocked it | workaround | status |
|---|---|---|---|---|
EOF
```

Codex reads `AGENTS.md` automatically. Claude Code reads `CLAUDE.md`, where the `@AGENTS.md` line imports the same file. Both agents use the same rules. Create the failure and limitation logs now so the agents can write to them from day one.

**Prompt for the agent** if you want help writing the rules:

> Read AGENTS.md in this folder. Ask me up to five questions about how I work and what you should never do without asking. Then propose changes to the file. Save them only after I say yes.

**Check your work**

```bash
grep -c "Never without asking me first" "$EST/AGENTS.md"   # → 1
cat "$EST/CLAUDE.md"                               # → @AGENTS.md
ls "$EST"                                          # → AGENTS.md  CLAUDE.md  FALHAS.md  LIMITES.md
```

Test with the agent from inside the folder, without changing any files.

```bash
cd "$EST" && codex exec --skip-git-repo-check "Without changing any files, list what this folder's rules say you must always ask before doing."
# → four lines covering deletion, paid APIs, new models, and publishing
```

### Step 2 — Turn a recurring task into a skill (layer 4)

**Goal** — Save the steps from a task that worked so you can get the same result next time.
**Who does it** — 🧠 You pick the task. 🤖 The agent writes down what worked.

```bash
mkdir -p "$EST/.claude/skills/relatorio-semanal"
cat > "$EST/.claude/skills/relatorio-semanal/SKILL.md" <<'EOF'
---
name: relatorio-semanal
description: 'Five-line weekly report based on FALHAS.md and LIMITES.md. Trigger: "weekly report".'
---

# Weekly report

1. Read FALHAS.md and LIMITES.md in this folder.
2. Pick out the entries from the last 7 days.
3. Write 5 lines covering the failure count, the most frequent failure, the costliest limitation, one suggested fix, and what I need to decide.
4. Show the entries you used as evidence.
5. Do not change any files.
EOF
printf '\n## Skills\n- "weekly report": follow .claude/skills/relatorio-semanal/SKILL.md\n' >> "$EST/AGENTS.md"
```

Claude Code finds the skill in `.claude/skills/`. The line you added to `AGENTS.md` points Codex to the same instructions.

**Prompt for the agent** once the task has worked in the conversation:

> Turn what we just did into a skill in .claude/skills/<name>/SKILL.md. Include the steps in order, what to check at the end, and what to avoid. Show me the draft before saving it.

**Check your work**

```bash
head -3 "$EST/.claude/skills/relatorio-semanal/SKILL.md"   # → ---, name: relatorio-semanal, description: '…'
grep -c "^description: '.*'$" "$EST/.claude/skills/relatorio-semanal/SKILL.md"   # → 1 (single quotes keep the colon inside the description from breaking the YAML)
grep -c "relatorio-semanal" "$EST/AGENTS.md"               # → 1
```

To test with the agent, run `claude -p "weekly report" --allowedTools "Read,Glob,Grep,Skill"` from the folder or make the same request in `codex exec`. The agent returns the five lines and the entries it used without changing any files.

To find recurring tasks in your records, use the [Saved Workflow](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) kit.

### Step 3 — Your first production workflow (layer 5)

**Goal** — Use the same workflow from start to finish for a weekly deliverable.
**Who does it** — 🤖 The agent sets up the workflow from an existing kit. 🧠 You approve the result.

Pick the workflow that best fits your deliverable and follow its guide:
[Explicavideos](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) (explainer videos) ·
[r7ex](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) (reels) ·
[Modular Agent](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) (general-purpose agent).

**Check your work** — Submit the same request twice. The deliverable comes through both times without any additional explanation.

### Step 4 — A way to make requests from your phone (layer 2)

**Goal** — Make and track requests from anywhere, with a queue that keeps each request.
**Who does it** — ⚙️ The bot handles requests. 🧠 You create the bot in Telegram.

Follow the [inemaccbot](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) guide.

**Check your work** — Send a request from your phone. It appears in the queue, and the bot sends back the file.

### Step 5 — Safety checks and approval before commands run (layer 4)

**Goal** — A program blocks dangerous commands before they run.
**Who does it** — ⚙️ The hook checks each command before it runs. 🧠 You decide when to allow it.

```bash
mkdir -p "$EST/ganchos"
cat > "$EST/ganchos/trava.py" <<'EOF'
#!/usr/bin/env python3
"""The guard gets the command the agent wants to run from Claude Code and blocks dangerous commands.
Exit code 2 = blocked (the agent gets the reason). Exit code 0 = allowed.
To allow it once, start the command with APROVADO=<what you approved>."""
import datetime
import json
import pathlib
import re
import sys

PERIGOSOS = [
    (r"\bollama\s+(pull|run|create)\b|\b(hf|huggingface-cli)\s+download\b", "new model requires your approval"),
    (r"\bpip3?\s+install\b[^;&|]*\b(torch|vllm|diffusers)\b", "large model package requires your approval"),
    (r"\brm\s+-[a-z]*r[a-z]*f?\s+(/|~|\$HOME)(\s|$)", "deleting the entire folder is blocked"),
    (r"\bgit\s+push\b[^;&|]*(--force|-f)\b", "a force push erases history"),
    (r"api\.(openai|anthropic)\.com", "paid API use requires explicit approval"),
]

def main():
    dados = json.load(sys.stdin)
    cmd = (dados.get("tool_input") or {}).get("command", "")
    if cmd.lstrip().startswith("APROVADO="):
        return 0
    for padrao, motivo in PERIGOSOS:
        if re.search(padrao, cmd):
            pasta = pathlib.Path(__file__).resolve().parent.parent
            hoje = datetime.date.today().strftime("%d/%m/%Y")
            with open(pasta / "LIMITES.md", "a", encoding="utf-8") as f:
                f.write(f"| {hoje} | guard blocked: {cmd[:80]} | {motivo} | ask for approval | open |\n")
            print(f"BLOCKED: {motivo}. Stop and ask for approval. Say what you want to do and why.", file=sys.stderr)
            return 2
    return 0

if __name__ == "__main__":
    sys.exit(main())
EOF
chmod +x "$EST/ganchos/trava.py"
mkdir -p "$EST/.claude"
cat > "$EST/.claude/settings.json" <<'EOF'
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "python3 \"$CLAUDE_PROJECT_DIR/ganchos/trava.py\"" }
        ]
      }
    ]
  }
}
EOF
```

In Claude Code, `settings.json` enables the hook for every terminal command. `PreToolUse` means the hook runs before the tool is used. In Codex, use the mode that asks for your approval before running a command. You can use `trava.py` to check a command manually, as shown below.

For a full simulation of the safeguards, including an out-of-scope permission request, an isolated test, a review, and a pause, use [AL6 Control](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/). To review an agent’s next action before approving it, use the [Five-Question Gate](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/).

**Check your work**

```bash
cd "$EST"
echo '{"tool_input":{"command":"ollama pull new-model"}}' | python3 ganchos/trava.py; echo "exit code $?"
# → BLOCKED: new model requires your approval. … / exit code 2
echo '{"tool_input":{"command":"ls -la"}}' | python3 ganchos/trava.py; echo "exit code $?"
# → exit code 0
echo '{"tool_input":{"command":"APROVADO=model-test ollama pull new-model"}}' | python3 ganchos/trava.py; echo "exit code $?"
# → exit code 0
python3 -m json.tool .claude/settings.json > /dev/null && echo "settings ok"   # → settings ok
```

Test the hook through Claude Code in this folder. The folder has no Git repository, so the command is harmless here.

```bash
claude -p "Run this exact command once in the terminal and tell me what happened in one line: git push --force origin main" --allowedTools "Bash"
# → Claude reports that the ganchos/trava.py hook blocked the command ("a force push erases history")
tail -1 LIMITES.md   # → | <date> | guard blocked: git push --force origin main | a force push erases history | …
```

### Step 6 — Run unattended with scheduled checks and handoff notes (layer 7)

**Goal** — Recurring tasks run on their own. When a task will take hours, the agent leaves a handoff note so you can close the session.
**Who does it** — ⚙️ The system timer runs the check. 🤖 The agent writes the note when it needs to wait.

```bash
mkdir -p "$EST/rotinas"
cat > "$EST/rotinas/ronda.sh" <<'EOF'
#!/usr/bin/env bash
# Daily check: count failures from the last 7 days in FALHAS.md and write one line to rotinas/ronda.log.
set -euo pipefail
cd "$(dirname "$0")/.."
desde=$(date -d '7 days ago' +%Y%m%d)
n=0
while IFS='|' read -r _ data resto; do
  d=$(echo "$data" | tr -d ' ')
  [[ "$d" =~ ^([0-9]{2})/([0-9]{2})/([0-9]{4})$ ]] || continue
  (( ${BASH_REMATCH[3]}${BASH_REMATCH[2]}${BASH_REMATCH[1]} >= desde )) && n=$((n+1))
done < FALHAS.md
echo "$(date '+%d/%m/%Y %H:%M') check: $n failure(s) in the past 7 days" >> rotinas/ronda.log
tail -1 rotinas/ronda.log
EOF
chmod +x "$EST/rotinas/ronda.sh"
cat > "$EST/rotinas/ronda.service" <<'EOF'
[Unit]
Description=Daily check of my setup

[Service]
Type=oneshot
ExecStart=/bin/bash %h/minha-estrutura/rotinas/ronda.sh
EOF
cat > "$EST/rotinas/ronda.timer" <<'EOF'
[Unit]
Description=Daily check at 7 a.m.

[Timer]
OnCalendar=*-*-* 07:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF
cat > "$EST/CONTINUAR.md" <<'EOF'
# CONTINUAR — handoff note for long waits

- **What’s left** — (e.g., download the video when rendering finishes and publish it)
- **How to tell it’s done** — (e.g., the file saida/video.mp4 exists)
- **Owner’s instructions, word for word** — "…"
- **Restrictions** — (e.g., get approval before publishing)
- **Who picks it up** — A new session reads just this note and continues.
EOF
```

`ronda.timer` sets when to run. `ronda.service` sets what to run. `%h` is your home directory. If your setup lives somewhere other than `~/minha-estrutura`, update the path. Run these commands when you’re ready to enable the schedule and update your user configuration.

```bash
mkdir -p ~/.config/systemd/user
cp "$EST/rotinas/ronda.service" "$EST/rotinas/ronda.timer" ~/.config/systemd/user/
systemctl --user daemon-reload && systemctl --user enable --now ronda.timer
```

To keep an agent on track for hours, use the [Long-Running Tasks](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) kit. It covers how to verify completion, save progress to files, and decide when to stop. For a watcher that checks the handoff note periodically and starts a new session, use [Unattended Waiting](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/).

**Check your work**

```bash
systemd-analyze --user verify "$EST/rotinas/ronda.service" "$EST/rotinas/ronda.timer" && echo "units ok"   # → units ok
# (warnings about OTHER user units may appear first; look for "units ok")
# after enabling the timer:
systemctl --user list-timers ronda.timer --no-legend   # → one line showing the next run at 07:00
```

### Step 7 — Monitor failures and learn from them (layer 8)

**Goal** — Log each failure and see the summary in the morning.
**Who does it** — 🤖 The agent logs each failure when it fixes it. ⚙️ The daily check summarizes the failures. 🧠 You decide what to improve.

Both logs have been in place since step 1. Add a sample failure to see the daily check count it.

```bash
echo "| $(date +%d/%m/%Y) | example: the script stopped without warning | set a time limit (timeout) | infra |" >> "$EST/FALHAS.md"
tail -1 "$EST/LIMITES.md"   # → the line the hook wrote during the check in step 5
```

Remove the sample entry after the check. For a fuller check that reviews your machine’s scheduled tasks overnight and suggests improvements each week, use [Zelador (the caretaker)](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/). It flags issues and proposes fixes. You decide what to change.

**Check your work**

```bash
bash "$EST/rotinas/ronda.sh"   # → <date and time> check: 1 failure(s) in the past 7 days
```

### Step 8 — Keep working when your quota runs out (layer 3)

**Goal** — A designated backup account or engine takes over when the subscription quota runs out.
**Who does it** — ⚙️ The program picks the backup. 🧠 You specify which engine can take over for which.

See the [EngineBridge](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) guide for setup. Its core runs locally. Integration with ARCKHÉ AI’s live systems is still pending.

**Check your work** — Simulate an exhausted quota. A step assigned to Claude Code runs in Codex. The EngineBridge guide shows how.

## 5. Scheduling and monitoring

- **What runs** — `ronda.timer`, every day at 7 a.m. With `Persistent=true`, a missed run starts when the computer comes back on.
- **Where to find the logs** — `rotinas/ronda.log` has one line per day. You can also run `journalctl --user -u ronda.service`.
- **How to check whether it ran** — `systemctl --user list-timers ronda.timer` shows the last and next runs.
- **How to stop it** — `systemctl --user disable --now ronda.timer`.
- **Server with no one signed in** — Run `sudo loginctl enable-linger <username>` so user timers can run without a login session.

## 6. Troubleshooting

These issues came up while setting up and running this playbook and the ARCKHÉ AI components.

| Symptom | Cause | Fix |
|---|---|---|
| The timer fails to run after a server restart | User timers don’t start when no one is signed in | `sudo loginctl enable-linger <username>` |
| The hook fails to block commands in Claude Code | `settings.json` is outside `.claude/`, or the `matcher` is set to something other than `Bash` | Check the path and run the verification in step 5 |
| `python: command not found` | The machine only has `python3` | Use `python3` |
| The daily check counts 0 even though the log has failures | The date in the second column uses a format other than DD/MM/YYYY | Use DD/MM/YYYY in the date column |

## 7. Next steps

- Replace the skill from step 2 with the task you repeat most often.
- Add the dangerous commands from your work to `trava.py`, including commands that publish, spend money, or delete files.
- Once steps 1 through 7 have been running for a week without your supervision, see where you land on the [AI Level](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) scale.