---
name: Biribi
category: gaming
subcategories: [onchain-game]
chains: [Arbitrum]
url: https://biribi.net
twitter: biribitoken
github: BiribiNet/contracts
logo: https://biribi.net/logoMeta.png
listed_at: 2026-12-22
tags:
  governance: unknown
  token: BRB
  audited: unknown
  open_source: true
  custody: non-custodial
  permissions: unknown
  launched: 2026
---
Biribi is a roulette protocol on Arbitrum One for eligible adults. Players bet in BRB, native USDC or DAI on a shared draw. The roulette contract requests randomness from Chainlink VRF and records the result onchain.

Each token has its own vault. For example, the USDC vault pays the winners of USDC bets. Liquidity providers receive shares in the vault they fund. Players can lose their bets, and depositors can lose capital as the value of their shares changes with game outcomes.

Withdrawals enter a queue and incur fees. Payout timing depends on round settlement and available liquidity. Privileged roles can upgrade the contracts and change protocol parameters.
