# Solana Transfer Fee Explainer

A tiny open tool that shows what a Solana transfer actually costs — base fee, priority fee, and rent — in plain language, with the formula shown next to every result.

- Base fee: 5,000 lamports per signature
- Priority fee = micro-lamports per compute unit × compute units ÷ 1,000,000 lamports
- Rent-exempt minimum for a basic account ≈ 0.00089 SOL (one-time, refundable on close)

Single HTML file. No wallet connection, no tracking. Estimates only — check live network conditions before sending.

Built in the open for the Superteam Vietnam Build Station Winter Challenge by Muse Studio.
