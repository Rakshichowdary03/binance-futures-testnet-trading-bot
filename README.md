# Binance Futures Testnet Trading Bot

A simplified Python trading bot for Binance Futures Testnet (USDT-M) that supports MARKET and LIMIT orders with CLI-based user input, validation, logging, and error handling.

---

## Features

- Place MARKET orders
- Place LIMIT orders
- Supports BUY and SELL
- CLI input using argparse
- Input validation
- Logging to file
- Exception handling
- Structured reusable code

---

## Tech Stack

- Python 3.x
- python-binance
- python-dotenv

---

## Project Structure

```text
trading_bot/
│
├── bot/
│   ├── __init__.py
│   ├── client.py
│   ├── orders.py
│   ├── validators.py
│   └── logging_config.py
│
├── logs/
│   └── trading_bot.log
│
├── cli.py
├── requirements.txt
├── README.md
└── .env
```

---

## Setup Instructions

### 1. Clone Repository

```bash
git clone <repository-url>
cd trading_bot
```

### 2. Install Requirements

```bash
pip install -r requirements.txt
```

### 3. Configure API Keys

Create a `.env` file:

```env
BINANCE_API_KEY=your_api_key
BINANCE_API_SECRET=your_api_secret
```

---

## Binance Futures Testnet

Base URL used:

```text
https://testnet.binancefuture.com
```

---

## Run Examples

### MARKET Order

```bash
python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001
```

### LIMIT Order

```bash
python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 90000
```

---

## Sample Output

```text
===== ORDER SUMMARY =====

Symbol: BTCUSDT
Side: BUY
Type: MARKET
Quantity: 0.001

===== RESPONSE =====

Order ID: 123456789
Status: FILLED
Executed Qty: 0.001

Order placed successfully.
```

---

## Logging

Logs are stored in:

```text
logs/trading_bot.log
```

Logs include:
- API requests
- API responses
- Errors
- Exceptions

---

## Validation Rules

- Side must be BUY or SELL
- Order type must be MARKET or LIMIT
- Quantity must be greater than 0
- LIMIT orders require price

---

## Assumptions

- User has valid Binance Futures Testnet API keys
- User has Python 3.x installed
- Internet connection is available

---

## Author

Python Developer Assignment Submission
