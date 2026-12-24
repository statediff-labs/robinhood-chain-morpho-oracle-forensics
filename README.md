# Morpho Blue Oracle Forensics — Robinhood Chain (`chainId: 4663`)

> **Scope:** Independent public on-chain forensic audit of all Morpho Blue markets, oracle contracts, and liquidation/borrow flows on **Robinhood Chain** (`chainId: 4663`, Arbitrum Orbit L2) from genesis (`2026-04-30`, public mainnet launch `2026-07-01`) through `2026-12-24 18:40 UTC` (`block 145,842,667`).
> **Data Sources:** Public Morpho GraphQL API (`https://api.morpho.org/graphql`), Robinhood Chain public RPC (`https://rpc.mainnet.chain.robinhood.com`), and on-chain EVM bytecode / storage inspection.

---

## 1. Executive Summary

A full sweep of **916 Morpho Blue markets** and **769 liquidation events** (`695` unique liquidation transactions) on Robinhood Chain confirms:

- **1 Confirmed Real-Asset Atomic Oracle Manipulation Drain (`NOTHING/USDG`):** On `2026-09-04 11:21:07 UTC` (`block 54,225,285`, ~9 weeks after public mainnet launch and `< 60 hours` after the sole major LP supplied `$24,982 USDG`), an unprivileged EOA (`0x7bb1fcbd580d72d530ac32ade6cf2c8d5e1607d6`) exploited a raw Uniswap V4 spot-price oracle (`0x0F932e0fE68B0219820ffcB4C2B1906E29BedacC`) in a **single zero-capital atomic transaction**, realizing **`$23,777.45 USDG` in bad debt** and sweeping **`+$17,800.74 USDG` pure net profit** (reconciled below to `0.000001 USDG`).
- **4 Additional `bad_debt_realized` Markets — All Confirmed Dev/Mock Tests:** Every other realized bad-debt event on Robinhood Chain involves mock tokens (`USDe Mock Token` / `USDG Mock Token` `$24,141` bad debt, fake `USDG 0x8C864e58`) or tiny owner-controlled `setPrice(uint256)` test markets (`$0.02`–`$0.61`).
- **High-Volume `Unknown` / DEX-Oracle Markets Triaged Clean:** The largest active non-Chainlink markets (`wsNET/USDG` `$1M+` TVL / `422` liquidations, `PONS/USDG`, `Index/USDG`, `AI/USDG`, `DELTA/USDG`) use cumulative V2 TWAP (`price0/1CumulativeLast`) or V3 `observe()` TWAP adapters rather than raw spot prices. Their largest liquidations reflect `:00`/`:30` epoch-boundary liquidation races or organic market moves, not pre-liquidation V-shaped pool manipulation.

