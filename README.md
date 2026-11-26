# BitViper — Asynchronous Algorithmic Trading Engine (Bitget Futures)

An event-driven cryptocurrency trading bot for **Bitget Futures** built with Python (`asyncio`, `websockets`, `requests`, and `tradingview-ta`).

## 🚀 Key Features

* **Multi-Stream Architecture:** Asynchronous handling of public/private WebSockets and REST endpoints.
* **Automated Risk Management (`money_management.py`):** Position sizing based on equity and risk tolerance (`TRADE_RISK`, `RR`).
* **Order & Lifecycle Management (`trades.py`):** Automated Stop-Loss and Take-Profit tracking.
* **Telegram Alerts (`telegram_bot.py`):** Instant notifications for trades and system updates.
* **Modular Strategies (`strategies.py`):** Pluggable logic for technical analysis.

## 🏗 System Architecture

BitViper uses asynchronous queues and sliding windows to handle market data and execution without blocking I/O:

## 🏗 System Architecture

BitViper uses asynchronous queues (`asyncio.Queue`) and sliding windows (`collections.deque`) to decouple market data ingestion from risk evaluation and order execution:

```text
+-------------------+     Market Ticks      +----------------+

| Bitget Public WS  | --------------------> |  public_queue  | --+
+-------------------+                       +----------------+   |
                                                                 v
+-------------------+   Account / Pos Data  +----------------+   +-------------------------------+

| Bitget Private WS | --------------------> | private_queue  | ->| Strategy & Risk Engine        |
+-------------------+                       +----------------+   | (strategies + money_mgmt)     |
                                                                 +-------------------------------+

                                                                         |               |
                                                HMAC-SHA256 Signed Orders|               | Execution Alerts
                                                                         v               v
                                                                 +---------------+ +---------------+

                                                                 | Bitget REST   | | Telegram Bot  |
                                                                 +---------------+ +---------------+
```


## 📂 Project Structure

* **`main.py`** — Application entry point and `asyncio` loop initializer.
* **`websocket.py`** — Public and private Bitget WebSocket stream manager.
* **`strategies.py` & `analysis.py`** — Technical analysis module (TradingView TA).
* **`money_management.py`** — Dynamic position sizing and risk engine.
* **`trades.py` & `trade_parameters.py`** — Order lifecycle and SL/TP management.
* **`account.py` & `request_functions.py`** — HMAC-SHA256 authenticated REST API client.
* **`telegram_bot.py`** — Real-time notification and alert service.
* **`config.py`** — Configuration file for API keys and trading parameters.

## ⚙️ Configuration

1. **Clone the repository:**
   ```bash
   git clone https://github.com.git
   cd BitViper
   ```
2. **Configure `config.py`** with your Bitget API credentials and Telegram bot settings.
    ```python
    API_KEY = 'your_api_key'
    API_SECRET = 'your_api_secret'
    PASSPHRASE = 'your_passphrase_for_api_key'
    
    TELEGRAM_BOT_TOKEN = 'your_telegram_bot_token'
    TELEGRAM_CHANEL = 'id_of_your_telegram_channel_to_receive_messages_from_bot'
    
    PRODUCTTYPE = "SUSDT-FUTURES"
    MARGINCOIN = "SUSDT"
    VOLUME = 1000000
    LEVERAGE = 10
    
    TRADE_RISK = 0.03
    RR = 1.5
    
    GRANULARITY = '5m'
    LIMIT = '4'
    ```

## 🚀 Quick Start & Deployment

1. **Run via Docker (Recommended):**
   ```bash
   docker build -t bitviper .
   docker run -d --name bitviper-bot --restart unless-stopped \
     -v \$(pwd)/config.py:/app/config.py:ro \
     bitviper
   ```
   *(Note: `config.py` is excluded via `.dockerignore` and mounted securely at runtime in read-only mode).*

2. **Run Locally:**
   ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    pip install -r requirements.txt
    python main.py
   ```

## ⚠️ Risk Disclaimer
Algorithmic trading carries substantial financial risk. Always test strategies thoroughly in a demo/sandbox environment (`SUSDT-FUTURES`) before deploying real capital.
