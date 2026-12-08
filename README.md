# Ethereum Stablecoin Liquidity & User Behavior Analysis (2017–2025)

![Static Badge](https://img.shields.io/badge/Python-3.11-blue) ![Static Badge](https://img.shields.io/badge/SQL-DuckDB-yellow) ![Static Badge](https://img.shields.io/badge/Dataset-77.8_GB_Parquet-green) ![Static Badge](https://img.shields.io/badge/Network-Ethereum-purple)

## Executive Summary
On-chain analysis of **565.9M+ valid Ethereum transfers (77.8 GB)** across **USDT, USDC, and DAI (2017–2025)** to identify what drives market liquidity:
* **Extreme Pareto Concentration:** Retail (`< $1K`) drives **55.55%** of transactions, but institutional whales (`> $100K`) move **93.44% of total volume ($41.38T)**.
* **Distinct Token Roles:** **USDC** leads institutional volume (**$20.43T**), **USDT** dominates retail reach (**45.47M** wallets), and **DAI** serves automated DeFi vaults (**$427K** avg ticket).
* **Infrastructure Dominance:** Top liquidity senders are smart contracts, exchanges, and treasuries (**Minting, Morpho Blue, Binance, Circle**)—not individual traders.

---

## Tech Stack & Data Pipeline
* **Data Source:** Public [BlockDB Ethereum Stablecoin Transfers](https://huggingface.co/datasets/BlockDB/Stablecoin-Transfers-Ethereum-Cryptocurrency-Data) dataset on Hugging Face (587.8M raw rows).
* **Storage & Engine:** **DuckDB** out-of-core SQL queries over partitioned **Parquet** files (`11GB` RAM limit, vectorized execution).
* **Data Cleaning (`tx_clean`):** Filtered **21M+ zero/null transfers** and normalized `amount_raw` via ERC-20 decimals (`10^6` USDT/USDC; `10^18` DAI).
* **Analytics & Viz:** **SQL** (window functions, approximate quantiles) + **Python** (**Pandas**, **Matplotlib**).

---

## Key Findings

### 1. Volume & Typical Ticket by Stablecoin
**USDC** drives institutional liquidity (**$20.43T**), **USDT** dominates everyday retail volume (**358.28M** transfers; **$588.88** median), and **DAI** serves high-ticket DeFi operations (**$427,302** average vs. **$1,424.33** median).

| Stablecoin | Valid Transfers | Total Volume (USD) | Mean Ticket | Median Ticket | Primary Market Role |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **USDC** | 182.77M | **$20.43T** | $111,793 | $1,000.00 | Regulated institutional & DeFi liquidity |
| **USDT** | **358.28M** | $13.20T | $36,855 | **$588.88** | Everyday retail payments & global transfers |
| **DAI** | 24.91M | $10.64T | **$427,302** | $1,424.33 | Decentralized DeFi vaults & arbitrage |

![Total Transfer Volume by Stablecoin](images/01_total_volume.png)

---

### 2. Capital Concentration: Whales vs. Retail
Segmenting transfers via SQL window functions (`PARTITION BY token`) confirms a strong Pareto distribution: whales (`> $100K`) drive **98.14%** of DAI volume and **94.94%** of USDC, while **USDT** retains the largest mid-tier retail share (**12.27%** in `$1K–$100K` vs. `1.83%` in DAI).

![Whale Volume Concentration](images/02_whale_concentration.png)

---

### 3. Top 5 Institutional Senders (2017–2025)
Tracing top whale senders (`> $100K`) on **Etherscan** confirms that ecosystem liquidity is powered by financial infrastructure—primary minting treasuries, exchanges, and DeFi protocols—rather than individual traders.

| Rank | Sender Address | Entity / Label | Whale Tx (`> $100K`) | Total Volume |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `0x0000...0000` | **Null Address** (Primary Token Minting) | 286,052 | **$2.60T** |
| 2 | `0x6074...04fa` | Institutional Liquidity Router | 17,598 | **$1.65T** |
| 3 | `0xbbbb...ffcb` | **Morpho Blue** (DeFi Lending Protocol) | 202,066 | **$1.45T** |
| 4 | `0x28c6...1d60` | **Binance 14** (CEX Hot Wallet) | 281,884 | **$1.21T** |
| 5 | `0x55fe...44b8` | **Circle Treasury** (USDC Issuer) | 243,447 | **$1.10T** |

---

### 4. Historical User Reach vs. Usage Intensity
Using `APPROX_COUNT_DISTINCT` highlights a clear trade-off: **USDT** leads in mass adoption (**45.47M** unique wallets at **7.88 tx/wallet**), whereas **DAI** shows the highest recurrence (**10.13 tx/wallet** across **2.46M** wallets) due to automated smart contract activity.
![Historical Unique Active Wallets](images/03_unique_wallets.png)
![Historical Unique Active Wallets](images/03_unique_wallets_en.png)

