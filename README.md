# Ethereum Stablecoin Transfer Activity & Capital Concentration (2017–2025)

![Static Badge](https://img.shields.io/badge/Python-3.12-blue)
 ![Static Badge](https://img.shields.io/badge/SQL-DuckDB-yellow) ![Static Badge](https://img.shields.io/badge/Dataset-77.8_GB_Parquet-green) ![Static Badge](https://img.shields.io/badge/Network-Ethereum-purple)

I analyzed **565.9 million valid transfers** of USDT, USDC, and DAI on Ethereum (2017–2025) to understand how volume, transaction sizes, and sender activity differ across the three largest stablecoins:

* **Large transfers dominate dollar volume:** Transfers over $100K account for **93.44%** of all estimated value moved ($41.38T), whereas small transfers under $1K make up **55.55%** of transaction count.
* **Each stablecoin serves a distinct pattern:** USDC moved the most estimated value ($20.43T), USDT reached the most unique sender addresses (45.47M), and DAI had the largest average transfer size ($427K).
* **Infrastructure drives the largest flows:** Excluding primary token minting (`0x0000...0000`), the top 5 high-value sender addresses are smart contracts, Binance, and Circle—not individual traders.

---

## Key Findings

### 1. Volume & Typical Transfer Size by Token
USDC leads in total estimated transfer volume ($20.43T), USDT leads in transaction count (358.28M transfers with a $588.14 median), and DAI exhibits the highest average ticket ($427,302 vs. a $1,429.77 median).

| Stablecoin | Valid Transfers | Estimated Volume (USD) | Mean Ticket | Median Ticket |
| :--- | :---: | :---: | :---: | :---: |
| **USDC** | 182.77M | $20.43T | $111,793 | $827.37 |
| **USDT** | 358.28M | $13.20T | $36,855 | $588.14 |
| **DAI** | 24.91M | $10.64T | $427,302 | $1,429.77 |

![Total Transfer Volume by Stablecoin](Images/01_total_volume.png)

---

### 2. Share of Volume Driven by Large Transfers (> $100K)
Large transfers (> $100K) drive 98.14% of DAI volume and 94.94% of USDC volume, while USDT retains the largest mid-tier share (12.27% in $1K–$100K vs. 1.83% in DAI).

![Large-Transfer Volume Concentration](Images/02_large_transfer_concentration.png)

---

### 3. Top 5 Sender Addresses by Large-Transfer Volume (> $100K)
Primary token minting from the Null Address (`0x0000...0000`: $2.60T across 286,052 transfers) was separated from active senders. Tracing the remaining top senders on Etherscan confirms that high-value volume is concentrated in smart contracts and exchange infrastructure:

| Rank | Sender Address | Etherscan Label / Type | Large Tx (> $100K) | Estimated Volume |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `0x6074...04fa` | Unlabeled Smart Contract | 17,598 | $1.65T |
| 2 | `0xbbbb...ffcb` | [Morpho Blue](https://etherscan.io/address/0xbbbbbbbbbb9cc5e90e3b3af64bdaf62c37eeffcb) (DeFi Lending Protocol) | 202,066 | $1.45T |
| 3 | `0x28c6...1d60` | [Binance 14](https://etherscan.io/address/0x28c6c06298d514db089934071355e5743bf21d60) (CEX Hot Wallet) | 281,884 | $1.21T |
| 4 | `0x55fe...44b8` | [Circle Treasury](https://etherscan.io/address/0x55fe002aeff02f77364de339a1292923a15844b8) (USDC Issuer) | 243,447 | $1.10T |
| 5 | `0x06cf...f5ef` | Unlabeled Smart Contract | 11,846 | $1.02T |

---

### 4. Unique Sender Addresses vs. Repeat Activity
USDT leads in sender address reach with 45.47M unique sender addresses (7.88 tx/address), whereas DAI shows the highest repeat activity at 10.13 tx/address across 2.46M addresses.

![Historical Unique Sender Addresses](Images/03_unique_senders.png)

---

## Tech Stack & Data Pipeline
* **Data Source:** Public [BlockDB Ethereum Stablecoin Transfers](https://huggingface.co/datasets/BlockDB/Stablecoin-Transfers-Ethereum-Cryptocurrency-Data) dataset on Hugging Face (587.8M raw rows, 77.8 GB Parquet).
* **Processing Engine:** DuckDB out-of-core SQL queries over partitioned Parquet files (`11GB` RAM limit, vectorized execution).
* **Data Cleaning (`tx_clean`):** Filtered 21.8M+ zero/null transfers and normalized `amount_raw` via ERC-20 decimals (`10^6` for USDT/USDC; `10^18` for DAI) using exact 38-digit integer casting (`DECIMAL(38, 0)`), assuming a 1:1 USD parity (`estimated_usd`).
* **Analytics & Visualization:** SQL (window functions, approximate quantiles) and Python (Pandas, Matplotlib).

---

## Methodological Limitations
* **Gross Volume vs. Net Liquidity:** Metrics measure gross on-chain transfer volume; funds moving across multiple contracts or internal routers are counted per transfer event and do not represent net capital inflows.
* **1:1 USD Parity Assumption:** Token amounts assume a constant `1 token = $1.00 USD` peg (`estimated_usd`), without historical tick-by-tick depeg adjustments.
* **Address-Level Granularity:** Unique counts (`from_address`) reflect distinct on-chain accounts and smart contracts rather than verified human individuals.
* **Approximate Quantiles:** Medians and distinct address counts use DuckDB's probabilistic algorithms (`APPROX_QUANTILE` via T-Digest and `APPROX_COUNT_DISTINCT` via HyperLogLog) for memory efficiency across 565.9M+ rows.

---

## How to Reproduce
1. Clone this repository and install dependencies: `pip install -r requirements.txt`
2. Download the Parquet partitions from the [BlockDB Hugging Face Dataset](https://huggingface.co/datasets/BlockDB/Stablecoin-Transfers-Ethereum-Cryptocurrency-Data) into a local `data/` directory.
3. Update `DATA_PATH` in the first code cell of `stablecoin_analysis.ipynb` if stored in a custom folder, then run all cells sequentially.






