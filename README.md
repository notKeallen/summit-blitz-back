# Summit Blitz backend

The API and price engine of **Summit Blitz**, a demo platform for short trades. Pick a market, say up or down, choose how long, and the trade settles at the displayed price when the time runs out. Every balance is demo money with no value.

Built by **Nemanja Maslaković** (team lead and software architect) and a small team.

**The source code is private.** I am glad to walk you through it on a call: [nemanja-maslakovic.vercel.app](https://nemanja-maslakovic.vercel.app)

![The Summit Blitz terminal: Bitcoin candles with an open trade marked on the chart](images/blitz-desktop.jpg)

**Stack:** TypeScript · Node.js 24 · Fastify 5 · PostgreSQL · Drizzle ORM · Zod · WebSockets · Vitest

## What it does

- **Five ways to trade.** Fixed Time, Flex, InZone, Quickler, and Forex positions with a multiplier, stop loss and take profit.
- **Live prices from six sources.** Alpaca, Finnhub, Binance, Hyperliquid, Bitget and Ostium, each behind the same adapter with its own market hours.
- **One displayed price.** Trades open and settle at the same price the user sees.
- **Settlement that survives a restart.** Open trades settle on the tick after they expire. With no live price at expiry, the stake goes back and the reason is written on the trade.
- **A ledger, not a balance column.** Every movement is an entry in whole cents.

## The rest of the platform

- [Web terminal](https://github.com/notKeallen/summit-blitz-front)
