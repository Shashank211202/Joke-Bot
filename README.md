# TeleBot

A simple Telegram bot built with Node.js that responds to messages, handles `/start`, and fetches a random joke using the Official Joke API.

## Features

- Replies to any incoming text message with `You said <message>`
- Handles `/start` command with a welcome message
- Handles `/joke` command and returns a random joke
- Uses `dotenv` for environment variable support

## Requirements

- Node.js 18+ (or compatible)
- A Telegram bot token from BotFather

## Setup

1. Clone or copy this repository.
2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the project root with your bot token:

```env
BOT_TOKEN=your_telegram_bot_token_here
```

4. Start the bot:

```bash
node index.js
```

## Usage

- Send any text message to the bot and it will reply with `You said <message>`.
- Send `/start` to receive a greeting message.
- Send `/joke` to receive a random joke from the Official Joke API.

## Project Files

- `index.js` - main bot implementation
- `package.json` - project dependencies and metadata
- `.env` - environment variables (not tracked in source control)

## Dependencies

- `node-telegram-bot-api` - Telegram bot API client
- `axios` - HTTP client for API requests
- `dotenv` - environment variable loader

## Notes

- Ensure your `.env` file is not committed to source control.
- The bot runs in polling mode.
