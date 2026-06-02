# TradingView → IBKR Auto-Execution Bridge

Automated order execution system that bridges TradingView alerts directly to Interactive Brokers (TWS/Gateway) with real-time Telegram confirmations.

## Architecture

```
TradingView Alert → Webhook (Flask) → IBKR TWS (ib_insync) → Telegram Notification
```

## Features

- **Instant execution** — TV alert fires → order hits IBKR in under 2 seconds
- **Order types** — Market, Limit, Stop orders
- **Multi-symbol** — Futures (MNQ, NQ, ES, MES, GC, MGC, CL) + Stocks
- **Telegram alerts** — Fill confirmation or error notification on every order
- **Secure** — Webhook secret authentication on every request
- **Endpoints** — `/webhook` (place order), `/cancel` (cancel orders), `/positions` (view open positions), `/health` (status check)

## Screenshots

### Telegram Order Confirmation
![Telegram Order Fill](screenshots/telegram-order.png)

### TradingView Alert Setup
![TradingView Alert](screenshots/tv-alert-setup.png)

### Order Logs
![Order Logs](screenshots/order-logs.png)

### TWS API Settings
![TWS API Settings](screenshots/tws-api-settings.png)

## Setup

### 1. Prerequisites
- Interactive Brokers TWS or IB Gateway running (paper or live)
- API connections enabled in TWS settings
- Python 3.10+

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure `.env`
```env
TWS_HOST=127.0.0.1
TWS_PORT=7497
CLIENT_ID=1
ACCOUNT_ID=your_ibkr_account_id

TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id

WEBHOOK_SECRET=your_secret_key
```

### 4. Run the server
```bash
python webhook.py
```

### 5. TradingView Alert Setup
Set alert webhook URL:
```
http://YOUR_SERVER_IP:5001/webhook?secret=your_secret_key
```

Alert message body (JSON):
```json
{
  "secret": "your_secret_key",
  "symbol": "MNQ",
  "direction": "BUY",
  "qty": 1,
  "order_type": "MARKET"
}
```

## Supported Symbols

| Symbol | Exchange | Type |
|--------|----------|------|
| MNQ | CME | Micro Nasdaq Futures |
| NQ | CME | Nasdaq Futures |
| MES | CME | Micro S&P Futures |
| ES | CME | S&P Futures |
| GC / XAUUSD | COMEX | Gold Futures |
| MGC | COMEX | Micro Gold Futures |
| CL | NYMEX | Crude Oil Futures |

Custom symbols can be added in `config.py` → `SYMBOL_MAP`.

## Deployment

### Option A — Local (Development / Testing)
Run everything on your PC with ngrok for a public URL.

```
PC: TWS + webhook.py + ngrok → TradingView
```

**Limitation:** PC must stay on. ngrok free URL changes on restart.

---

### Option B — VPS / Cloud (Production Recommended)

Deploy Flask server + IB Gateway on a VPS (AWS EC2, DigitalOcean, etc.) for 24/7 uptime. No ngrok needed.

**Stack:** Ubuntu VPS + IB Gateway (headless) + webhook.py as systemd service

#### 1. Install IB Gateway on VPS (headless)
```bash
# Download IB Gateway installer from ibkr.com
wget https://download2.interactivebrokers.com/installers/ibgateway/stable-standalone/ibgateway-stable-standalone-linux-x64.sh
chmod +x ibgateway-stable-standalone-linux-x64.sh
./ibgateway-stable-standalone-linux-x64.sh
```

Run headless with Xvfb:
```bash
sudo apt install xvfb
Xvfb :1 -screen 0 1024x768x24 &
DISPLAY=:1 /opt/ibgateway/ibgateway &
```

#### 2. Deploy webhook server
```bash
git clone https://github.com/vickysw/-ibkr-tradingview-bridge.git
cd ibkr-tradingview-bridge
pip install -r requirements.txt
cp .env.example .env   # fill in your values
```

#### 3. Run as systemd service (auto-restart on crash)
```ini
# /etc/systemd/system/ibkr-bridge.service
[Unit]
Description=IBKR TradingView Bridge
After=network.target

[Service]
WorkingDirectory=/home/ubuntu/ibkr-tradingview-bridge
ExecStart=/usr/bin/python3 webhook.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable ibkr-bridge
sudo systemctl start ibkr-bridge
```

#### 4. TradingView alert URL
```
http://YOUR_VPS_IP:5001/webhook?secret=your_secret_key
```

Open port 5001 in VPS firewall:
```bash
sudo ufw allow 5001
```

---

### Deployment Comparison

| | Local + ngrok | VPS (Production) |
|--|---------------|-----------------|
| Uptime | PC must be on | 24/7 |
| URL stability | Changes on restart | Fixed IP/domain |
| Cost | Free | ~$5–10/mo (t3.micro) |
| Setup time | 5 min | 1–2 hrs |

## Tech Stack

- **Python 3.10+**
- **Flask** — webhook server
- **ib_insync** — IBKR TWS API wrapper
- **python-dotenv** — environment config
- **Telegram Bot API** — order notifications
