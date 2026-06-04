# Security & Your Funds

Your funds are safe with Rivectum. Here's how we protect your money — explained clearly, without technical jargon.

---

## How Your Money Is Protected

When you deposit USDC into Rivectum, your money goes into a **smart contract** — a program that lives on the blockchain. Think of it as a digital vault with rules that can never be changed by anyone.

**Three things you should know:**

1. **Only you can withdraw.** The vault requires your wallet's digital signature to move funds. Not the Rivectum team. Not anyone else. Only you.

2. **The rules can't change.** Once a smart contract is deployed, its rules are permanent. There's no backdoor, no admin override, no "emergency switch" that lets someone take your money.

3. **Everything is visible.** All transactions, all balances, all movements of funds are recorded on the public blockchain. Anyone can verify what's happening at any time.

---

## Understanding Smart Contracts

A smart contract is like a vending machine:

- You put money in → it gives you exactly what you paid for
- The machine follows its programming, nothing more
- No employee can reach inside and take your money
- If the machine breaks, it simply stops working — it doesn't steal

Rivectum's vault contract has been designed to be as simple as possible. The fewer things a contract can do, the fewer things that can go wrong.

---

## What the Vault Contract Does

The vault does exactly four things:

1. **Accept deposits** — Takes your USDC and gives you vault shares
2. **Process withdrawals** — Burns your shares and returns your USDC
3. **Track balances** — Keeps an exact record of who owns what
4. **Allow rebalancing** — Lets the agent move pooled funds between protocols

That's it. It cannot:
- Send funds to any address except yours (on withdrawal)
- Change its own rules
- Give special access to the Rivectum team
- Freeze or lock anyone's funds

---

## Agent Permissions

The Rivectum Agent has one job: move pooled funds between approved lending protocols to maximize yield.

The agent **can**:
- Move pooled funds between whitelisted protocols (Aave, Moonwell, Compound, etc.)
- Trigger rebalancing based on rate analysis

The agent **cannot**:
- Withdraw funds to any wallet (including the Rivectum team's)
- Add new protocols without a governance vote
- Change withdrawal rules
- Access individual user deposits

There are **guardrails** built into the system:
- **Daily movement limits**: The agent can only move a certain percentage per day
- **Protocol whitelist**: Funds can only go to pre-approved, battle-tested protocols
- **Health thresholds**: If a protocol shows any signs of trouble, the agent pulls funds automatically

---

## Protocol Safety

Rivectum only connects to established lending protocols:

| Protocol | Track Record | Total Value | Audit History |
|----------|-------------|-------------|---------------|
| Aave | Since 2020 | Billions | Multiple audits |
| Moonwell | Since 2022 | Hundreds of millions | Audited by Halborn |
| Compound | Since 2019 | Billions | Multiple audits |

Each protocol we integrate with must pass:
1. Time-tested (at least 1 year in production)
2. Audited by reputable security firms
3. Significant total value locked (real money at stake)
4. Active development and bug bounty program

---

## What Are the Real Risks?

We believe in being transparent. Here are the actual risks of using any DeFi protocol, including Rivectum:

### 1. Smart Contract Risk (Very Low)
A bug could exist in the vault contract. To mitigate this:
- The vault is as simple as possible (minimal attack surface)
- We use battle-tested code patterns
- The code is open source for anyone to review
- We plan for third-party security audits

### 2. Protocol Risk (Low)
A lending protocol we use could have an issue. To mitigate this:
- Funds are diversified across multiple protocols
- The agent monitors protocol health 24/7
- If a protocol shows warning signs, funds are pulled immediately

### 3. Market Risk (Very Low for USDC)
USDC is a stablecoin designed to always be worth $1. However:
- USDC is backed 1:1 by real dollars held by Circle (a regulated US company)
- Circle publishes monthly attestation reports
- USDC has maintained its $1 peg through multiple market crashes

### 4. Network Risk (Very Low)
Base (the network Rivectum runs on) could have an outage. However:
- Base is built on Ethereum's security
- Operated by Coinbase, a publicly traded company
- Base has been running reliably since 2023

---

## Our Fee Model: We Only Win When You Win

Rivectum charges a **performance fee on yield only**.

- **No deposit fees**: 100% of your deposit goes to work
- **No withdrawal fees**: Take your money out any time for free
- **No management fees**: You don't pay just for having money in the vault
- **Performance fee**: We take a percentage of the yield you earn — not from your deposit

If you don't earn, we don't earn. Our incentives are aligned.

---

## Governance & Upgrades

Currently, the Rivectum core team manages protocol upgrades. However, we're working toward full decentralized governance where depositors vote on changes.

Future governance features:
- Voting on which new protocols to add
- Adjusting fee parameters
- Approving contract upgrades

---

## Security Best Practices for Users

While Rivectum protects your funds on-chain, you should protect your wallet:

1. **Never share your seed phrase** — No one from Rivectum will ever ask for it
2. **Use a hardware wallet** for large deposits (Ledger, Trezor)
3. **Verify URLs** — Make sure you're on the real Rivectum dashboard
4. **Start small** — Deposit a small test amount first before committing large sums

---

## Questions?

If you have questions about security, join our Discord or reach out on Twitter/X. We're always happy to explain how things work.
