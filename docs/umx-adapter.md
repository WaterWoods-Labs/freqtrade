# UMX adapter

This guide describes the implemented UMX adapter contract. It translates UMX REST APIs into
Freqtrade's native exchange interface; it is not a copy of the exchange's API manual.
Branch, CI, and release procedures are in [UMX maintenance](umx-maintenance.md).

Maker-specific options are opt-in: `exchange.umx_strict_ohlcv=true` disables missing-candle
filling, including when merging cached candles, and excludes unfinished price candles even
when a caller requests partial candles. Finality is judged at the request start time, not
the later processing time. A just-closed candle with no newer candle is withheld for the
upstream grace period (15 seconds by default, capped at half the timeframe); older completed
candles are retained even when UMX omits periods without trades. Funding-rate records are
always final and are not dropped by this rule;
`exchange.umx_leverage_readonly=true` checks that symbol leverage is already 1x without
setting it; `exchange.umx_public_request_interval=0.2` spaces public GET starts across
the synchronous/asynchronous clients in one process. Private requests bypass that public
queue so account/exit operations do not sit behind warmup reads. This is not a shared
IP-wide limiter across processes. A filled minimum whole contract permits cancellation
of its unfilled remainder without applying the extra entry reserve. These changes do
not by themselves guarantee timely signals or prove live fills. Version 3 also adds the
position-bound stop transport described below; its live exchange acceptance is pending.
`exchange.umx_entry_stoploss=-0.03` attaches a last-price market stop to every non-reduce-only
PO or limit-IOC perpetual entry. `exchange.umx_order_read_only=true` blocks every non-GET request before
HTTP transport. Unapproved `UMXChanB1S1Maker` configurations force that read-only setting after
generic client overrides; they may be deployed STOPPED without enabling account writes.

Triggered TPSL orders with `partially_canceled` status are reconciled through a unique
market execution in the bounded fill-history window. The execution must be reduce-only,
canceled, match the stop's requested quantity and direction, and report the same partial
fill as the history. Freqtrade records that fill and recreates protection for the remaining
position. Missing, ambiguous, or inconsistent execution evidence remains an error.

Perpetual order and fill quantities are converted from contracts using decimal arithmetic.
When an open trade is recalculated, whole-contract fills recorded by older versions are
also recognized. A one-contract remainder stays open until the final fill. For an already
closed database trade with a residual exchange position, verify current positions, orders,
and fills before reconciling the account. The position check still blocks trading on a mismatch.

## Supported integration

| Capability | Adapter behavior |
| --- | --- |
| Spot | `trading_mode=spot`; unleveraged orders, for example `BTC/USDT`. |
| Linear perpetual futures | `trading_mode=futures`, `margin_mode=cross`; USDT settlement, for example `BTC/USDT:USDT`; 1x leverage only. |
| Orders | Limit and market; limit time-in-force supports GTC, IOC, FOK, and PO. PO maps to native `post_only` with GTC; market orders use IOC. |
| Exchange stop candidate | Last-price TPSL market stops for existing net perpetual positions; software-tested, live acceptance pending. |
| Market data | REST markets, tickers, order books, and candles; perpetual mark/index candles and funding rates. |
| Account data | Balances, orders, fills, perpetual positions, leverage, and settled funding bills. |
| Unsupported | Crypto options, securities, isolated margin, leveraged spot, spot stoploss, and WebSocket subscriptions. |

Native UMX must remain discoverable through `list-exchanges`, the web API exchange list, and
`new-config`. It is not registered as a ccxt-provided exchange. Documentation coverage and
account/API-key permissions do not extend the adapter's implemented capabilities.

## Configuration

Merge the following fragment into a normal Freqtrade configuration for perpetual dry-run use:

```json
{
  "dry_run": true,
  "trading_mode": "futures",
  "margin_mode": "cross",
  "stake_currency": "USDT",
  "exchange": {
    "name": "umx",
    "umx_live_trading_enabled": false,
    "umx_timeout": 10,
    "pair_whitelist": ["BTC/USDT:USDT"]
  }
}
```

