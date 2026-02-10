# Discord to Telegram Forwarder (Python)

A lightweight bridge that forwards messages from selected Discord channels to Telegram chats using **discord.py** and the **Telegram Bot API**.

Designed for server notifications, community announcements, alerts, and cross-platform message relays.

---

## ✅ Features

- Forward Discord messages to Telegram in real-time
- Channel allowlist (only forward from selected channels)
- User/role filters (optional)
- Message formatting (author, channel, timestamp)
- Attachment support (optional: send file links)
- Mentions handling (optional: strip/convert)
- Reliable reconnect + basic retry logic
- Runs on VPS (systemd/Docker friendly)

---

## 🧰 Tech Stack

- Python 3.10+
- discord.py
- Telegram Bot API (via `python-telegram-bot` or simple HTTP requests)
- .env-based credential management

---

## 🔐 Requirements

### Discord
- Create a Discord application + bot
- Enable intents in the Discord Developer Portal:
  - **Message Content Intent** (only if you need message text)
  - **Server Members Intent** (only if you need role filtering)

### Telegram
- Create a Telegram bot via **@BotFather**
- Get:
  - `TELEGRAM_BOT_TOKEN`
  - `TELEGRAM_CHAT_ID` (or channel ID)

---

## ⚙️ Setup

### 1) Install
```bash
git clone https://github.com/<your-username>/discord-to-telegram-forwarder.git
cd discord-to-telegram-forwarder
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
