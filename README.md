# Binance Crypto Signal Scanner

A free, read-only scanner for Binance spot markets only. It never places trades and does not need Binance API keys.

## What it does
- GitHub Actions requests a scan every five minutes and also supports manual runs. GitHub may delay scheduled jobs, so five minutes is the requested cadence, not a guaranteed delivery interval.
- Reads public Binance spot market data and filters USDT pairs with a 24-hour gain of at least 3% and quote volume of at least 3,000,000 USDT; bullish daily moves above 18% are excluded to avoid chasing extreme pumps.
- Ranks liquid USDT candidates, deep-checks the top 10 across closed 15m, 30m, 1h, 2h, 4h, 8h, 12h and 1d candles, then publishes at most the top 3 aligned spot-buy setups.
- Confirmed bullish setups include an indicative entry price, ATR-based stop-loss, and two profit targets (risk/reward 1:1.5 and 1:2). These are estimates from the scan snapshot, not guaranteed execution prices.
- Confirmed bearish signals are labeled as sell/avoid-buy context for spot; they are not instructions to open a short position.
- Writes a fresh `signals.json` report with a Kabul timestamp and 15-minute expiry. If spot data fails, it replaces the report with an explicit error and empty signal lists rather than presenting stale signals.
- Runs unit tests and validates the generated report on each workflow run.

## How to use
1. Open the [Actions page](https://github.com/rahmani009377-tech/crypto-signal-scanner/actions).
2. Select **Binance Signal Scanner**.
3. Select **Run workflow** to request an immediate scan.
4. Open the [latest signals report](https://github.com/rahmani009377-tech/crypto-signal-scanner/blob/main/signals.json).

Use only signals whose `expires_at` is still in the future. `CANDIDATE_NOT_CONFIRMED` is not a confirmed setup. Check the current Binance price before acting; a scan price may already have moved.

## Notifications
Optional Telegram alert delivery is built in for **new confirmed bullish spot signals only** and deduplicates signals that are still active. It safely skips delivery until both secrets are configured: `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`. Add them under **Repository → Settings → Secrets and variables → Actions → New repository secret**. Create the bot with Telegram's `@BotFather`, then obtain your chat ID. No token or chat ID was supplied, so alerts cannot be delivered yet. GitHub's scheduled runs may also start later than the requested five-minute cadence.

## Tests
The workflow runs:

```bash
python -m unittest discover -s tests -v
```

## Safety and limitations
- This is market screening, not financial advice or a profit guarantee.
- No automatic orders, API keys, withdrawals, or live trading.
- Stop-loss and target levels are volatility-based estimates. Gaps, slippage, fees, spread, and rapid moves can change realized results.
- A large 24-hour move may already be exhausted. Confirm liquidity, current price, and expiry before considering a trade.

## Android app

The supported Android project is in the repository root `app/`. It provides a Persian dashboard, manual Binance spot scan, adjustable volume/change filters, eight-timeframe confirmation (15m through 1d), up to three ranked bullish setup cards, Fibonacci context, entry/stop-loss/take-profit estimates, WorkManager background scanning, and local notifications.

### Version 1.0.3 installation and future updates

The previous `.next2` package was signed by a temporary GitHub runner key that is no longer available. Android cannot update that package with a newly generated signing key. To preserve the existing installation and its local data, version 1.0.3 uses the new package ID `com.rahmani.cryptoscanner.next3` and installs alongside the older app; it does not uninstall or erase it. The new app has its own local settings and starts separately; settings are not copied automatically from the old app.

A stable signing key is used for the new `.next3` update line. Before the first release build:
1. Download the signing bundle generated for this project and copy its complete text.
2. In GitHub, open **Settings → Secrets and variables → Actions → New repository secret**.
3. Set the name to `ANDROID_SIGNING_BUNDLE_BASE64` and paste the complete text as its value. Do not commit or share this signing bundle.
4. Open **Actions → Build Android Release APK → Run workflow**.
5. When the workflow succeeds, download `app-release.apk` from the run's **Artifacts**, or use the permanent APK asset on the GitHub Releases page.

Future `.next3` builds must keep this same repository secret. To publish a later version, increase `versionCode` and `versionName` in `app/build.gradle.kts`, then run the release workflow or push a matching `v*` tag.

Android background scheduling is managed by WorkManager. Android may delay background work, and periodic background scans have a minimum interval of 15 minutes; exact five-minute background scans cannot be guaranteed by Android. The app reads public Binance market data and does not place orders or require Binance credentials. Signal levels are estimates, not guarantees.
