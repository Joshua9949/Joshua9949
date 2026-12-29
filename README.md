# Joshua Akande

Blockchain developer building privacy-focused and cross-chain applications — confidential payments, encrypted computation, private state, and verifiable proofs. Every project below is shipped, documented, and backed by live deployments, transaction records, or test evidence.

## Security research highlight

Identified and privately disclosed a **high-severity vulnerability in Miden** through responsible disclosure. The finding was accepted and reproduced by the Miden maintainers, with reporter credit.

**On-chain portfolio:** [proof wall](https://0xde8caee00fc66700aa11511ed980d6d50bd8d695.3333.w3link.io/) · **Evidence storage:** [Shelby Proof Vault](https://shelby-proof-vault.vercel.app)

## Selected work

- **Miden** — [Private Escrow Note](https://github.com/Joshua9949/miden-private-escrow): recipient-only claim after a release height with a secret-preimage commitment, payer refund after a reclaim height. [Private 2-of-2 Multisig with Guardian](https://github.com/Joshua9949/miden-private-multisig). Upstream contribution: [web-sdk PR #747](https://github.com/0xMiden/web-sdk/pull/747), merged.
- **Fairblock** — [Confidential Agent Payer](https://github.com/Joshua9949/fairblock-agent-payer): self-hosted confidential stablecoin payouts built on Stabletrust, with server-side key custody, idempotent payments, and a complete deposit → confidential payment → withdrawal flow.
- **Fhenix** — [Sealed Closest Second Wins](https://github.com/Joshua9949/fhenix-sealed-closest-second): fully encrypted guesses, target, and distances using CoFHE, with winner-only reveal.
- **Arc** — [Claim Rescue](https://github.com/Joshua9949/arc-claim-rescue-app): read-only finder for unclaimed airdrops and rewards with on-chain scan receipts, plus a pay-per-scan seller built on the x402 protocol.
- **Base** — [Closest Second Wins](https://github.com/Joshua9949/base-closest-second) with Builder Code attribution on every transaction; a [Claim Rescue x402 seller](https://github.com/Joshua9949/base-claim-rescue-x402); and [StreakFi](https://streak-fi-umber.vercel.app), a fitness streak tracker.
- **Axiom / OpenVM** — [Closest Second winner-proof guest](https://github.com/Joshua9949/openvm-closest-second-proof) proven with OpenVM, with the game also deployed on [Lighter EVM](https://github.com/Joshua9949/lighter-closest-second) and [LitVM](https://github.com/Joshua9949/litvm-closest-second).
- **Shelby** — [Proof Vault + Claim Rescue Evidence Locker](https://github.com/Joshua9949/shelby-proof-vault): decentralised file storage with upload, listing, sharing, and download.
- **EthStorage** — [On-chain Portfolio](https://github.com/Joshua9949/ethstorage-onchain-portfolio): a proof wall stored on-chain and served through a public gateway.
- **Optimum** — [Stream Measurement](https://github.com/Joshua9949/optimum-stream-measure): validator-stream arrival times benchmarked against a public beacon feed, with methodology and caveats documented.

## Approach

- Ship complete, working applications — not demos without evidence.
- Security-conscious by design: keys server-side, least-privilege access, honest documentation of limits.
- Open-source contributions follow each project's rules: original findings, quality over volume.

**X:** [@Joshua_Akande17](https://x.com/Joshua_Akande17)
