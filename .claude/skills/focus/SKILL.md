---
name: focus
description: Start, check, lengthen or end a pomodoro focus block, and tell the user the one next thing. Use when the user says focus, pomodoro, block, timer or break, asks "what now", "what next" or "where was I", or wants to concentrate on a workspace.
---

1. Run `bin/orch-pomo status --json`: `phase` (`focus`, `break`, `over` or null), `ends`,
   `minutes_left`, the `focus` workspaces, `blocks_today` and `needs_you`.
2. Do what was asked:
   - Start a block: `bin/orch-pomo start --on <label>` (repeat `--on` for up to three workspaces,
     `--minutes N` for another length). If the user named none, take the top NOW or SOON workspace
     from `bin/herdr-status --json --cached` and say which one you picked and why.
   - `bin/orch-pomo add <minutes>`, `bin/orch-pomo break`, `bin/orch-pomo stop` for more time, a
     break now, or ending the block.
3. In a focus phase, answer "what now" with one thing. Run
   `bin/herdr-status --json --cached --workspace <label>` for each focus workspace:
   - An agent is blocked or finished: name the workspace, what it needs (`summary`, `last_reply`) and
     the next step, with a suggested prompt if one helps.
   - All are working: say what the user is waiting for and since when, and one thing to do in that
     workspace meanwhile. Give the rest of the board as a count held until the phase ends.
4. On a break or after one, brief like the status skill but on at most three items, and say which
   workspace you would make the next block about.
5. Reply in a few lines. Say when the phase ends.

Stay read-only towards the workspaces (see CLAUDE.md): `bin/orch-pomo` only writes under `state/`.
