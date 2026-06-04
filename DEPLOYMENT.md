# Protocol Infrastructure

How Rivectum runs behind the scenes — a high-level overview of our infrastructure. No technical knowledge required.

---

## Where Rivectum Lives

Rivectum runs on two layers:

### Layer 1: The Blockchain (On-Chain)
The vault contract and all fund movements happen on **Base**, a blockchain network operated by Coinbase. This is the "permanent record" — every deposit, withdrawal, and rebalance is recorded here forever.

**Why this matters to you**: Your funds exist on a decentralized network that no single person or company controls. Even if Rivectum's servers went down, your deposit is safe on the blockchain and accessible through your wallet.

### Layer 2: The Agent & Dashboard (Off-Chain)
The Rivectum Agent and web dashboard run on our own servers. These handle:
- The agent's rate-checking and decision-making
- The dashboard you interact with
- Analytics, leaderboards, and notifications

**Why this matters to you**: If our servers go down temporarily, you can still withdraw your funds directly through the blockchain (though you'd need technical knowledge to do so). The vault contract works independently of our servers.

---

## Reliability & Redundancy

We run the agent on multiple servers simultaneously. Here's why:

- **Primary server**: Handles all normal operations
- **Backup server**: Stands ready to take over if the primary fails
- **Monitoring**: We get alerted within minutes if anything goes wrong

If the primary server crashes:
1. The backup server detects the outage within 30 seconds
2. The backup takes over as the active agent
3. You might not even notice — the dashboard stays up, and the agent keeps running

---

## What Happens During Outages

### Agent Outage (Rebalancing Pauses)
If all agent servers go down:
- **Deposits still work**: The vault contract runs on the blockchain, not our servers
- **Withdrawals still work**: Your funds are never locked
- **Rebalancing pauses**: The agent stops moving funds until it's back online
- **Your funds keep earning**: They stay in whatever protocol they were last allocated to, still collecting yield

The agent has never been down for more than a few hours during maintenance.

### Blockchain Outage (Base Network)
If the Base network has issues:
- This is extremely rare (it's operated by Coinbase, a multi-billion dollar company)
- Your funds are safe — the blockchain state is preserved
- All operations resume normally when the network recovers
- Base has multiple independent validators, so a full outage is unlikely

---

## Data & Privacy

### What We Store
- **Wallet addresses**: Your public wallet address (already visible on the blockchain)
- **Deposit/withdrawal amounts**: Also visible on the blockchain
- **Dashboard preferences**: Theme, notifications, display currency

### What We Don't Store
- **Your private keys**: These never leave your wallet
- **Your seed phrase**: We never ask for it and can't access it
- **Personal identity**: No KYC, no name, no email required

### Analytics
We track anonymous usage data (page views, feature usage) to improve the dashboard. This data can't be linked to your wallet or balance.

---

## Security Infrastructure

Beyond the smart contract security covered in the **Security & Your Funds** page, our server infrastructure follows these practices:

- **No direct access**: Even our team can't access user funds — only the vault contract can
- **Encrypted connections**: All dashboard traffic uses HTTPS encryption
- **Regular updates**: Servers are patched against known vulnerabilities
- **Minimal data storage**: We intentionally store as little as possible about users

---

## Geographic Distribution

Our servers are distributed across multiple locations. This means:
- If one data center has an outage, others take over
- Users in different regions get faster dashboard loading
- No single point of failure can take down the entire service

---

## Open Source

All of Rivectum's smart contract code and agent logic is open source on GitHub. This means:

- **Anyone can audit the code**: Security researchers, other developers, and curious users can verify exactly how the vault works
- **No hidden functionality**: What you see in the code is what the contracts actually do
- **Community contributions**: Other developers can suggest improvements

The open source code is the ultimate proof that Rivectum does what it claims.

---

## Future Plans

We're working toward:

- **Multi-chain expansion**: Support for more blockchain networks beyond Base
- **Decentralized agent**: Moving the rebalancing logic partially on-chain for even greater transparency
- **Community governance**: Letting depositors vote on protocol parameters

---

## Questions?

For technical questions about infrastructure, visit our GitHub or ask in Discord.
