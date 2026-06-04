# How Rivectum Works

Here's how Rivectum operates under the hood — explained without any code or technical jargon.

---

## The Big Picture

Think of Rivectum like a **smart money manager** that never sleeps. It takes your USDC, puts it to work across multiple lending platforms, and constantly hunts for the best rates — all automatically.

There are three main pieces working together:

1. **The Vault** — where your money lives
2. **The Agent** — the brain that moves money around
3. **The Dashboard** — where you watch everything happen

---

## The Vault: Your Digital Safe

The vault is a **smart contract** on the Base blockchain. It's like a safety deposit box that only you can open.

When you deposit USDC:
- Your money goes into the vault
- You receive "vault shares" — proof that you own a slice of the vault
- The vault tracks exactly how much you put in and how much you've earned

The vault can't steal your money. It can't give your money to anyone else. It can only do two things: accept deposits and process withdrawals — both require your wallet's signature.

---

## The Agent: Your 24/7 Money Manager

The Rivectum Agent is the secret sauce. It's an automated program that:

**Every 6 hours**, the agent:
1. Checks current lending rates across multiple protocols (Aave, Moonwell, Compound, etc.)
2. Calculates what the total APY would be for different allocation strategies
3. Decides whether to move funds or leave them where they are
4. If it finds a better rate somewhere else, it rebalances

**Why 6 hours?** Crypto lending rates don't change every second. Checking too often wastes gas fees. Six hours is the sweet spot — frequent enough to catch rate changes, but not so frequent that transaction costs eat your yield.

**The agent never touches your principal.** It only reallocates the total pool to maximize earnings for everyone.

---

## How the Agent Decides

The agent uses a **weighted scoring system** to choose where to put funds:

- **Base interest rate**: How much each protocol is currently paying
- **Protocol health**: Older, established protocols get higher trust scores
- **Total deposits**: More deposits in a protocol means more confidence
- **Recent performance**: Protocols that consistently deliver get priority

The agent maintains a real-time "health board" — a dashboard showing how each protocol is performing. You can see this on the **Agent Health** page of the dashboard.

---

## The Dashboard: Your Control Center

The dashboard connects to the blockchain and the agent to show you:

- **Portfolio Page**: Your balance, earnings, and transaction history
- **Yield Leaderboard**: How your returns compare to other depositors (anonymized)
- **Agent Health**: See what the agent is doing and where funds are allocated
- **Risk Center**: Understand where your money is and the safety of each protocol
- **Analytics**: Charts, graphs, and projections of your earnings

Everything updates in real-time. You don't need to understand how the agent works to use Rivectum — the dashboard shows you everything in plain language.

---

## The Flow: What Happens When You Deposit

Here's the journey your USDC takes:

1. You click **Deposit** and confirm in your wallet
2. The vault contract receives your USDC
3. You receive vault shares (proof of ownership)
4. The agent notices new funds are available
5. At the next 6-hour check, the agent allocates your deposit to the best-performing protocol
6. Yield starts accumulating immediately
7. When you withdraw, the agent pulls funds back, and you get your original deposit + earnings

---

## What Happens When Rates Change

Markets move. Lending rates go up and down. Here's how the agent handles this:

**Rate goes up at Protocol A**: The agent detects the increase at the next check and may move funds there.

**Rate goes down everywhere**: The agent keeps funds diversified to reduce risk. If all rates drop, it picks the "least bad" option.

**Protocol has an issue**: The agent's health monitoring detects problems (unusual activity, paused contracts) and automatically moves funds to safer protocols.

---

## Why This Is Better Than Doing It Yourself

| Manual Yield Farming | Rivectum |
|----------------------|----------|
| You check rates manually | Agent checks every 6 hours |
| You pay gas fees for every move | Agent optimizes moves across the whole pool |
| You research protocol safety | Agent tracks health automatically |
| You might forget or get busy | Agent runs 24/7, never sleeps |
| Complex to manage multiple protocols | One deposit, fully diversified |

---

## Network: Why Base?

Rivectum runs on **Base**, a blockchain network built by Coinbase. Why Base?

- **Fast**: Transactions confirm in seconds
- **Cheap**: Fees are a fraction of a cent
- **Secure**: Backed by Coinbase, one of the most trusted names in crypto
- **Growing**: Base has billions in total value, making it one of the biggest layer-2 networks

---

## Real-Time Updates

The dashboard connects to the blockchain through **Reown**, which handles the secure connection between your browser and the Base network. When your balance changes or the agent moves funds, you see it on the dashboard within seconds.

---

## Want to Dig Deeper?

All of Rivectum's code is open source on GitHub. For the technically curious, you can verify exactly how the vault contracts work and how the agent makes decisions. But you don't need to understand any of that to use Rivectum — that's the whole point.