| Metric | Value |
| :--- | :--- |
| Chain | Robinhood Chain (`chainId: 4663`, ~`104 ms` blocks) |
| Genesis / First Morpho Market / Public Launch | `2026-04-30` / `2026-05-21` / `2026-07-01` |
| Markets Indexed | `916` |
| Morpho Blue Singleton | [`0x9D53d5E3bd5E8d4Cbfa6DB1ca238AEA02E651010`](https://robinhoodchain.blockscout.com/address/0x9D53d5E3bd5E8d4Cbfa6DB1ca238AEA02E651010) |
| Canonical `USDG` (`6` dec) | [`0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168`](https://robinhoodchain.blockscout.com/address/0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168) |
| Total Liquidation Events / Unique Txs Scanned | `769` events / `695` unique txs (100% receipt-audited) |
| Confirmed Real-Asset Atomic Spot-Oracle Exploits | `1` (`NOTHING/USDG`, `$23,777.45` bad debt, `+$17,800.74` net) |

---

## 2. Case Study: `NOTHING/USDG` Atomic Spot-Oracle Drain

### 2.1 Contracts & Entities

| Role | Address / Identifier |
| :--- | :--- |
| **Exploit Transaction** | [`0x414b5b7c832b67dcd0c3f16907c8702ff794ce9dd0b749d0100e7549ba202d49`](https://robinhoodchain.blockscout.com/tx/0x414b5b7c832b67dcd0c3f16907c8702ff794ce9dd0b749d0100e7549ba202d49) (`blk 54,225,285`, `txIdx 1`, `2,847,615` gas) |
| **Attacker EOA** | [`0x7bb1fcbd580d72d530ac32ade6cf2c8d5e1607d6`](https://robinhoodchain.blockscout.com/address/0x7bb1fcbd580d72d530ac32ade6cf2c8d5e1607d6) (`nonce = 4` on RH Chain; `0` prior Morpho txs across all chains) |
| **One-Shot Deployer (`CREATE`)** | [`0xc4837d9d553ebe837914d081ad8ab07d262598dc`](https://robinhoodchain.blockscout.com/address/0xc4837d9d553ebe837914d081ad8ab07d262598dc) |
| **Execution Helper / Borrower / Liquidator** | [`0x70eab84c10dd1c84fc93d751f9e736787a955c1a`](https://robinhoodchain.blockscout.com/address/0x70eab84c10dd1c84fc93d751f9e736787a955c1a) |
| **Morpho Market ID** | `0x071fb8a90e74f8b3ff3f517f581db96875f3b609a4f0f42efa5c158da9f4b0be` (`LLTV = 38.5%`) |
| **Collateral (`NOTHING`, `18` dec)** | [`0x9B52d1C25c002BA6Ff5b68E8F9Ff4f2A27099e8f`](https://robinhoodchain.blockscout.com/address/0x9B52d1C25c002BA6Ff5b68E8F9Ff4f2A27099e8f) |
| **Loan Asset (`USDG`, `6` dec)** | [`0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168`](https://robinhoodchain.blockscout.com/address/0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168) |
| **Vulnerable Oracle (`1,333 B`, `Unknown`)** | [`0x0F932e0fE68B0219820ffcB4C2B1906E29BedacC`](https://robinhoodchain.blockscout.com/address/0x0F932e0fE68B0219820ffcB4C2B1906E29BedacC) |
| **Uniswap V4 `PoolManager`** | [`0x8366a39cc670b4001a1121b8f6a443a643e40951`](https://robinhoodchain.blockscout.com/address/0x8366a39cc670b4001a1121b8f6a443a643e40951) |
| **Uniswap V4 `PoolId` (`USDG/NOTHING`)** | `0x75a59aee86b2193f53399b8327f48d55027f41ce6668865803ee6c29fcb21656` |
| **Uniswap V4 Hook / Fee Recipient** | [`0xb1a660b86c85561263de93cb9aa534c46a5d0044`](https://robinhoodchain.blockscout.com/address/0xb1a660b86c85561263de93cb9aa534c46a5d0044) / [`0x2e1dbe152e27438732389c4a4a66e92841c8a1ee`](https://robinhoodchain.blockscout.com/address/0x2e1dbe152e27438732389c4a4a66e92841c8a1ee) |
| **Primary Victim LP** | [`0x3c46e2EB814EDc853a0Da8F22DB7b6E593084f2d`](https://robinhoodchain.blockscout.com/address/0x3c46e2EB814EDc853a0Da8F22DB7b6E593084f2d) |

### 2.2 Root Cause & Pre-Attack Timeline

Bytecode and storage inspection of oracle `0x0F932e0fE68B0219820ffcB4C2B1906E29BedacC` confirms it stores the Uniswap V4 `PoolManager` (`0x8366a39c...`, getter `0xdc4c90d3`) and exact `USDG/NOTHING` `PoolId` (`0x75a59aee...`, getter `0x3e0dc34e`), returning the **instantaneous spot price** directly from the pool with zero TWAP window or manipulation resistance.

| Timestamp (UTC) | Block | Event |
| :--- | ---: | :--- |
| `2026-09-01 22:48:16` | — | `NOTHING/USDG` market created (`38.5%` LLTV, spot UniV4 oracle `0x0F932e0f`) |
| `2026-09-01 23:22:03` | `52,107,295` | Victim LP `0x3c46e2EB` supplies **`24,982.00 USDG`** ([`0xfe68e2be...`](https://robinhoodchain.blockscout.com/tx/0xfe68e2bec3cdf661d5d4ab935b9640a8b24c1fdd4005302d45a51979b3e7cd9a)) |
| `2026-09-04 11:15:35` | `54,222,011` | Last organic swap before exploit: `tick 279,310` → **`$0.7419 / NOTHING`** ([`0xa34aaa15...`](https://robinhoodchain.blockscout.com/tx/0xa34aaa1500d3a0c63fdf2a60da47073832a9aa286635f2faebf169248dd75fad)) |
| `2026-09-04 11:21:07` | `54,225,285` | **Atomic exploit executes (`+59.98h` after LP deposit)** — `$24,691.90 USDG` drained, `$23,777.45` bad debt realized, `+$17,800.74` net profit swept |
| `2026-09-04 11:21:09` | `54,225,300` | `+15` blocks (`+2s`) later: arbitrageur sells `1,029.61 NOTHING` for `$810.30 USDG`, restoring `tick 278,897` (**`$0.7731`**) ([`0x497fef92...`](https://robinhoodchain.blockscout.com/tx/0x497fef9201d3dd1ed9f747ba4d19b7a4a7ff332231cb24f1af6ac9f465d69906)) |

### 2.3 Atomic Execution Flow (`blk 54,225,285`)

```mermaid
flowchart LR
    A["1. UniV4 Flash Lock\n(0 upfront capital)"] --> B["2. 5x Pump Swaps\n-34,750 USDG -> +20,600 NOTHING\n$0.74 -> $3.56 (4.8x)"]
    B --> C["3. Morpho Supply + Borrow\nSupply 20,600 NOTHING (~$73.4k spot)\nBorrow +$24,691.90 USDG"]
    C --> D["4. Crash Swap\nDump 131,840 NOTHING\n$3.56 -> $0.051 (70x drop)"]
    D --> E["5. Self-Liquidate\nRepay $914.45 USDG\nSeize 20,600 NOTHING\nSocialize $23,777.45 Bad Debt"]
    E --> F["6. Rewind & Settle\nBuy back 111,240 NOTHING\nSettle 20,600 NOTHING + $5,976.71 USDG\nSweep +$17,800.74 USDG Profit"]
```

### 2.4 Step-by-Step On-Chain Ledger & Exact Accounting Reconciliation

All token deltas occur inside Uniswap V4's singleton `PoolManager` flash-accounting callback (`unlock`), requiring zero upfront capital beyond gas. Hook `0xb1a660b8` takes a `3%` buy-side fee (in `NOTHING` / `USDG`) and a `6%` sell-side fee (in `USDG`) routed to `0x2e1dbe15`.

| Step | Log Index | Action | Pool Tick | Spot `NOTHING` Price | `USDG` Delta | `NOTHING` Delta | Hook Fee (`0x2e1dbe15`) |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| Pre | — | Prior block (`54,222,011`) | `279,310` | `$0.7419` | — | — | — |
| 1a | `[2–4]` | UniV4 Pump Swap #1 | `264,835` | `$3.1545` | `-31,000.000000` | `+20,128.405052` | `603.852152 NOTHING` (`3%`) |
| 1b | `[5–7]` | UniV4 Pump Swap #2 | `264,751` | `$3.1809` | `-250.000000` | `+78.211228` | `2.346337 NOTHING` (`3%`) |
| 1c | `[8–10]` | UniV4 Pump Swap #3 | `264,586` | `$3.2340` | `-500.000000` | `+154.488909` | `4.634667 NOTHING` (`3%`) |
| 1d | `[11–13]` | UniV4 Pump Swap #4 | `264,259` | `$3.3415` | `-1,000.000000` | `+301.463083` | `9.043892 NOTHING` (`3%`) |
| 1e | `[14–16]` | UniV4 Pump Swap #5 | `263,620` | **`$3.5617`** | `-2,000.000000` | `+574.519481` | `17.235584 NOTHING` (`3%`) |
| 2 | `[17–20]` | Take & `Morpho.supplyCollateral` | `263,620` | `$3.5617` | `0.000000` | `20,599.975121` → Morpho | — |
| 3 | `[21–22]` | `Morpho.borrow` | `263,620` | `$3.5617` | **`+24,691.895554`** | `0.000000` | — |
| 4 | `[23–25]` | UniV4 Crash Swap #6 | `306,075` | **`$0.0510`** | `+55,807.245354` | `-131,839.840773` | `3,348.434721 USDG` (`6%`) |
| 5 | `[27–29]` | `Morpho.liquidate` (Self) | `306,075` | `$0.0444` (eff.) | `-914.446103` | `+20,599.975121` ← Morpho | `23,777.449452 USDG` bad debt |
| 6 | `[30–32]` | UniV4 Rewind Swap #7 | `278,360` | `$0.8157` | `-22,995.647067` | `+111,239.865652` | `689.869412 USDG` (`3%`) |
| 7 | `[33–34]` | Settle UniV4 `PoolManager` | `278,360` | `$0.8157` | `-5,976.705846` | `-20,599.975121` | Exact zero-balance close |
| 8 | `[35]` | **Sweep Profit → `0x7bb1fcbd`** | `278,360` | `$0.8157` | **`+17,800.743605`** | `0.000000` | **Exact net PnL** |

**Exact Micro-Cent & Oracle Spot-Price Proof:**
- **Raw Spot Oracle Proof (`LIF = 1.15` for `38.5%` LLTV):** Immediately after Swap #6, the UniV4 pool `sqrtPriceX96` implied `$0.051049 / NOTHING`. Dividing by Morpho Blue's `38.5%` LLTV liquidation incentive factor (`min(1.15, 1 / (1 - 0.3 * (1 - 0.385))) = 1.15`) gives `$0.051049 / 1.15 = $0.044391`, matching the actual liquidation execution price (`914.446103 / 20,599.975121 = $0.044391`) to six decimal places.
- **UniV4 `NOTHING` balance:** `131,839.840773` (sold in #6) `- 111,239.865652` (bought in #7) `= 20,599.975121` owed → repaid by log `[33]` using the exact `20,599.975121` recovered from Morpho self-liquidation.
- **UniV4 `USDG` balance:** `-34,750.000000` (#1–#5) `+ (55,807.245354 - 3,348.434721)` (#6 net of 6% fee) `- (22,995.647067 + 689.869412)` (#7 incl. 3% fee) `= -5,976.705846` owed → settled in log `[34]`.
- **Attacker `USDG` net profit:** `+24,691.895554` (borrowed) `- 914.446103` (self-liq) `- 5,976.705846` (UniV4 settlement) `= +17,800.743605 USDG` → matches log `[35]` (`0x70eab84c -> 0x7bb1fcbd`) to the last `10^-6 USDG`.

---

## 3. Complete Robinhood Chain Triage (False Positives Ruled Out)

For detector calibration, every other anomalous bad-debt or `Unknown`/DEX-oracle market on Robinhood Chain was audited directly via bytecode/storage and surrounding-block swap windows:

| Market | Oracle (`Type`) | Headline Signal | Forensic Verdict |
| :--- | :--- | :--- | :--- |
| **`NOTHING/USDG`** | `0x0F932e0f` (`Unknown`, `1,333 B`) | `$23,777.45` bad debt (`2026-09-04`) | **CONFIRMED EXPLOIT** — Raw UniV4 `PoolManager` spot oracle drained atomically for `+$17,800.74` net. |
| **`USDe/USDG`** | `0x976D5b2E` (`ChainlinkOracleV2`) | `$24,141.63` bad debt (`2026-09-30`, `px = 0.3567`) | **Mock Token Test** — Assets are `"USDe Mock Token"` (`0x9B71...`) / `"USDG Mock Token"` (`0x6724...`). |
| **`WETH/USDG`** | `0x20925300` (`Unknown`, `165 B`) | `190.8M` bad debt (`2026-11-11`) | **Mock Token / Dev Test** — Non-canonical `USDG` (`0x8C864e58`) + permissionless `setPrice(uint256)` (`0x91b7f5ed`). |
| **`WETH/USDG` & `spUSDG/USDG`** | `0x13EA8d09` (`Unknown`, `296 B`) | `$0.61` & `$0.02` bad debt (`2026-08-03..05`) | **Owner Dev Test** — Mutable `setPrice(uint256)` oracle where `owner() == liquidator == 0xbabf9877`. |
| **`wsNET/USDG`** | `0xCDE95990` (`Unknown`, `1,550 B`) | `$1M+` TVL, `422` liqs (`$676K` repaid) from `2026-07-27` (`3.5` wks post-launch); exact `:00`/`:30` bursts | **Clean / Epoch TWAP Races** — Oracle delegates to V2 cumulative TWAP `0x929631b3` (`price0/1CumulativeLast` + `getReserves()` on V2 pair `0x59f95461`). Surrounding-block scans around `2026-07-27` (`blk 20,882,493`, `20,896,263`, `20,918,199`) and `2026-09-19 04:00:00` (`blk 66,779,826`, `$29.1K` liq, [`0x1587ff36...`](https://robinhoodchain.blockscout.com/tx/0x1587ff36a749248565802c6d90ac296def2aec833266e66a4a66fc98e8b7d32b)) show competing liquidators spamming the `:00`/`:30` tick, followed by collateral dumps and instant arb backruns — no pre-liquidation V-shaped push. |
| **`PONS/USDG`, `Index/USDG`, `AI/USDG`, `DELTA/USDG`** | `0x935cEeB0`, `0xecbaB344`, `0x161F8693`, `0x2451b594` (`ChainlinkOracleV2`) | Underlying `BASE_FEED_1` description: `"Uniswap V3 Pool Price in USD"` | **TWAP Adapter (Clean)** — Bytecode uses `observe()` (`0x883bdbfd`), not raw `slot0()`. Surrounding `[-4,000..+1,200]` blocks around `PONS` largest liquidation (`$17.0K`, `2026-10-31`, `blk 102,255,550`, [`0x1dd17482...`](https://robinhoodchain.blockscout.com/tx/0x1dd17482bafb1d9783a0ff049d2732bc604cff64e32ce15d57fa1829f47984f2)) moved only `19` ticks (`0.19%`). Still worth monitoring for multi-block TWAP pushes if liquidity thins. |
| **`CASHCAT/USDG` (`Jul 10`), `PONS` (`Sep 28`), `AI` (`Oct 18`)** | `0x1bc8eDC4`, `0x9ff810F0`, `0x66E5882A` (`ChainlinkOracleV2`) | Early `2026-07-10` liqs (`9` days post-launch), `$206K` early `CASHCAT` borrows | **Custom Push Feeds** — EIP-1967 proxy feeds (`0x1afe6bf9`, `0xd5e344d6`, `0xaf816924`, `4,724 B` impls) all owned by `0x0f52ee9c...` (no DEX `slot0`/`observe`/`getReserves` calls). |
| **`NVDA/USDG` & `USDe/USDG`** | `0xED29D310` (`$418K` liqs), `0xE64849bd` (`$250K` liq) | Large single liquidations (`$249K`, `$168K`, `$250K`) | **Organic** — `NVDA` uses Chainlink `RHNVDA / USD` (`0x379ec4f7` / `0xcf169363`); `USDe` uses a fixed `1.0` oracle (`0xE64849bd`). |

---

## 4. Recommended Detection Heuristics (Cross-Chain Morpho Blue)

To catch both **atomic spot-oracle drains** (like `NOTHING/USDG`) and **multi-block / cross-venue manipulation** without drowning in mock-token or TWAP-epoch false positives:

1. **Canonical Asset Filter First:** Restrict alerts to canonical stablecoin / blue-chip loan assets per chain (e.g., `USDG 0x5fc5360D` on RH Chain) — mock-token markets (`USDe Mock Token`, fake `USDG`) account for the majority of raw `badDebtAssets > 0` noise on new chains.
2. **Atomic Same-Tx Signature (100% Precision):** Flag any transaction containing:
   - `Swap(V2|V3|V4|Aero)` **before** `Morpho.Borrow` **and** `Swap` **after** `Morpho.Borrow`, **or**
   - `Swap` **before** `Morpho.Liquidate` (normal liquidators swap *after* seizing collateral, inside the liquidation callback), **or**
   - `SupplyCollateral` + `Borrow` + `Liquidate` on the same `marketId` in the same tx.
3. **Bytecode Oracle Risk Tagger (Proactive):** On every `CreateMarket` event with `oracle != address(0)` and `TVL > $1K`, inspect oracle bytecode (and `BASE_FEED_1` / `QUOTE_FEED_1` on `ChainlinkOracleV2` wrappers) for high-risk selectors:
   - **Critical (single-tx manipulable):** `slot0()` (`0x3850c7bd`), `getSlot0()` (`0xc815729d`), `extsload()` (`0xfa6793d5`) without `observe()`, raw `getReserves()` (`0x0902f1ac`) without `price0CumulativeLast()`, `setPrice()` (`0x91b7f5ed`), or unprotected ERC-4626 `convertToAssets()` (`0x07a2d13a`).
   - **Watchlist (multi-block manipulable):** `observe()` (`0x883bdbfd`) or V2 cumulative TWAP adapters backed by thin pools (`< 10×` market borrow cap), plus 24/5 equity Chainlink feeds (`RHNVDA`, etc.) during weekend/off-hours gaps.
4. **Multi-Block V-Shaped Price Anomaly Detector:** For every `Liquidate` or large `Borrow` on DEX-oracle or thin-CEX markets, compare the pool/CEX price at `[t - W, t, t + W]` (`W ∈ {5s, 60s, 15m}`):
   - Flag **forced-liquidation pushes** where `price(t) / price(t - W) < 0.95` **and** `price(t + W) / price(t) > 1.04`, weighted by whether the pre-liquidation seller and post-liquidation buyer (or liquidator) share funding/EOA/contract links.
   - Distinguish from **organic liquidation cascades** (like `wsNET` `blk 66,779,826`) by requiring the downward move to **precede** the `Liquidate` tx rather than occur inside/after it.
