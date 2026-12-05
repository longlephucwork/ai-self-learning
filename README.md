# ai-self-learning

Makes Claude Code learn from your own work. It notices tasks you keep repeating and drafts a reusable **script**, **MCP tool** or **skill** for each one. Nothing is installed until you approve it.

## Install

Needs **Python 3.10+**, **git** and **Claude Code**.

```bash
# Linux / macOS / WSL
curl -fsSL https://raw.githubusercontent.com/longlephucwork/ai-self-learning/main/install.sh | bash
```
```powershell
# Windows (PowerShell); or double-click install.bat in a clone
irm https://raw.githubusercontent.com/longlephucwork/ai-self-learning/main/install.ps1 | iex
```

The installer clones the repo to `~/ai-self-learning`, checks your machine, shows what it will set up and asks once: `Install? [Y/n]`. (Use `--custom` to choose each part.) Per-OS notes (including Docker, and Ubuntu 24.04's sandbox setting) are in [docs/testing-installs.md](docs/testing-installs.md).

**Set the budget and schedule while installing.** Options go to `install.py`. With `curl | bash`, put them after `bash -s --`:

```bash
# Linux / macOS / WSL
curl -fsSL https://raw.githubusercontent.com/longlephucwork/ai-self-learning/main/install.sh | bash -s -- --budget 10 --every 12h --after-sessions 2 --learn-after 2
```

`irm … | iex` can't pass options, so on Windows run the script as a script block instead:

```powershell
# Windows (PowerShell)
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/longlephucwork/ai-self-learning/main/install.ps1))) --budget 10 --every 12h --after-sessions 2 --learn-after 2
```

From a clone, run `python3 install.py --budget 10 --every 12h` (or `install.ps1` with the same options). What the options mean is under [Budget and schedule](#budget-and-schedule). A bad value is rejected before anything changes, and re-running the installer without them keeps what you set before. To change them later, use `refine.py auto-config`.

## Use

Use Claude Code as usual. The loop:

1. **You repeat a task.** Claude notices it's one you've asked for before, does it, then offers to make it reusable.
2. **You say yes.** A task that needs judgment becomes a skill, which Claude builds with you using skill-creator. A mechanical task becomes a tested script or tool.
3. **You approve.** Claude shows what it made and installs it only on your yes. From then on, Claude Code uses it.
4. **It improves.** When you have to correct a skill's results, the harness writes an update brief, and Claude offers to update the skill the same way. When Claude does a learned task without using its skill (its description doesn't match how you ask), the brief fixes the description, using your real requests as test cases.

If you decline, a background run (every few hours, within $5/month) still learns tasks you repeat 3+ times.

**Memory like a brain's.** Each task you repeat builds a path that strengthens with practice and fades without it. Practice spread over days lasts longer than the same practice crammed into one afternoon. A task you stop doing before it's learned is forgotten, and its sessions are cleaned up. A learned item stays strong as long as it's used. `refine.py memory` shows every path. It also rates how sessions went. Claude mentions what's ready at the start of your next session. When it can't tell whether a repeated task went well, Claude asks you instead of guessing.

**Learn right away:** say **"learn this"** in any session. Claude asks before installing anything.

**Long sessions count job by job:** when one session does several separate jobs (update the repo, merge a PR, release), the background run splits it into one part per job, and each job counts toward learning on its own.

**Learn just one part:** in a long session (update the repo, merge a PR, then release), say **"learn the release part"**. Claude picks out the requests that make up that part, and only that part is learned.

**Skills are built with [skill-creator](https://github.com/anthropics/skills).** The harness never writes a skill itself. When a task needs judgment, it prepares a brief from your sessions: what you asked, what you accepted, your corrections, and ready-made test cases. Claude then offers to build the skill with skill-creator, together with you. Scripts and tools are drafted and tested by the harness. The installer adds skill-creator if Claude Code doesn't already have it.

**Claude uses what it learned.** In Claude Code:
- skills load from `~/.claude/skills/`
- tools appear through the MCP server
- installed scripts are listed for Claude at the start of every session, with the exact command to run them

The Claude desktop and web apps don't load these.

**Muscle memory:** a skill you use often and accurately, for a task that's mechanical, gets proposed as a tool (or a script: `refine.py promote <skill> --as script`, or `"promote_as": "script"` in `store/config.json` for the background run). Claude then just calls it instead of reasoning through the task each time. If it starts failing, `refine.py demote` brings the skill back. Tasks that need judgment stay skills.

You can also do it all by hand. Run these from `~/ai-self-learning` (on Windows, use `python` instead of `python3`):

| Command | What it does |
|---|---|
| `python3 review/cli.py proposals` | drafts waiting for you |
| `python3 review/cli.py review <name>` | the evidence, code and checks for one draft |
| `python3 review/cli.py approve <name>` | install it |
| `python3 review/cli.py allowed-hosts --add <host>` | let generated skills' curl/wget/ssh reach that host (besides localhost) |
| `python3 review/cli.py adopt <name>` | check a skill built with skill-creator from a brief, making it a draft |
| `python3 review/cli.py reject <name> --reason "..."` | drop it; that task won't be proposed again |
| `python3 review/cli.py rate last accepted` | rate your last session yourself (`accepted`, `edited` or `redone`); this overrides the automatic rating |
| `python3 refine/refine.py learn` | learn from your last session now (what "learn this" runs) |
| `python3 refine/refine.py learn --list` | number the session's requests |
| `python3 refine/refine.py learn --requests 7-9 --focus "..."` | learn only that part of the session |
| `python3 refine/refine.py report` | what's learned: uses, accuracy, and what's ready to become automatic |
| `python3 refine/refine.py auto-status` | automatic learning on/off, this month's spend, what's waiting |
| `python3 refine/refine.py agents` | subagents grouped from related skills (e.g. a devops expert), and their state |
| `python3 refine/refine.py workflows` | ordered, gated chains mined from how installed skills/scripts/tools are actually used (e.g. implement -> test -> release), and their state |
| `python3 refine/refine.py candidates` | every repeated task: is it a skill candidate, and why or why not |
| `python3 refine/refine.py memory` | every task's memory path: short-term or long-term, strength, fading |
| `python3 refine/refine.py auto-config` | show or change the budget, how often it runs, and how many sessions it waits for (below) |
| `python3 registry/install.py list` | what's installed |
| `python3 registry/install.py uninstall <name>` | remove an installed item |
| `python3 contribute/export.py list` | what's installed and can be exported |
| `python3 contribute/export.py export <names...> --dest DIR` | copy installed skills/agents/scripts/tools into a standalone Claude Code plugin at `DIR` |
| `python3 contribute/export.py export <names...> --dest DIR --remote owner/repo` | same, then push `DIR` to a git remote (GitHub `owner/repo`, or any git URL) so others can install it |
| `python3 contribute/export.py push --dest DIR` | push an already-exported `DIR` to its remote (add `--remote URL` the first time) |

## Updates

What changed in each version: [CHANGELOG.md](CHANGELOG.md).

Once a day the harness checks GitHub for a new release. When there is one, Claude tells you what changed and asks whether to update. Your learned items are kept. You can also update yourself:

```bash
python3 install.py --update      # install the newest release
python3 install.py --rollback    # go back to the previous version
```

## Budget and schedule

Background learning has a monthly budget, runs at most once per cycle, and waits for enough new sessions. Change any of it with `refine/refine.py auto-config`, or just ask Claude ("learn every 12 hours", "raise the budget to $10"):

```bash
python3 refine/refine.py auto-config --budget 10 --every 12h --after-sessions 2 --learn-after 2
```

| Option | Default | What it sets |
|---|---|---|
| `--budget USD` | `5` | monthly budget; background runs stop when it's spent |
| `--every TIME` | `6h` | at most one background run per this long (`90m`, `12h`, `1d`) |
| `--after-sessions N` | `3` | finished sessions needed since the last run |
| `--learn-after N` | `3` | successful repeats before a task is learned (`1`: after one) |
| `--max-drafts N` | `1` | drafts per background run |
| `--keep-days N` | `90` | days before an old one-off session is forgotten |
| `--memory-days N` | `30` | how fast an unpractised task fades from short-term memory (its starting half-life) |

Run it with no options to see the current values. `--reset every` (or `--reset all`) brings back the defaults, and `--on` / `--off` switches background learning. The installer takes `--budget`, `--every`, `--after-sessions` and `--learn-after` too. A larger budget, more drafts or `--learn-after 1` mean more drafting, so more spend.

## Turn it off or remove it

- Stop automatic learning: `python3 refine/refine.py auto-config --off`.
- Uninstall: `python3 install.py --uninstall`. This removes the hooks, the MCP server and the PATH entry, and keeps your data.
- Stop the update check: set `"check": false` under `"update"` in `store/config.json`.
- Status: `python3 install.py --check`.

Your sessions stay on your machine, in `store/`, which only you can read. What the harness learns goes in `learned/`, its own local git repo: each learned item is a commit you can revert, and none of it is ever pushed with the code. If you want to share or reuse what you've learned elsewhere, `contribute/export.py` copies chosen, already-installed skills/agents/scripts/tools (never a draft, and never a skill's session-derived `evals/`) into a separate Claude Code plugin folder. Nothing is pushed unless you ask: add `--remote` (or run `contribute/export.py push`) to send that folder to a git remote of your choice, ready to install with `/plugin marketplace add`.

How it works in detail: [docs/how-it-works.md](docs/how-it-works.md).
