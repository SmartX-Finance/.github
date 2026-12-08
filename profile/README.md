# SmartX Finance

**A non-custodial agentic finance platform on Bitcoin. An AI assistant for your Bitcoin assets that never holds your keys.**

Ask in plain words where your Bitcoin assets can earn. SmartX reads your own wallet, compares the
options, explains them, and prepares the transaction. You approve it in your own wallet.

SmartX is built for Bitcoin DeFi. DeFi means lending, trading and earning apps that run on a
blockchain instead of at a bank. SmartX runs today on Stacks, one of Bitcoin's layers (networks built
on top of Bitcoin), with more of Bitcoin's layers to follow.

## Your wallet, never ours

- SmartX never holds your keys or your funds, so neither SmartX nor any skill it runs can sign for you.
- Every transaction is prepared for you to read, and you sign it yourself, in your own wallet.
- On Stacks, the limits you see before you sign (at most this much can leave, at least this much
  comes back) are enforced by the chain itself.
- When a move is unsafe or does not add up, SmartX says no and tells you why.

## Try it

- **Website:** [smartx.finance](https://smartx.finance/)
- **Demo:** [app.smartx.finance/?demo=1](https://app.smartx.finance/?demo=1) needs no wallet and no password.
- **App:** [app.smartx.finance](https://app.smartx.finance/) is password protected for now.

## Public repositories

| Repository | What it is |
|---|---|
| [SmartX](https://github.com/SmartX-Finance/SmartX) | The source of the website at smartx.finance |
| [smartx-agentic-suite](https://github.com/SmartX-Finance/smartx-agentic-suite) | The open source skills library for Bitcoin DeFi (MIT): the 8 skills SmartX runs and maintains. They read live on-chain data and check each decision against explicit safety gates. None of them signs: a move comes back as an unsigned plan that you check and sign in your own wallet. Anyone can read and run them. |
| [smartx-skills-archive](https://github.com/SmartX-Finance/smartx-skills-archive) | The 7 skills that left the library on 8 December 2026, and 2 set aside before that, kept for the record (MIT). Read only and not maintained, with known issues, so do not use them with real funds. |

The library held 15 SmartX skills until 8 December 2026: 8 are kept there and 7 moved to the archive. Five of
the 15 were merged into the [AIBTC skill registry](https://github.com/aibtcdev/skills), 3 of them among
the 8 kept.

## Backed by

Raised by the community on Artizen, through the LAB Open Source Builders Fund of
[Let Africa Build](https://letafricabuild.com).

## Contact

- Email: [hello@smartx.finance](mailto:hello@smartx.finance)
- X: [@SmartXFinance](https://x.com/SmartXFinance)
- Security: please report privately, never in a public issue. See our
  [security policy](https://github.com/SmartX-Finance/.github/blob/main/SECURITY.md).
