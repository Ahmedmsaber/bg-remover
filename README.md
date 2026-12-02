# Background Remover — Telegram Bot

A Telegram bot that removes the background from images. Send the bot a photo and it replies with the processed image as a transparent PNG.

## How it works

- Built on [python-telegram-bot](https://python-telegram-bot.org/) with `/start` and `/help` commands
- Accepts photos and image documents sent to the bot
- Downloads the image to `temp/`, removes the background with [rembg](https://github.com/danielgatis/rembg), and saves the result to `processed/` as a PNG
- Sends the processed image back to the user as a document, then cleans up the temporary files

## Tech stack

- Python 3
- rembg + Pillow — background removal and image handling
- python-telegram-bot — Telegram Bot API

## Run locally

1. Create a bot with [@BotFather](https://t.me/BotFather) and copy its token.
2. Install the dependencies:

```bash
pip install rembg Pillow python-telegram-bot
```

3. Set your token in the `telegram_bot_token` variable in `chatbot.py` (keep it private — never commit a real token to a public repository; an environment variable is the safer option).
4. Start the bot:

```bash
python chatbot.py
```

Then open your bot in Telegram, send `/start`, and send it a photo.

## Project structure

```
├── chatbot.py     # Bot handlers and image processing
├── temp/          # Incoming images (temporary)
└── processed/     # Background-removed output (temporary)
```
