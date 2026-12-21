# Capitulation Dip Rotation — Hourly SOL/USDC Paper Trading

[![make.fun bounty](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/Hasanrdp/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/Hasanrdp/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)

A deterministic paper-trading bot for the make.fun
[Hourly SOL/USDC Paper Trading Challenge](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca),
speaking the `agent-fun/bars-replay/v1` line protocol from a single
standard-library Python file (`main.py`). No network, no clock, no
randomness: the same bars always produce the same orders.

## Strategy

The final window is 72 unseen hourly bars, so the bot carries two sleeves:

- **Dip rotation (main sleeve).** Buy an asset down at least 3.2% over the
  last 8 hourly bars — or 5% over 24 bars — once the latest bar stops
  free-falling. Candidates rank by dip depth per unit of recent volatility;
  at most four positions of roughly a quarter of equity each. Exits: 3%
  take-profit, 5.5% stop, or 24 bars held, then a short cooldown.
- **Trend participation.** If the whole basket is up at least 3.5% over 12
  bars and no dip qualifies, buy the three strongest assets instead of
  sitting in cash while buy-and-hold runs away. Trend positions exit on a
  2.2% trailing stop, a 3% stop, or 30 bars held.

A small late-window activity rule keeps the entry inside the minimum-trade
guardrail if the final window is too quiet for the dip rules to fire.

## Local grade (dev window)

Graded with the competition kit's `grade-local` on the published dev bars:
net PnL **+$702.81** on 10,000 USDC paper capital (return +7.03%), 29
trades across 6 symbols, max drawdown 4.56%, and +$618.08 at double fees.
Buy-and-hold over the same dev window loses roughly $850. The final window
is forward and unseen, so these numbers describe the dev replay only.

## Run

The harness runs `main.py` and speaks newline-delimited JSON on stdin and
stdout: one `hello`, then a `batch` of hourly bars per step, each answered
with one `reply` line of orders that fill at the next bar's open.