For spot, use `trading_mode=spot`, omit `margin_mode`, and use spot pair names such as `BTC/USDT`.
The fragment supplies adapter settings only; the usual strategy, pricing, and other Freqtrade
settings are still required.

| Setting | Contract |
| --- | --- |
| `exchange.name` | Only `umx`; the removed `xcoin` selector and `xcoin_*` options fail explicitly. |
| `exchange.umx_timeout` | REST request timeout in seconds; default `10`. |
| `exchange.account_name` / `exchange.accountName` | Optional account routing; falls back to `UMX_ACCOUNT_NAME` and is sent as `accountName`. |
| API credentials | Read from `FREQTRADE__EXCHANGE__KEY` / `FREQTRADE__EXCHANGE__SECRET`, with per-field fallbacks to `UMX_API_KEY` / `UMX_API_SECRET`. |
| Live trading | Requires both `dry_run=false` and `exchange.umx_live_trading_enabled=true`, plus environment-provided credentials. |
| REST host | Fixed to `https://api.umx.com/api`; custom and legacy hosts are rejected. |

Keep credentials in the runtime environment. The adapter does not use inline configuration
credentials as a substitute for its environment credential contract.

## API mapping

The [REST connector](https://github.com/WaterWoods-Labs/freqtrade/blob/umx/freqtrade/exchange/umx_connector/client.py)
owns signing, transport, endpoint paths, and error mapping. The
[response facade](https://github.com/WaterWoods-Labs/freqtrade/blob/umx/freqtrade/exchange/umx_api.py)
converts API payloads; the
[exchange subclass](https://github.com/WaterWoods-Labs/freqtrade/blob/umx/freqtrade/exchange/umx.py)
supplies Freqtrade capabilities and mode-specific behavior.

| Freqtrade operation | UMX endpoint |
| --- | --- |
| Load markets | `GET /v2/public/symbols` |
| Tickers and order book | `GET /v1/market/ticker/mini`, `/v1/market/ticker/24hr`, `/v1/market/depth` |
| Candles | `GET /v1/market/kline`, `/v1/market/markPriceKline`, `/v1/market/indexPriceKline` |
| Balances and positions | `GET /v1/account/balance`, `/v2/trade/positions` |
| Create / cancel order | `POST /v2/trade/order`, `/v1/trade/cancelOrder` |
| Query orders and fills | `GET /v2/trade/order/info`, `/v2/trade/openOrders`, `/v2/history/trades` |
| Position-bound market stop | `POST /v2/trade/stopPosition` |
| Query / cancel TPSL | `GET /v2/trade/openOrderComplex`, `/v2/history/orderComplexs`; `POST /v1/trade/cancelComplex` |
| Set / read leverage | `POST` / `GET /v1/trade/lever` |
| Current / historical funding rate | `GET /v1/market/fundingRate`, `/v1/market/fundingRate/history` |
| Settled funding | `GET /v1/history/bill` with `actionType=18` |

Symbol conversion maps `BTC-USDT` to `BTC/USDT` and `BTC-USDT-PERP` to `BTC/USDT:USDT`.
Futures quantities are converted between contracts and coin amounts using `ctVal`.
Wire fields including `businessType`, `accountName`, `role`, and `lever` retain their API names.

## Behavioral constraints

- Spot orders always send `isLeverage=false`. Perpetual orders omit this spot-only field and route
  through their contract symbol. Opening orders set symbol-level leverage to 1x; every perpetual
  order requires a successful symbol-scoped 1x readback. Requests for other leverage are rejected.
- A live futures position must agree with the database's pair, direction, and amount. The
  reconciliation hook blocks trading when those records conflict.
- Futures `totalEquity` includes unrealized PnL. The adapter declares this to Freqtrade Wallets,
  which removes UPL once before exposing the balance total. Order-fee accounting preserves signed
  costs and rebates; these core integration changes are part of the adapter's behavior.
- Batch mini tickers have no bid/ask, so the adapter does not advertise batch spread support or
  substitute the last price for either side. Single-symbol tickers obtain genuine bid/ask from depth.
- Settled funding uses private bills. Public rate history supports dry-run calculations; its `1h`
  timeframe is a download-shard width, not a fixed settlement interval. Each request stays within
  its shard; current rates expose the symbol's `fundingTime` and hour-based `fundingInterval`.
- Dry-run liquidation prices use an approximation based on wallet collateral and `riskEngineRate`;
  unavailable inputs can produce `None`. This is simulation compatibility, not an exchange quote.
- The REST connector submits an order once and does not automatically retry an uncertain write.
  HTTP 400 responses with a nonzero numeric UMX business code use the same exception mapping as
  HTTP 200 responses: `40013`/`20010` raise `OrderNotFound`, allowing callers to reconcile by GET
  when a newly accepted order is not yet visible. A missing order is not proof of a failed write.
  Rate limits, WAF blocks, HTTP authentication failures and server errors retain their transport
  classifications. Malformed or success-shaped HTTP 400 bodies remain generic HTTP errors;
  they cannot confirm an order rejection or trigger a write retry.
- The Maker version 3 candidate supports last-price market stops on existing net perpetual
  positions. It checks direction and quantity, adopts a matching owned TPSL after an uncertain
  response, and reads back accepted parameters. A triggered TPSL resolves to its execution order;
  trigger status alone never supplies a fill. Cancellation reads back the resulting state.
  Spot, take-profit and limit-stop variants remain unsupported. Full live TPSL acceptance is
  still pending. Attached entry stops are sent atomically with PO or limit-IOC entries
  when configured; adoption requires the actual position quantity and an equal or tighter trigger.
  Venue activation during partial fills and remainder cancellation still require live evidence.
- After DCA fills, owned attached stops may cover only individual entry fragments. For a request
  matching the full current position, the adapter creates and reads back a full-size position stop
  before canceling those fragments. It verifies the replacement and position before each cancel,
  reads every cancellation result, and rechecks the final position. A retry adopts an already
  visible matching replacement. Failed or uncertain creation leaves existing fragments intact;
  unexpected direction, size, ownership or trigger state is not silently discarded.
- Observed attached stops (`ftsa` client IDs) use `untrigger` while waiting, and report the
  entry direction in their raw `side`. The stop adapter accepts `untrigger` and legacy `live`
  as open/cancellable states. It matches an attached stop using that entry direction and exposes
  the opposite, closing direction to Freqtrade while retaining the raw response in `info`.
  Independently placed position stops (`ftsl` client IDs) also report the position's entry
  direction, confirmed by both long and short position-stop responses on 2026-11-18.
  Creation verification, retry adoption, native ownership checks and triggered-fill matching
  normalize both owned families to the closing direction; raw `info.side` remains unchanged.
  Unknown states are rejected with the raw state value in the error. Live evidence
  (2026-09-16, SOXL-USDT-PERP attached stop) shows a triggered attached stop reports `filled`
  with no execution-order reference, and `order_info` cannot resolve its `ftsa` client ID;
  the adapter reconciles the execution order from fills between one second before and five
  minutes after the stop's `updateTime`. The one-second lookback accounts for a venue-observed
  whole-second stop update occurring 5 ms after its millisecond execution timestamp. A single
  market order must match the symbol, closing direction, and total stop quantity. Ambiguous
  matches and a full 100-fill response (which may omit other matches) are rejected. The simulated
  `slEffective` response remains protocol test coverage for the legacy trigger wording.

## Opportunity Maker execution contract

`UMXChanB1S1OpportunityMaker` opts into core contract version 1 with
`umx_opportunity_mode: true`. All three markers (strategy name, strategy contract version,
and configuration flag) must agree. The existing fixed-20-USDT Maker path remains separate.
The strategy supplies current qualified candidates; the core freezes the ordered batch after
analysis, open-order reconciliation and exits, before its first entry request. Same-minute exits
cannot reverse into another position in that symbol. Ordinary callbacks, force-entry and position
adjustment cannot bypass this path, and callback exceptions cannot fall back to permissive values.

The strategy requires the original ordered 56-pair universe, 1x cross margin,
`available_capital=1000`, `max_open_trades=5`, and an initial STOPPED state.
`stake_amount="unlimited"` provides schema compatibility; native slot-based sizing is bypassed.
Closed B1/S1 signals retain the original higher-timeframe and anchor checks and are eligible for
the first 60 seconds after their 5-minute candle closes. Entry orders retain the 60-second timeout.
Entries use native PO with attached 3% last-price protection; exits keep the existing reversal
and stop behavior.

The independent allocation starts at 1000 USDT. Each decision-minute snapshot computes 95% of
allocated equity, subtracts marked absolute exposure and actual outstanding entry amounts, and
shares the remainder among the current batch, with at most five occupied symbols. Market maxima
redistribute capped excess; failing minima are removed in reverse priority and replenished before
quantities are frozen. Contract increments round down and dust remains cash. Existing positions
are not rebalanced. Subsequent fills, fees, cancellations and price changes never resize another
intent in that batch. Positive actual fees reduce the next decision's equity and available budget;
95% is a decision-time entry budget, not a continuously maintained exposure limit.

`user_data/umx_b1s1_maker_state/opportunity.sqlite` binds the strategy, database location, initial
capital and ordered universe. An atomic batch transaction claims every selected signal before
submission. Intents progress through `PLANNED`, `SUBMITTING`, `ACKED`, `REGISTERED` and `DONE`;
unsubmitted expired or interrupted intents become `SKIPPED` without reusing their signal.
`SUBMITTING` without acknowledgement is uncertain indefinitely. Recovery only queries its
original client ID, persists the response and restores the native Trade/Order record using the
original exchange timestamp. It never resubmits or frees an uncertain request on a timeout.
Parsed definitive venue rejections end that intent without changing the rest of its batch.
Missing registered history blocks entry instead of silently resetting capital to 1000 USDT.

Allocated cash is reconstructed from actual entry/exit fills and signed USDT fees. Funding bills
have a separate durable ID ledger and strict successful-query checkpoint, including stops and
partial exits; native funding-error fallbacks and estimated closing fees are not equity inputs.
An audit gap beyond the supported 89-day funding retention window blocks new entries. Fee data
missing for a newly observed filled quantity also blocks entry. Account equity or deposits do not
increase the allocation. All six account scopes are checked: position scopes must agree,
ordinary orders must match their recorded quantities and trigger entry orders are forbidden.
The OCO view may contain a reduce-only protection only when its unique order ID, symbol, side,
quantity, status and TPSL parameters match the TPSL view. TPSL orders must still belong to native
protection or the deterministic attached-stop identity of
a frozen intent. Unowned or absent protection blocks new entries without canceling it.

Dry-run accounting uses simulated fills and gross marked unrealized PnL, never private account
requests; private settled funding is excluded from its ledger. Its PO simulation rejects a
crossing quote using the same book used by its fill helper.
Offline tests and public-market dry runs do not establish real venue fills, stop activation during
partial fills, cancel races, or host-loss acceptance. Runtime deployment and final activation still
require the maintained immutable-image and acceptance runbook.

## Documentation sources

Consult the official [concise coin API](https://www.umx.com/zh-CN/docs/coin-apis/introduction/quick-start)
and [full coin API](https://www.umx.com/zh-CN/docs/coin-api/introduction/quick-start) when changing
endpoint paths or parsing. The private
[source registry](https://github.com/WaterWoods-Labs/team-umx-api-reference/blob/main/umx-source-registry.json)
records document URLs and change fingerprints, not a guarantee that every documented product is
implemented here. Check the current official contract; older XCoin snapshots are dated evidence
for gaps in current documentation, not proof of current behavior.

The reference repository is a development source only. Installing or running this adapter does
not require its checkout or access to documentation webpages.
# Optional configurable bot budgets

See [bot risk contract v1](bot-risk-contract.md) for the opt-in capital, reservation and recovery
contract. Existing profiles without `bot_risk` retain their current behavior.
