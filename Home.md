Welcome to # WEWESWAP Whitepaper V1 😎

## Introduction

**Tagline:** WEWE love the yields

**Objective:** To introduce WEWESwap's innovative approach to liquidity provision with WAMMv1, focusing on simplicity, passive management, and consistent stablecoin yields.

## Strategy

- **Deployment:** WEWESwap.com as a trial run with WAMMv1.
- **Initial Pool:** WEWE-WETH
- **Expansion:** USDT, and other memecoins.

## Overview

### Goals of WAMMv1

- **Simple UX:** Easy for users to enter/leave.
- **Passive UX:** No active management required.
- **Consistent Yield:** Paid in stablecoins (USD).

### Key Concept

**LP Position Perception:** Transforming LP positions from asset-heavy to yield-generating working assets.

## Problems with Existing AMM Designs

### UniV1/UniV2 AMM (CP)

- Passive LP but not capital-efficient.
- Yield accrued in the pool itself in multiple assets.

### UniV3/UniV4 AMM (CLAMM)

- Increased capital efficiency but with higher UX complexity.
- **Challenges:** Multiple assets, price ranges, and active management.

### Key Issues

- Complexity in asset management and decision-making.
- Inefficiency and poor user experience for retail investors.

## Solution

### Key Features

- **Easy Entry:** Single asset entry via ZAP.
- **Simple Pool Selection:** Avoiding decision paralysis.
- **Yield Accrual:** Outside of pools, paid in USDC.
- **Auto-Rebalancing:** Passive management with automatic rebalancing.

### Pool Types and Characteristics

- **STABLE:** e.g., USDT-USDC
  - **Target Range:** +/- 1%
  - **Fees:** 5bps

- **BLUE-CHIP:** e.g., WETH-USDC
  - **Target Range:** +/- 10%
  - **Fees:** 30bps

- **SMALL-CAP:** e.g., WEWE-USDC
  - **Target Range:** +/- 50%
  - **Fees:** 100bps

### LP Ownership in Pool

#### Mechanics

- **Ownership:** Users receive units of the total LP for the pool.
- **Liquidity Manager (LM) Contract:** Manages LP positions and ownership distribution.

#### Auto-Rebalancer Bot

- **Function:** Rebalances bands when out of range.
- **Fee Structure:** Up to 10bps for rebalancing.

### Liquidity Bands

#### Definitions

- **StablePool:** 1% Range
- **Blue-Chip:** 10% Range
- **Small-Cap:** 50% Range

#### Bands and Ranges

- **StablePool:**
  - **Narrow:** 0.996 - 1.004
  - **Mid:** 0.99 - 1.01
  - **Wide:** 0.983 - 1.017

- **Blue-Chip:**
  - **Narrow:** 0.96 - 1.04
  - **Mid:** 0.9 - 1.1
  - **Wide:** 0.83 - 1.17

- **Small-Cap:**
  - **Narrow:** 0.8 - 1.2
  - **Mid:** 0.5 - 1.5
  - **Wide:** 0.3 - 1.7

## Yield and Fees

### Yield Accrual

- **Currency:** USDC.
- **Claiming:** Users can claim USDC yield at any time.

### Fee Management

- **Fee0:** USDC
- **Fee1:** Regularly swapped
- **Consolidation:** 5bps fee for consolidation calls.

## Subsidies

### CHAOS Points

- **Purpose:** Bootstrap liquidity.
- **Mechanism:** Points token redeemable via the LM Contract.
- **Decay Function:** Gradual reduction of issuance over time.

## Withdrawal

- **Process:** Users withdraw based on ownership units, converted to one asset if requested.

## Tokenized Vaults

### Considerations

- **DeFi Composability:** Tokenized contracts facilitate lending.
- **Future:** Tokenization for WAMMv2, not WAMMv1.

## Implementation

### Components

- **LM Factory:** Generates LM contracts and holds master parameters.
- **LM Contract:** Manages LP positions and liquidity.
- **Subsidy Farming Contract:** Manages subsidy tokens.

### Infra

- **Kyber Zap Aggregator:** Facilitates liquidity ZAP into LM Contracts.
- **Krystal ALM Bot:** Re-balances liquidity.
- **Uniswap V3:** Wrapped with fees swapped to USDC.

## Frontend Interface

- **Features:** Migrate, Pool, Swap, Earn.

# WEWESwap (WAMMv1) offers a user-friendly, passive AMM solution with concentrated liquidity, automatic rebalancing, and consistent USDC yield.

Join us today! https://linktr.ee/weweonbase