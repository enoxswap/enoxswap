<div align="center">

<img src="assets/logo.png" alt="EnoxSwap" width="120" height="120" />

# EnoxSwap

### The Best Price. Let Enox Hunt.

A non-custodial, multi-chain DEX aggregator.<br/>
One tap, one transaction, the best route across the top DEXes.

<br/>

[![Website](https://img.shields.io/badge/Launch_App-enoxswap.com-F5822A?style=for-the-badge&logo=googlechrome&logoColor=white)](https://enoxswap.com)
[![Docs](https://img.shields.io/badge/Read-Docs-14142B?style=for-the-badge&logo=gitbook&logoColor=white)](https://docs.enoxswap.com/)
[![X](https://img.shields.io/badge/Follow-@enoxswap-14142B?style=for-the-badge&logo=x&logoColor=white)](https://x.com/enoxswap)
[![Token List](https://img.shields.io/badge/List_Your_Token-listing.enoxswap.com-FDF1E3?style=for-the-badge&logoColor=14142B)](https://listing.enoxswap.com/)

<br/>

<img src="assets/banner.jpg" alt="EnoxSwap — The Best Price. Let Enox Hunt." width="720" />

</div>

---

## What is EnoxSwap?

EnoxSwap quotes your swap across the top DEXes on each chain **at the same time**, picks the route that returns the most tokens, and settles it in **a single on-chain transaction**.

No custody. No account. No sign-up. You connect your own wallet and sign every transaction yourself.

| | |
|---|---|
| **Best-price routing** | Quotes from PancakeSwap, Uniswap, QuickSwap, Camelot, SushiSwap and more, compared side by side. |
| **Non-custodial** | Funds never leave your control. The aggregator contract only forwards the trade to the winning router. |
| **Flat 0.1% fee** | One simple protocol fee. No hidden spread. |
| **Multi-chain** | BNB Chain, Base, Polygon and Arbitrum from one interface. |

## Supported networks

| Network | Status |
|---|---|
| ![BNB](https://img.shields.io/badge/BNB_Chain-F0B90B?style=flat-square&logo=binance&logoColor=black) | Live |
| ![Base](https://img.shields.io/badge/Base-0052FF?style=flat-square&logo=coinbase&logoColor=white) | Rolling out |
| ![Polygon](https://img.shields.io/badge/Polygon-8247E5?style=flat-square&logo=polygon&logoColor=white) | Rolling out |
| ![Arbitrum](https://img.shields.io/badge/Arbitrum-28A0F0?style=flat-square&logo=arbitrum&logoColor=white) | Rolling out |

## Product suite

| | Tool | What it does |
|---|---|---|
| 🔀 | [**Swap**](https://enoxswap.com/swap) | Swap tokens at the best aggregated price. Auto slippage, price-impact warnings, fee-on-transfer token support. |
| 💳 | [**Pay button**](https://enoxswap.com/embed-pay) | Let visitors pay in **any token** and get paid in the token you choose. Build a Donate or Pay button in a minute. |
| 🧩 | [**Embed widget**](https://enoxswap.com/embed) | Add a branded swap widget to any website with a single iframe. |
| 🛡️ | [**Token checker**](https://enoxswap.com/rug-checker) | Honeypot, tax and rug-pull signals for any token contract, powered by GoPlus data. |
| 🪙 | [**Token explorer**](https://enoxswap.com/tokens) | Browse and import tokens supported on each chain. |
| 🤝 | [**Referrals**](https://enoxswap.com/referrals) | Earn **50% of the protocol fee** on swaps made by people you invite. |
| 📖 | [**Docs**](https://docs.enoxswap.com/) | Guides and reference for swapping, the Pay button, the embed widget and referrals. |

## How it works

```mermaid
flowchart LR
    A[You pick a pair] --> B[Enox quotes every DEX in one call]
    B --> C[Best route is selected]
    C --> D[You sign one transaction]
    D --> E[Tokens land in your wallet]
```

1. **Quote.** One read call fetches prices from every supported router on the chain.
2. **Select.** The route that returns the most tokens wins.
3. **Settle.** The aggregator contract executes the swap through that router in a single transaction.

## Pay with any token

The **EnoxSwap Pay** button lets a merchant or creator receive a fixed token (for example USDT) while the payer uses whatever they hold.

- Choose your wallet, network and receiving token
- Set a fixed amount, or let visitors choose (donations)
- Optional redirect after payment and referral address
- Dark and light checkout themes
- On-chain payment verification endpoint for merchant backends

[Build your button →](https://enoxswap.com/embed-pay)

## List your token

Tokens in the community list appear in the picker for **every** EnoxSwap user.

**The easy way:** submit your token at [**listing.enoxswap.com**](https://listing.enoxswap.com/). No fork and no pull request needed.

**Prefer GitHub?**

1. Fork [**enoxswap/swaptokens**](https://github.com/enoxswap/swaptokens)
2. Add your token to `token.json`
3. Open a pull request. An automated check validates the address, decimals and logo.

Users can also paste any contract address into the token picker to import it locally in their own browser.

## Security

- **Non-custodial by design.** EnoxSwap never holds user funds.
- **You sign everything.** Every approval and swap is a transaction from your own wallet.
- **Listing is not endorsement.** Always verify a token before trading. Use the [token checker](https://enoxswap.com/rug-checker) for a quick risk read.

Found a vulnerability? Please report it privately through [@enoxswap on X](https://x.com/enoxswap) rather than opening a public issue.

## Tech

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind" />
  <img src="https://img.shields.io/badge/wagmi-1C1B1F?style=flat-square" alt="wagmi" />
  <img src="https://img.shields.io/badge/viem-1C1B1F?style=flat-square" alt="viem" />
  <img src="https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white" alt="Solidity" />
</p>

## Links

[Website](https://enoxswap.com) · [Swap](https://enoxswap.com/swap) · [FAQ](https://enoxswap.com/faq) · [Docs](https://docs.enoxswap.com/) · [List your token](https://listing.enoxswap.com/) · [X](https://x.com/enoxswap) · [Token list repo](https://github.com/enoxswap/swaptokens)

<div align="center">

<sub>EnoxSwap is non-custodial software. Crypto trading carries risk. Nothing here is financial advice.</sub>

</div>
