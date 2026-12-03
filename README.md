# Crypto Price

A compact Kilroy webwidget showing the current price of a cryptocurrency pair from a configured CCXT exchange account. Its gold-style display fits roughly 300 x 200 pixels and includes the symbol, last-traded price, exchange, quote currency, bid, ask, 24-hour percentage change, and last successful update time.

## Usage

Launch through Kilroy or the Groups linkshare agent:

```text
/kilroypublic/webwidgets/crypto_price/index.html?{{bootstrap_args}}
```

The defaults are Coinbase, BTC/USD, and a 60-second refresh interval. The exchange must be configured on the serving Kilroy instance, with any account/API configuration required by kilroy.exchanges. The pair must be supported by that exchange. Credentials stay on the server.

Open the gear icon beside Refresh to change settings:

- **Exchange:** Coinbase, Kraken, or **Other...** to enter another configured CCXT exchange ID, such as `bitstamp`.
- **Currency pair:** a CCXT spot pair such as `BTC/USD` or `ETH/USDC`. Lowercase and dash-separated pairs are normalized.
- **Update every (seconds):** a whole number from **20** through **3600**. Defaults to **60**.

Apply saves settings through the WebWidget SDK, closes the modal, and fetches immediately. Subsequent requests are scheduled at the selected interval after each request finishes; requests do not overlap. Refresh fetches manually. Closing the widget cancels polling and any pending request. In short windows the settings modal scrolls independently.

If an update fails, the last successful price and timestamp remain visible, with an error indicator and message. Bid, ask, or percentage values not provided by the exchange display as `--`. The main price uses CCXT's `last` field, not a bid/ask estimate.

The arrow beside the price is green/up when the current price exceeds the arithmetic average of earlier successful samples from the preceding hour, and red/down when below it. A neutral dash means the price equals that average or no previous sample is available. Hover over the indicator for the comparison average and sample count. The current price is added after comparison; failed requests do not add samples. Samples expire by timestamp rather than a fixed count, so changing refresh frequency preserves a true one-hour window. At a steady cadence this is approximately 180 samples at 20 seconds or 60 at 60 seconds; manual refreshes also contribute. The indicator describes the sampled average, not the exchange's 24-hour percentage change.

One SDK storage entry (`crypto_price_history`) holds the current market identity and its timestamped samples. Each successful quote saves the updated history. On reload, valid preceding-hour samples are restored before the first request, including the latest saved price, update time, and movement indicator. Expired, future-dated, malformed, or mismatched-market samples are discarded. Changing the exchange or pair clears both in-memory and stored history, including when a URL selects a different market. Returning to an earlier market starts fresh; there is no per-market archive. Changing only refresh frequency retains history. Sampling does not continue while the widget is closed. Persistence is scoped to the widget's SDK storage, so a newly launched instance or a different device may have separate history. Storage failures leave the widget operating with in-memory history and log a warning.

## URL Arguments

Optional widget-specific search arguments:

| Argument | Meaning | Default without saved settings |
| --- | --- | --- |
| `ticker` | Currency pair, for example `ETH/USD` | `BTC/USD` |
| `exchange` | Configured CCXT exchange ID, for example `kraken` or `bitstamp` | `coinbase` |

Each supplied argument overrides that field in saved settings for the launch. Omitted arguments retain saved values or defaults. Applying the modal saves the current settings; URL arguments are reapplied on reload. Refresh frequency is configured in the modal, not through a URL argument. Invalid supplied values show an initialization error instead of silently selecting a different market. A custom exchange supplied by URL selects **Other...** and fills its name in the modal.

Example for linkshare:

```text
/kilroypublic/webwidgets/crypto_price/index.html?ticker=ETH%2FUSD&exchange=kraken&{{bootstrap_args}}
```

When an AI launches through `open_url_in_webwidget`, pass `ticker` and `exchange` using its `additional_search_args` parameter; the tool supplies bootstrap arguments. Do not invent `alias` or `group_name` values. Direct browser launches without Kilroy's bootstrap context show a configuration error.

## Pricing And Access

The widget POSTs to the path-only URL:

```text
/api/v1/pd/webhook_sync/API_TOKEN/kilroy.exchanges.webhooks/get_price
```

The request includes `args[0].text` containing JSON with `ticker` and `exchange`, plus `targs` containing the exchange override. Kilroy resolves the configured exchange and fetches a CCXT ticker server-side. The relative path uses the serving host, so remote browsers do not contact `localhost` or exchanges directly. The serving instance must have the exchanges webhooks process diagram running and permit the authenticated pricing request.

The widget uses the canonical SDK at `/apps/kilroy.utils/lib/kilroy/js/webwidget_sdk.js` for lifecycle, focus, and saved settings. It does not publish or subscribe to swarm messages. Its manifest declares `swarm: "none"` and `audience: "owner"`; access enforcement belongs to the hosting Kilroy system. Native phone hosts that cannot reach the REST endpoint need a host-supported HTTP route; SDK availability alone does not provide pricing REST access.

Files: `index.html` contains the UI and logic; `kilroy-widget.json` supplies catalog metadata.