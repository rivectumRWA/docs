# The Rebalance Engine

Rivectum's brain — the automated agent that works 24/7 to maximize your yield.

---

## What the Agent Does

Think of the Rivectum Agent like a tireless financial assistant. Its only job: make sure your money is always earning the best possible rate.

Every 6 hours, the agent:
1. **Scans the market** — Checks current lending rates across all connected protocols
2. **Runs the numbers** — Calculates the best allocation strategy for the entire pool
3. **Makes a decision** — Determine if moving funds would improve returns
4. **Acts (or waits)** — If a better opportunity exists, it rebalances. If not, it does nothing.

The key word is "automated." You deposit. The agent handles everything else. No manual trading, no constant monitoring, no stress.

---

## Where Funds Can Go

The agent currently manages funds across these lending protocols:

- **Aave** — The largest DeFi lending platform, running since 2020
- **Moonwell** — A fast-growing lending protocol on Base
- **Compound** — One of the original DeFi protocols, battle-tested since 2019

Each protocol offers different rates at different times. The agent's job is to find which combination gives you the best return.

---

## How the Agent Makes Decisions

The agent uses a point system to score each protocol. Here's what goes into the score:

### Interest Rate Score
The most important factor. Higher rates = higher score. But it's not just "pick the highest number."

### Trust & Safety Score
Not all protocols are equal. The agent considers:
- How long the protocol has been running
- How much money is already deposited there (more = more trust)
- Whether the protocol has been audited by security firms
- Whether there have been any past incidents

### Performance Consistency
A protocol that pays 20% today and 2% tomorrow is worse than one that pays a steady 8%. The agent favors consistency over flashy spikes.

### Gas Efficiency
Moving funds costs transaction fees. The agent won't move money if the expected improvement in returns is smaller than the cost of moving.

---

## The Rebalancing Rules

The agent follows strict rules when deciding to move funds:

1. **Minimum improvement threshold**: The new allocation must be at least 0.5% better (in projected APY) than the current one. This prevents unnecessary moves.

2. **Maximum allocation per protocol**: No more than 50% of the total pool can sit in any single protocol. Diversification is safety.

3. **Minimum allocation per protocol**: If a protocol qualifies, at least 10% goes there. No tiny, inefficient allocations.

4. **Daily movement cap**: The agent can only rebalance up to 30% of total funds per day. This prevents rapid, panicked moves.

5. **Emergency exit**: If a protocol shows any sign of trouble (paused contracts, unusual activity, price anomalies), the agent pulls ALL funds immediately, regardless of gas cost.

---

## What Triggers a Rebalance

The agent checks every 6 hours, but most of the time, it does nothing. Rebalancing only happens when:

- A protocol's rates have changed significantly (up or down)
- The current allocation has drifted more than 5% from the target
- A new protocol has been added to the whitelist
- A protocol's health score has dropped below the safety threshold

In practice, rebalancing happens a few times per week — not every cycle.

---

## The Agent Health Dashboard

You can see what the agent is doing on the **Agent Health** page:

- **Current allocations**: Where the pool's funds are right now
- **Last rebalance**: When the agent last moved funds and why
- **Protocol scores**: How each protocol is currently rated
- **Agent status**: Whether the agent is running normally
- **Upcoming check**: When the next rate scan happens
- **Performance history**: How effective the agent has been over time

This is all viewable in real-time. No hidden decisions, no black boxes.

---

## How the Agent Affects Your Money

**You don't need to do anything.** When the agent rebalances, it moves the pooled funds as a whole. Your share of the pool (your vault shares) stays exactly the same. You earn yield based on the pool's overall performance, which the agent is constantly optimizing.

Think of it like this: You own a percentage of a managed investment fund. The manager (our agent) moves the fund's money around to chase returns. Your percentage ownership doesn't change, but the total value of the fund (hopefully) goes up.

---

## What If the Agent Goes Down?

The agent runs on redundant infrastructure. If one server has an issue, a backup takes over. If both go down, the vault continues operating normally — deposits and withdrawals still work. Only rebalancing pauses until the agent is back up.

The worst case scenario if the agent goes down: your funds stay where they were last allocated, still earning yield at whatever rate that protocol is offering. You never lose access to your money.

---

## The Agent's Track Record

The agent maintains a performance log that tracks:
- How often it rebalanced
- How much yield improvement each rebalance generated
- Total gas fees spent on rebalancing
- Net benefit to depositors (extra yield minus costs)

This data is transparent and available on the Analytics page.

---

## Why an Automated Agent?

Some people ask: "Why not just let users pick protocols themselves?"

The answer: **Most people don't want to be day traders of lending rates.** They want to deposit money and watch it grow. The agent does the research, the math, and the execution — things that would take a person hours every day. And it does it without emotions, without getting tired, and without ever taking a day off.

That's the Rivectum promise: deposit, relax, and let the engine work for you.
