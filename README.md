# timemap

A Claude Code skill that turns a day of Claude Code sessions into a **Time Map** for time tracking: hours per ticket and client, and the gaps where you weren't working with Claude.

```
Time Map — Wed Oct 1 · 7.00 h billed · 6:34 actual · 8:52–17:31

 billed  actual
   2.50    2:23  WEB-123   Checkout form validation + tests
   1.50    1:24  WEB-130   Cache headers on staging
   2.00    1:51  ABC-25    Responsive nav fixes + ticket update
   1.00    0:56  Admin     Shell and editor setup
 ──────
   7.00    6:34  total

By client
   4.00    3:47  WEB
   2.00    1:51  ABC
   1.00    0:56  Admin

Gaps 30 min+
 12:05–12:50      45m
 15:10–15:45      35m
```

## Install

```sh
claude plugin marketplace add nhall/timemap
claude plugin install timemap@timemap
```

Then ask Claude "how did I spend yesterday?", or run `/timemap:timemap` with `yesterday` (the default), `today` or a date (`2026-10-01`).

Requires Python 3 (the one that ships with macOS works).

## How it works

1. A bundled script reads your session transcripts in `~/.claude/projects/` and finds each session's active stretches on that day. A quiet stretch of 15 minutes ends a stretch.
2. Claude reads each session's title, repo and prompts, and groups sessions by ticket ID (`ABC-25`). Work with no ticket gets a short project name, and setup or tooling work goes under `Admin`. Each line also gets a client, for the "By client" subtotals.
3. The script renders the map:
   - A session counts for as long as it runs, including agent work after your last input.
   - Each line shows its actual time (h:mm) and its billed hours: the actual time rounded up to the next 0.25 h, so 1:26 bills 1.50. Client subtotals and the total add up the billed lines.
   - Sessions running in parallel each keep their full time, so the total can be more than the clock hours you worked. Sessions grouped on the same line count shared minutes once.
   - Lines under 5 minutes and gaps under 30 minutes are left out. "By client" appears only when a client has two or more lines.

Claude only does the grouping. Every number comes from the script, so the totals don't drift between runs.

Everything stays on your machine. The script reads local transcript files and prints to the terminal.

## Running the script directly

```sh
python3 skills/timemap/timemap.py yesterday                       # sessions as JSON
python3 skills/timemap/timemap.py yesterday --groups groups.json  # render the map
python3 skills/timemap/timemap.py 2026-10-01 --idle 10            # end stretches after 10 quiet minutes
```

`groups.json` maps each line's key to a description, an optional client and its session IDs:

```json
{"ABC-25": {"desc": "Responsive nav fixes", "client": "ABC", "sessions": ["<session id>", "..."]}}
```

The client defaults to the key's first word before `-` or a space. Sessions not in any group get a line of their own under the client `Other`. An unknown or duplicate session ID stops with an error.

## License

MIT
