### Creating Telegram bot 

### ✅ 1. Create a Bot with BotFather

1. Open Telegram and search for [[@BotFather](https://t.me/BotFather)](https://t.me/BotFather).
2. Start a chat and send `/start`.
3. Use the command `/newbot` and follow the prompts:

   * Choose a name.
   * Choose a unique username (must end with `bot`).
4. After creation, **you will receive an API Token**:

   ```
   123456789:ABCDefGHIjklMNOpQRstuvWXYz
   ```

   🔒 **Keep this token secure.**

---

## ✅ 2. Access the Telegram Bot API

Telegram bots use simple HTTP-based API. You can test it in the browser or via curl/postman.

Example:

```
https://api.telegram.org/bot<YourBotToken>/METHOD_NAME
```

Replace `<YourBotToken>` with your token.

**Example (get info about your bot):**

```bash
curl https://api.telegram.org/bot123456789:ABCDefGHIjklMNOpQRstuvWXYz/getMe
```

---

### ✅ 3. Receive Messages from Users

There are two main methods:

#### Option A: Polling (easy for testing)

Use `getUpdates` to get new messages:

```bash
curl https://api.telegram.org/bot<YourBotToken>/getUpdates
```

The JSON response shows who sent a message:

```json
{
  "update_id": 123456789,
  "message": {
    "message_id": 1,
    "from": {
      "id": 11111111,
      "is_bot": false,
      "first_name": "jsjs",
      "username": "xxx"
    },
    "chat": {
      "id": 11111111,
      "first_name": "mmm",
      "type": "private"
    },
    "date": 1620000000,
    "text": "Hello bot!"
  }
}
```

#### Option B: Webhook (for production)

Set a webhook to receive messages via HTTP POST:

```bash
curl -F "url=https://yourdomain.com/your-webhook-endpoint" \
  https://api.telegram.org/bot<YourBotToken>/setWebhook
```

You must run a server to handle JSON POST requests.

---

### ✅ 4. Example: Send a Message to a User

```bash
curl -X POST https://api.telegram.org/bot<YourBotToken>/sendMessage \
  -d chat_id=11111111 \
  -d text="Hello from bot!"
```

---

## 🔐 Paste API Token (Securely)

> ⚠️ NEVER hardcode or publicly expose your bot token.

Use environment variables or secret configuration files in production.

For GitHub Wiki documentation, you can include a placeholder like this:

```
Replace `<TELEGRAM_BOT_TOKEN>` with your actual bot token.
Example:
https://api.telegram.org/bot<TELEGRAM_BOT_TOKEN>/getUpdates
```

Or if you are building a `.env`:

```
TELEGRAM_BOT_TOKEN=123456789:ABCDefGHIjklMNOpQRstuvWXYz
```

Then in your code:

```python
import os
TOKEN = os.getenv("TELEGRAM_BOT_TOKEN")
```

---

## 🔗 Resources

* [[Telegram Bot API Docs](https://core.telegram.org/bots/api)](https://core.telegram.org/bots/api)
* [[Telegram BotFather](https://t.me/BotFather)](https://t.me/BotFather)

---

