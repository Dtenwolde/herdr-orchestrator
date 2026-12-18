# orchestrator

A live priority board for everything running in [Herdr](https://herdr.dev): every workspace, every
coding agent, their git state and their GitHub PRs, ranked by what needs you next. A pomodoro timer
narrows it to what you are working on, and Herdr's tab bar always shows the next thing that needs you.
A read-only Claude Code session sits next to the board to dig into the details, keep a `TODO.md`,
and write you a briefing every weekday morning.

```
 ● 1 now  ● 2 soon  ● 2 running  ● 3 waiting  ● 1 cleanup
 ○ 1 parked · 9 quiet

── NOW ─────────────────────────────────────────────────── 1 ──
▌fix-null-join                                              12m
▌  #412 ✗ fix/null-join
▌  ↗ https://github.com/acme/widgets/pull/412
▌  ✗ CI failing (2: linux-debug, sanitizer)

── SOON ────────────────────────────────────────────────── 2 ──
▌parser-cleanup                                              3h
▌  #398 ✓ parser-cleanup
▌  ↗ https://github.com/acme/widgets/pull/398
▌  ✎ new feedback from alice (3h ago)

── RUNNING ─────────────────────────────────────────────── 2 ──
▌docs-refresh                                               now
▌  ◐ agent working: Rewrite the install guide
▌    ↳ buildbox docs-refresh                                 2m
```

## What you get

- **The board** (`bin/orch-watch`): a live pane that refreshes on Herdr events within about two seconds,
  ranks every workspace as NOW / SOON / RUNNING / WAITING / CLEANUP / PARKED / QUIET, and shows why.
  It covers agent state (blocked, finished, working), git (dirty, unpushed), PRs (CI with progress,
  new review feedback, changes requested, approved, merged), and review worktrees for other people's
  PRs (re-review after new commits). PR and issue links are clickable.
- **Pomodoro blocks with a focus** (`bin/orch-pomo`, popup on `prefix+u`): start a focus phase on one
  or a few workspaces. While it runs the board shows only those and counts the rest as held,
  notifications about other workspaces wait, and you get one summary when the phase is over. The
  break follows by itself, every fourth one is long, and the end of each is announced.
- **A line in Herdr's tab bar**: the timer, then the next workspace that needs you and how many more
  do (`● 18m parser-cleanup`, `→ fix-null-join: CI failing (2) (+2)`, `✓ nothing waiting, 3 running`).
  During a focus phase it only points at a focus workspace whose agent is waiting for you, so a
  glance while an agent works tells you whether to move or stay. A workspace is followed by its
  bean, id first (`→ fix-null-join [x7q2 Null keys in the join…]: agent done (+2)`): the bean the
  item is about, or else the one the workspace touched last (in progress, or the one it just
  closed), or else its only open bean. The line shortens itself to the room the tab row has (the
  bean's title first, then the reason, then the label; the bean's id stays), so it never pushes
  your clock off the row.
- **GitHub Projects boards** (optional): your items on a board, filtered like one of its views, in a
  compact section per board grouped by status. Code review items are marked ↻ and link to the pull
  request to review, items a workspace handles show on its card, and status moves show up in the
  briefing.
- **Beans** (optional): if you track work in [beans](https://github.com/hmans/beans), your open beans
  get a compact section by project (doing, waiting, ready, blocked). Beans that need a decision from
  you or are critical and ready show on the workspace they belong to, or else lead their project. The
  board refreshes when a bean changes, and the popup can show a bean or file one from any item.
- **Remote machines**: workspaces on saved Herdr SSH machines are included, and a remote checkout of
  the same branch as a local workspace is shown on the local card (for example, experiments running on
  a build box for a paper you are writing locally).
- **Sidebar tokens** in Herdr: `✗ … ✓` for CI, `✎` new feedback, `↻` re-review, `queued` / `merged` / `closed`.
- **Notifications** once per new event: CI failing, new feedback, review requests, CI turning green.
- **A triage popup** (`prefix+t`): jump to a workspace, open its PR, park, snooze or dismiss items.
- **An orchestrator Claude session**, read-only: `/status` briefs you and explains the top items,
  `/focus` starts a block and answers "what now" with one thing, `/briefing` fills in the morning
  briefing. It never touches your other sessions or repositories; it suggests prompts for them instead.
- **`TODO.md`** generated from the board, with a Notes section that is yours and never rewritten, and
  **daily briefings** in `briefings/` (weekdays at 09:00 or when you open the workspace, plus a
  "What moved today" section at 18:00 that also lists the day's focus blocks).

## Requirements

- [Herdr](https://herdr.dev) 0.9.3 or newer, with its Claude Code integration (`herdr integration install claude`)
- Python 3.11 or newer (remote machines only need Python 3.9 for the read-only probe)
- [GitHub CLI](https://cli.github.com) logged in (`gh auth login`); for Projects boards also
  `gh auth refresh -s read:project`
- git; [fzf](https://github.com/junegunn/fzf) for the popups; ssh for remote machines;
  [beans](https://github.com/hmans/beans) if you want your beans on the board
- [Claude Code](https://claude.com/claude-code) for the orchestrator session and briefings (the board
  itself works without it)

macOS and Linux. Nothing needs to be installed on remote machines.

## Install

Run these from a shell pane inside Herdr:

```sh
git clone https://github.com/Dtenwolde/herdr-orchestrator ~/git/orchestrator
cd ~/git/orchestrator
bin/orch-setup                    # checks requirements, creates state/overrides.toml
bin/orch-setup --config --launch  # adds the sidebar tokens, tab bar line and popups to Herdr, opens the workspace
```

`--config` backs up `~/.config/herdr/config.toml`, puts the tab bar line first in `[ui] tab_bar_right`,
appends the sidebar rows and the two popups (`prefix+t` triage, `prefix+u` pomodoro), validates the
result with `herdr config check` and restores the backup if Herdr rejects it. If you already have
your own `[ui.sidebar.spaces]` rows or a key is taken, it prints the snippet for you to add instead.
Running it again only adds what is missing.
`--launch` opens a workspace called `orchestrator` with Claude on the left and the board on the right.

The first time Claude starts in this folder it asks whether you trust it; the folder pre-approves the
read-only commands the orchestrator uses (see `.claude/settings.json`). Then type `/status` there.

To set it up by hand instead: run `bin/orch-watch` in any Herdr pane, and see `bin/orch-setup` for the
config blocks.

## Daily use

| | |
|---|---|
| Board | Watch the right-hand pane. Enter refetches everything; otherwise it refreshes on events and every minute. While you scroll up it holds still and catches up when you scroll back down. |
| `prefix+t` | Triage popup: enter jump (or show the bean), `ctrl-o` open link, `ctrl-p` park, `ctrl-s` snooze, `ctrl-d` done, `ctrl-b` file a bean for the item. |
| `prefix+u` | Pomodoro popup. No block running: enter starts a focus phase on the workspace you are in (first row), tab selects several, `ctrl-t` asks for another length, `ctrl-r` starts a break. Block running: stop, take the break now, five more minutes, or add the workspace you are in. |
| Tab bar | The timer and the next workspace that needs you; it leaves out the workspace you are looking at. |
| `/status` | In the orchestrator session: a short briefing on the top items with a concrete next step each. |
| `/focus` | Starts, lengthens or ends a block, and answers "what now" with one thing. |
| `/briefing` | Fills in today's `briefings/YYYY-MM-DD.md` (the board asks for this itself on weekdays). |
| Tell it | "Park docs-refresh", "snooze #412 until Monday", "#678 is handled in flaky-tests", "I already did that", "focus on parser-cleanup", "what now?". |

`bin/orch-pomo start --on <label> [--minutes N]`, `break`, `add <minutes>`, `stop` and `status` do the
same from a shell.

## Configuration

**`state/overrides.toml`** is how you steer the ranking, per workspace label or per PR/issue. The
popup and the orchestrator edit it for you, keeping your comments; see `overrides.example.toml`.

| Field | Effect |
|---|---|
| `parked = true` | Move it to PARKED, no notifications, until you remove it. |
| `snooze_until = 2026-11-10` | PARKED until that day starts (a datetime or ISO string works too). |
| `ignore_question = true` | Stop flagging "the agent ended with a question". |
| `note = "..."` | Shown on the board, in the popup and in `TODO.md`. |
| `links = ["owner/repo#n"]` | Issues or PRs this workspace handles; their project board items show on its card. |
| `done = true` or a date | Dismiss what is listed for it; with a date, newer activity brings it back. |
| `beans = ["tag"]` | Beans with one of these tags belong to this workspace. |

**`orchestrator.toml`** (optional, copy `orchestrator.example.toml`) holds settings: which branches
never have their own PR, extra bot logins to ignore, the briefing and end-of-day times, the refresh
interval, whether to restore `r`/`b`/`f` workspace kind tags, and which GitHub Projects boards to
read (`[[projects]]`: owner, number, and the view whose filter to use, plus the field that marks
code review items), the beans tracker (`[beans]`: its config file, and which tags mean "needs a
decision" or "waiting"), and the pomodoro lengths (`[pomodoro]`: focus, break, long break). `ORCH_INTERVAL`,
`ORCH_BRIEFING_AT`, `ORCH_WHAT_MOVED_AT` and `ORCH_AGENT` override the `[watch]` settings.

**`CLAUDE.local.md`** (optional, git-ignored) gives the orchestrator personal context: your projects,
machines and habits.

## How it works

`bin/herdr-status` builds the board. It reads Herdr (`herdr workspace/agent/pane list`, and
`herdr --machine` for remote machines), git in each checkout, the Claude Code session logs in
`~/.claude/projects` (last prompt, last reply, the session's own recap), and GitHub through `gh`.
Remote git state and session logs come from a small read-only probe sent over ssh. Every reason
becomes an item with a stable id such as `pr:acme/widgets#412:ci-failing`, which overrides,
notifications, `TODO.md` and the briefings key on.

GitHub results are cached in `state/cache.json`: 90 s while CI runs, 5 minutes for other open PRs,
an hour for merged ones, and a new commit invalidates the entry. A failed GitHub call keeps the
last known value. `bin/orch-watch` subscribes to Herdr's event socket and redraws from the cache
when something changes.

A pomodoro block is `state/pomodoro.json` (when it started, how long the focus phase and the break
are, the focus workspaces); the phase follows from the clock, so the timer keeps running without the
watcher. Every board run writes `state/bar.json`, the workspaces that need you in board order, and
Herdr runs `bin/orch-pomo bar` every five seconds to turn the two files into the tab bar line. Herdr
draws its status area only when 18 columns of the tab row stay free for the tabs, so the line asks
Herdr how wide the row is and takes that less `bar_reserve` columns (84 unless `orchestrator.toml`
says otherwise: the 18 plus room for other status entries). The
watcher announces the end of a focus phase and of a break, and logs finished focus phases to
`state/pomodoro.jsonl`.

Useful flags: `--json` (everything, for scripts and the orchestrator), `--cached`, `--max-age 0`,
`--workspace <text>`, `--local`, `--todo`, `--briefing`, `--what-moved`.

Files it writes, all inside this folder: `state/` (cache, items, history, overrides, pomodoro),
`TODO.md`, `briefings/`. Outside it, it only writes display metadata to Herdr (sidebar tokens) and
shows Herdr notifications. It never writes to your repositories, your sessions or GitHub.

## Troubleshooting

- **The board says "polling (no Herdr events)"**: it could not subscribe to Herdr's socket; check that
  it runs inside Herdr (`HERDR_ENV=1`). It still refreshes every minute.
- **A remote machine shows a warning**: the ssh login probably expired; the board continues with the
  local data.
- **Sidebar tokens do not show**: they need the `[ui.sidebar.spaces]` row from `bin/orch-setup --config`.
- **The tab bar line does not show**: it needs the `tab_bar_right` entry from `bin/orch-setup --config`.
  With no block running it stays empty until the board has run in the last five minutes.
- **The whole status area is gone, clock included**: it no longer leaves Herdr 18 columns for the
  tabs. Raise `bar_reserve` in `orchestrator.toml` to 18 plus the width of your other
  `tab_bar_right` entries and their separators. If the line is shorter than it needs to be, lower it.
- **An override "matches no current workspace or PR"**: the item went away on its own; delete the entry.
- **Something looks wrong**: `bin/herdr-status --json --workspace <name>` shows the raw data and the
  reasons behind the ranking.

## Uninstall

Close the `orchestrator` workspace, remove what is marked `# orchestrator:` from Herdr's
`config.toml` (or restore its `config.toml.bak-orchestrator-*` backup), and delete this folder.

## License

MIT, see [LICENSE](LICENSE).
