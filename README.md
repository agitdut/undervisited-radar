# undervisited-radar

[![make.fun](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/agitdut/undervisited-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/agitdut/undervisited-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

An offline forecaster for the [make.fun](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
"Undervisited Radar" bounty: it reads one JSON snapshot of Roblox game
records and writes a ranked shortlist (at most 10 game ids) of the games under
25,000 total visits most likely to pass 100,000 visits within the next 30 days.

## How it works

Each eligible game (under 25,000 visits) is scored by a logistic model fitted
on the kit's 12 public practice snapshots, whose outcomes are known. The model
combines, per game:

- **Recent level vs. requirement** — the median of the last 5 active days'
  visits divided by the daily rate the game still needs
  (`(100,000 - visits) / 30`). Games already near the requirement but past
  their rise (a faded spike) are penalised, not rewarded.
- **Growth** — the log-linear slope of daily visits over the last 7 active
  days, capped: steady growth in the 0.10–0.20/day band is the strongest
  signal, while an extreme slope (a one-day spike that fades within days)
  is penalised.
- **Age** — games 60 days or older never broke out in any practice snapshot
  and are excluded; younger games score higher.
- **Staying power** — the share of visits that became favorites and the
  average session length, both noisy signals of a game's future growth.
- **Week kind** — the drift of the platform's established games
  (visits ≥ 25,000) over the 14-day window. In a week where the platform
  drifts down hard, no game is picked at all: an empty list is the only
  answer that scores on a week where nothing breaks out.

The program is deterministic (no randomness, no network) and runs in well
under the 2-second per-case cap on a single CPU.

## Usage

```sh
python3 main.py            # reads /input/<id>.in, writes /output/<id>.out
python3 main.py in.json out.json   # explicit paths (local testing)
```

## Verification

Local checks against the kit's 13 public examples (12 practice snapshots +
the brief's example), scored with the kit's own checker:

```sh
for c in ex1 p01 p02 p03 p04 p05 p06 p07 p08 p09 p10 p11 p12; do
  python3 main.py kit/examples/input/$c.in /tmp/$c.out
  node kit/examples/reference/checker/pack/main.ts \
    kit/examples/input/$c.in kit/examples/reference/$c.out /tmp/$c.out
done
```

Determinism: run the same case twice and compare bytes — both runs must
write identical output. No network is used at runtime; only the Python
standard library is imported.

## Files

- `main.py` — the entrypoint; pure Python 3.13 standard library.
- `LICENSE` — MIT.
- `.makefun/owner.json` — payout wallet claim.
