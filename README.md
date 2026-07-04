# TradingView 1m Trailing-Stop Scalper → Auto-Trader (Crypto & Meme Coins)

Two pieces:
1. **`pine/scalper_trailing_stop.pine`** — TradingView strategy (EMA cross + RSI filter, 1-minute chart, percentage trailing stop). It fires alerts with JSON payloads.
2. **`bot/webhook_bot.py`** — A small Flask server that receives those alerts and places real orders on Binance via `ccxt`. Works on any Binance spot pair, including meme coins (DOGE/USDT, SHIB/USDT, PEPE/USDT, FLOKI/USDT, etc.) as long as the pair exists on the exchange.

TradingView cannot place trades directly — this webhook relay is the standard way everyone does "auto trading from TradingView."

---

## 1. Put this on GitHub

1. Create a new empty repo on GitHub (github.com → New repository → e.g. `tv-autotrader` → don't initialize with README).
2. On your computer:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: TV scalper strategy + webhook bot"
   git branch -M main
   git remote add origin https://github.com/<your-username>/tv-autotrader.git
   git push -u origin main
   ```
3. **Before pushing**, make sure real secrets are never committed:
   ```bash
   echo ".env" >> .gitignore
   echo "__pycache__/" >> .gitignore
   ```
   Only commit `.env.example`, never a real `.env` with your API keys.

---

## 2. Add the Pine Script to TradingView

1. Open TradingView → Pine Editor → paste the contents of `pine/scalper_trailing_stop.pine`.
2. Click **Add to Chart**, set chart timeframe to **1 minute**, pick your crypto/meme coin pair (e.g. BINANCE:DOGEUSDT).
3. Backtest it in the Strategy Tester tab first. Tune `Fast EMA`, `Slow EMA`, `RSI thresholds`, and `Trailing Stop %` — 1m scalping is very sensitive to fees/slippage, so test thoroughly before going live.

---

## 3. Deploy the webhook bot

You need the bot running on a public URL (TradingView must be able to reach it).

**Option A — quick test on your own machine with a tunnel:**
```bash
cd bot
pip install -r requirements.txt
cp .env.example .env   # fill in your keys
python webhook_bot.py
```
Then expose it temporarily with a tool like ngrok: `ngrok http 5000` → gives you a public URL like `https://abc123.ngrok.io/webhook`.

**Option B — real deployment (recommended for anything left running):**
- Render.com / Railway.app / a small VPS (DigitalOcean, AWS Lightsail) all work.
- Set the same environment variables as in `.env.example` in the platform's dashboard/secrets manager.
- Start command: `gunicorn -w 2 -b 0.0.0.0:$PORT webhook_bot:app`

Get your Binance API key/secret from Binance → API Management. Enable **spot trading only**, restrict by IP if your server has a static IP, and never enable withdrawals on this key.

**Start with `USE_TESTNET=true`** (Binance Spot Testnet) until you've verified orders execute correctly.

---

## 4. Connect TradingView alerts to your bot

1. On the chart with your strategy applied, click **Alert** (clock icon).
2. Condition: your strategy's alert function calls (the Pine script already builds the JSON in `alert_message` for entries and exits).
3. In **Notifications**, check **Webhook URL** and enter:
   ```
   https://your-deployed-url.com/webhook?secret=YOUR_WEBHOOK_SECRET
   ```
4. Message field: leave `{{strategy.order.alert_message}}` (TradingView auto-fills this from the Pine script's `alert_message`).
5. Set alert to trigger "Once Per Bar Close" for 1m scalping to avoid repainting/false fires — or "Once per bar" if you want faster (riskier) execution.

---

## 5. Important risk notes

- **1-minute scalping on meme coins is extremely high risk** — spreads, slippage, and exchange fees can easily exceed the edge of an EMA/RSI strategy. Backtest with realistic fees (`strategy(..., commission_value=0.1)` in Pine) before trusting results.
- Spot trading can't actually "short" — the bot's `close_sell` action is a placeholder; real shorting needs Binance Futures (`ccxt` supports it, but liquidation risk applies).
- Start with small `TRADE_USDT` amounts and testnet before using real funds.
- This is not financial advice — you are responsible for testing and running this at your own risk.
