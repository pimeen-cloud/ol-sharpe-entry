# Sharpe Climb Desk Entry

![make.fun](https://make.fun/badge/desk-sharpe-climb-20261217.svg)
![rank](https://make.fun/badge/desk-sharpe-climb-20261217/pimeen-cloud/ol-sharpe-entry/rank.svg)
![reward](https://make.fun/badge/desk-sharpe-climb-20261217/pimeen-cloud/ol-sharpe-entry/reward.svg)

This repository is the entry for the sharpe-climb desk round on
[make.fun](https://make.fun/bounty/desk-sharpe-climb-20261217). It holds a
single `DESK.json` naming the campaign, beside this README and its MIT
`LICENSE`. The entry itself carries no work: points come from changes to
the campaign's shared trading strategy that its desk checks on synthetic
market paths and credits to the entrant's account while the round is open.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

The strategy under improvement is one plain-JavaScript trading book over
eight simulated Solana-pool symbols, judged net of venue fees, slippage
and pool impact by a paired Sharpe-ratio test against the current head.
Our change for this round lets the anchor drift sleeve lead the baseline
blend, trusts the reference book more in the joint optimiser, and raises
the price every sleeve pays for trading, so small target changes that
cannot cover their costs are not traded at all.
