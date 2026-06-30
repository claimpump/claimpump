# 🚀 Pump Rewards

**Claim pump.fun creator fees and fee sharing rewards — per token, permissionlessly.**

Pump Rewards is a clean, lightweight web tool that lets you scan **any Solana wallet** for unclaimed pump.fun creator rewards and fee sharing distributions. Unlike most tools, it shows you **individual token breakdowns** instead of just a single aggregated total.

### ✨ Features

- **Permissionless Claiming** — Anyone can trigger claims (great for teams and fee sharing)
- **Support for Fee Sharing** — Automatically detects sharing configs and shows shareholders
- **Scan Any Wallet** — Claim for yourself or help others recover their rewards
- **Clean & Fast** — Single HTML file, no installation required
- **Token Metadata** — Shows token name and symbol when available

### 🎯 Use Cases

- Creators wanting to claim rewards from multiple coins
- Teams using fee sharing who want to distribute rewards easily
- Community members helping others claim their owed SOL
- Degens who want to recover forgotten creator fees


### 🚀 How to Use

1. **Connect your wallet** (used only for signing transactions)
2. Enter the **target wallet address** you want to scan (can be anyone’s)
3. *(Optional)* Add specific **mint addresses** for detailed per-token view
4. Click **Scan for Unclaimed Rewards**
5. Select the rewards you want to claim and approve the transaction

### 🛠 Tech Stack

- Pure HTML + Tailwind CSS + Vanilla JavaScript
- `@solana/web3.js`
- [pumpdev.io](https://pumpdev.io) API for claim data and transaction building
- pump.fun frontend API for token metadata

### 📦 Why This Project?

Most existing tools only show **aggregated** creator fees. Pump Rewards was built to solve this by giving users clear visibility into **individual token rewards**, making it much easier to manage and claim fees across multiple coins — especially useful when fee sharing is enabled.



**Built with ❤️ for the pump.fun community**
