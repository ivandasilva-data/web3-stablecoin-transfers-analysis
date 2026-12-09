# Ethereum Stablecoin Transfer Activity & Capital Concentration (2017–2025)

![Static Badge](https://img.shields.io/badge/Python-3.12-blue)
 ![Static Badge](https://img.shields.io/badge/SQL-DuckDB-yellow) ![Static Badge](https://img.shields.io/badge/Dataset-77.8_GB_Parquet-green) ![Static Badge](https://img.shields.io/badge/Network-Ethereum-purple)

## Executive Summary
On-chain analysis of **565.9M+ valid Ethereum transfers (77.8 GB)** across **USDT, USDC, and DAI (2017–2025)** to measure transfer activity, capital concentration, and sender address behavior:
* **Extreme Pareto Concentration:** Retail (`< $1K`) drives **55.55%** of transactions, but institutional whales (`> $100K`) move **93.44% of estimated transfer volume ($41.38T)**.
* **Distinct Token Roles:** **USDC** leads estimated volume (**$20.43T**), **USDT** dominates sender address reach (**45.47M** addresses), and **DAI** serves high-ticket DeFi operations (**$427K** avg ticket).
* **Infrastructure Dominance:** Top transfer senders are smart contracts, exchanges, and treasuries (**Morpho Blue, Binance, Circle**), separate from primary token minting (`0x0000...0000`).

---

## Tech Stack & Data Pipeline
* **Data Source:** Public [BlockDB Ethereum Stablecoin Transfers](https://huggingface.co/datasets/BlockDB/Stablecoin-Transfers-Ethereum-Cryptocurrency-Data) dataset on Hugging Face (587.8M raw rows).
* **Storage & Engine:** **DuckDB** out-of-core SQL queries over partitioned **Parquet** files (`11GB` RAM limit, vectorized execution).
* **Data Cleaning (`tx_clean`):** Filtered **21.8M+ zero/null transfers** and normalized `amount_raw` via ERC-20 decimals (`10^6` USDT/USDC; `10^18` DAI), assuming a 1:1 USD parity (`estimated_usd`).
* **Analytics & Viz:** **SQL** (window functions, approximate quantiles via T-Digest) + **Python** (**Pandas**, **Matplotlib**).

---

## Key Findings

### 1. Volume & Typical Ticket by Stablecoin
**USDC** drives the highest estimated transfer volume (**$20.43T**), **USDT** dominates everyday transaction count (**358.28M** transfers; **$588.73** median), and **DAI** serves high-ticket DeFi operations (**$427,302** average vs. **$1,431.79** median).

| Stablecoin | Valid Transfers | Estimated Volume (USD) | Mean Ticket | Median Ticket | Primary Market Role |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **USDC** | 182.77M | **$20.43T** | $111,793 | **$822.53** | Regulated institutional & DeFi transfers |
| **USDT** | **358.28M** | $13.20T | $36,855 | **$588.73** | Everyday retail payments & global transfers |
| **DAI** | 24.91M | $10.64T | **$427,302** | **$1,431.79** | Decentralized DeFi vaults & arbitrage |

![Total Transfer Volume by Stablecoin](Images/01_total_volume.png)

---

### 2. Capital Concentration: Whales vs. Retail
Segmenting transfers via SQL window functions (`PARTITION BY token`) confirms a strong Pareto distribution: whales (`> $100K`) drive **98.14%** of DAI volume and **94.94%** of USDC, while **USDT** retains the largest mid-tier share (**12.27%** in `$1K–$100K` vs. `1.83%` in DAI).

![Whale Volume Concentration](Images/02_whale_concentration.png)

---

### 3. Top 5 Institutional Senders (2017–2025)
Tracing top whale senders (`> $100K`) on **Etherscan** confirms that ecosystem transfer volume is powered by financial infrastructure rather than individual traders. Primary token minting from the **Null Address** (`0x0000...0000`: **$2.60T** across **286,052** whale transfers) was separated from active institutional senders:

| Rank | Sender Address | Entity / Label | Whale Tx (`> $100K`) | Estimated Volume |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `0x6074...04fa` | Institutional Liquidity Router | 17,598 | **$1.65T** |
| 2 | `0xbbbb...ffcb` | **Morpho Blue** (DeFi Lending Protocol) | 202,066 | **$1.45T** |
| 3 | `0x28c6...1d60` | **Binance 14** (CEX Hot Wallet) | 281,884 | **$1.21T** |
| 4 | `0x55fe...44b8` | **Circle Treasury** (USDC Issuer) | 243,447 | **$1.10T** |
| 5 | `0x06cf...f5ef` | Unlabeled Institutional Contract | 11,846 | **$1.02T** |

---

### 4. Historical Sender Reach vs. Usage Intensity
Using `APPROX_COUNT_DISTINCT` on `from_address` (representing unique on-chain accounts/contracts rather than verified individuals) highlights a clear trade-off: **USDT** leads in mass reach (**45.47M** unique sender addresses at **7.88 tx/address**), whereas **DAI** shows the highest recurrence (**10.13 tx/address** across **2.46M** addresses) due to automated smart contract activity.

![Historical Unique Active Wallets](Images/03_unique_wallets.png)



