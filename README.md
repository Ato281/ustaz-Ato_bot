# ustaz-Ato_bot (Ustaz.AI)

An open-source Telegram bot built with Python and Google Gemini (`gemini-3.8-flash`) that responds in Uzbek and Karakalpak, designed for lightweight execution on cloud workers (such as Render) and low-resource environments.

## Overview
`ustaz-Ato_bot` provides a conversational AI assistant in Telegram with bilingual support for **Uzbek** and **Karakalpak**. Secrets and API credentials are loaded dynamically via environment variables (`os.getenv`), keeping sensitive keys out of source control.

## Features
- Bilingual responses in Uzbek and Karakalpak
- Powered by `pyTelegramBotAPI` (`telebot`) and `google-generativeai`
- Environment-based configuration (`TELEGRAM_TOKEN`, `GOOGLE_API_KEY`)
- Ready for background worker deployment via `Procfile`

## Setup & Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/Ato281/ustaz-Ato_bot.git](https://github.com/Ato281/ustaz-Ato_bot.git)
   cd ustaz-Ato_bot
