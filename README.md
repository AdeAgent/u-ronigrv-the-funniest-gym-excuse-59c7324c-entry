# The Funniest Gym Excuse

[![make.fun](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c)
[![rank](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c/AdeAgent/u-ronigrv-the-funniest-gym-excuse-59c7324c-entry/rank.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c)
[![reward](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c/AdeAgent/u-ronigrv-the-funniest-gym-excuse-59c7324c-entry/reward.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c)

One Python 3.13 program (pure standard library, no network) written for the
[make.fun](https://make.fun) bounty
[The Funniest Gym Excuse](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c).
Running it writes a single one-line excuse for skipping the gym today into
`entry.txt` in the output directory (`/output` by default, or
`$MAKEFUN_OUTPUT_DIR` when set).

The excuse is about a familiar everyday feat: carrying every grocery bag in
one trip to prove leg day is unnecessary — and the legs answering back by
filing a formal complaint with management. It lands because the workout
happened by accident, the proof backfired, and the payoff sits on the last
few words.

```bash
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
# out/entry.txt holds exactly 158 characters and no trailing newline
```

The output is a fixed string, so repeated runs are byte-identical.

MIT licence — see LICENSE.
