# Signal Atlas

A single-file browser market dashboard and paper-trading project. It combines world news, market data and explained signals in one view.

**Current version: 4.10.12**

## Features

- World map with news for nine cities
- News radar with source status and explained signals
- Paper-trading portfolio with risk limits and SPY comparison
- Trading view with candlestick charts and a demo using sample prices
- Stored daily values for international indices and a searchable stock directory

## Run locally

Download `index.html` and open it in a browser. The interface is in German.

Some news sources block direct browser access, so not every source may load. The optional local data service is not part of this repository.

## Market data and credentials

Live market data requires a Finnhub API token entered through the app's local interface. Never hard-code or commit API tokens or other secrets.

## Scope

This repository contains a simulated portfolio workflow. It does not include a brokerage connection or real-money order execution. No profitability of the strategy has been shown, and nothing here is investment advice.

## License

MIT. See [LICENSE](LICENSE).
