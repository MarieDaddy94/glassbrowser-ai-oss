<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# GlassBrowser AI OSS (Desktop)

Open-source desktop edition of GlassBrowser AI, built with Electron + React.

## What this repo includes
- Full desktop app source
- Signal, Snapshot, Pattern, Academy, MT5, TradeLocker, and related panels
- Local test/build/release validation scripts

## Requirements
- Node.js 20+
- npm 10+
- Python 3.11+ (optional; only for MT5 bridge)

## Run locally

1. Clone the repo.
2. Install dependencies:
   - `npm install`
3. Copy env template and provide your own keys/accounts:
   - Copy `.env.example` to `.env.local`
4. Start desktop app:
   - `npm run electron:dev`

## BYO integrations

This OSS build requires your own credentials for external integrations:
- OpenAI / Gemini API keys
- Telegram bot credentials
- TradeLocker/MT5 credentials if using broker-linked features

## Validate locally

- `npm test -- --runInBand`
- `npm run build`
- `npm run release:validate`

## Build installer

- Unpacked build: `npm run electron:pack`
- Windows installer: `npm run electron:dist` (outputs to `release/`)

## Agent research tool (Backtest Optimization)

Agents can run headless backtest grid searches using broker history.

Requirements:
- TradeLocker connected
- Symbol resolvable to a TradeLocker instrument

Example prompt:
```
Optimize RANGE_BREAKOUT on XAUUSD, 15m, last 90 days, session 8-10 UTC.
Grid: lookback [10,20], atrMult [1.0,1.5,2.0], rr [1.5,2.0], breakoutMode [close, wick].
```

Expected output:
- Chat shows a tool card: "Backtest Optimization" with status updates
- Agent response lists top configs (Net R, Win Rate, Profit Factor, Trades)
- An agent memory entry is stored with kind `backtest_optimization`

Validation checklist:
1. Connect TradeLocker in the app.
2. Open Chat and run the example prompt above.
3. Confirm tool output includes top configs and a summary line.
4. Open Memory panel and filter kind `backtest_optimization` to confirm it was saved.

## MT5 Tick Stream (Optional)

The MT5 panel can connect to a local FastAPI WebSocket bridge to stream real ticks from your installed MetaTrader 5 terminal.

1. Install Python deps:
   `python -m pip install -r backend/requirements.txt`
2. Start the bridge:
   `python backend/mt5_bridge/app.py`
3. In the app: open **MT5** panel → **Connect** → subscribe to symbols.

Bridge docs: `backend/README.md`

## Contributing
See `CONTRIBUTING.md` for branch, validation, and PR requirements.

## Security
See `SECURITY.md` for private vulnerability reporting.
