---
name: crypto-heat-index-oracle
description: Compute a cryptocurrency heat index from CoinGecko data — price change, trading volume, and trending score combined into one sentiment number. Node.js script plus SDK, built as an oracle program. Use when asked for a quick crypto sentiment/heat reading, to rank coins by market heat, or to feed a sentiment value into another tool.
---

# Crypto Heat Index Oracle

A Node.js oracle script that fetches cryptocurrency data from CoinGecko and calculates a heat index from price change, trading volume, and a trending score. Originally submitted as an Oracle Program for SEDA's Incentivized Testnet to provide crypto sentiment data.

## When to use

- Getting a one-number sentiment read on a coin (e.g. Ethereum)
- Ranking a watchlist by market heat before deeper analysis
- Feeding a sentiment signal into a bot, dashboard, or oracle pipeline

## Usage

npm install, then node index.js. sdk.js exposes the heat-index calculation for reuse in other Node.js code; sample.json shows the output shape.

## Rules

- The heat index is a sentiment signal, not a price prediction; never present it as financial advice.
- Report the inputs (price change, volume, trending score) alongside the index so the number can be sanity-checked.
- CoinGecko rate limits apply; cache responses instead of hammering the API.
