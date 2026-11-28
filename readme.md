# Telegram FAQ Bot with n8n

A simple Telegram bot that answers customer FAQs using an LLM, built as an [n8n](https://n8n.io) workflow.

**Flow:** Telegram Trigger → Basic LLM Chain (Chat Model) → Telegram Send Message

## How it works

1. A user sends a message to the Telegram bot.
2. n8n receives it through the Telegram Trigger (webhook).
3. The message is sent to an LLM together with a system prompt that contains the FAQ.
4. The LLM's answer is sent back to the same chat.

The bot only answers from the FAQ in the system prompt. If a question is outside the FAQ, it says it has no information and suggests contacting support.

## Requirements

- [Docker](https://www.docker.com/products/docker-desktop/)
- [ngrok](https://ngrok.com/) (Telegram needs a public HTTPS URL for webhooks)
- A Telegram bot token from [@BotFather](https://t.me/BotFather)
- An API key from an LLM provider (OpenAI, Anthropic, or Google Gemini)

## Setup

### 1. Start a public tunnel

```bash
ngrok http 5678
```

Copy the HTTPS forwarding URL, for example `https://abc123.ngrok-free.app`.

### 2. Run n8n

```bash
docker run -it --rm --name n8n -p 5678:5678 \
  -e WEBHOOK_URL=https://abc123.ngrok-free.app/ \
  -v n8n_data:/home/node/.n8n \
  n8nio/n8n
```

On Windows CMD, put the command on a single line.

Open n8n using the ngrok URL and create your owner account.

### 3. Import the workflow

In n8n, open the menu (⋯) → **Import from file** and select `telegram-faq-bot.json`.

### 4. Add credentials

- **Telegram:** create a credential with the bot token from BotFather.
- **LLM:** create a credential with your API key and select it in the Chat Model node.

### 5. Customize the FAQ

Open the **Basic LLM Chain** node and edit the **System Message** with your own business name, contact info, and FAQ items.

### 6. Activate

Toggle the workflow to **Active**. Send a message to your bot on Telegram to test it.

## Notes

- Free ngrok URLs change every time you restart ngrok. When that happens, restart the n8n container with the new `WEBHOOK_URL`, then turn the workflow off and on again.
- Never commit API keys or bot tokens. The exported workflow JSON only references credentials by name, but check the file before pushing.

## What I learned

- Triggers and webhooks in n8n
- Using expressions to pass data between nodes
- Managing credentials
- Writing a system prompt to keep an LLM on topic

## License

MIT