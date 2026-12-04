# Sweet Crumbs Bakery Telegram Bot

# Telegram Bot Setup Guide

Follow these four steps to create a Telegram bot, retrieve your Owner Chat ID, and connect both to your Python agent.

---

## Step 1: Create Your Bot on Telegram (`TELEGRAM_BOT_TOKEN`)
1. Open the **Telegram** app on your phone or desktop.
2. Search for **`@BotFather`** (verified blue checkmark) and open the chat.
3. Click **Start** (or send `/start`).
4. Send the command `/newbot`.
5. **Enter a Display Name:** Type the public name users will see (e.g., `GreenView PG Assistant`) and send it.
6. **Enter a Username:** Type a unique username that **must end with `bot`** (e.g., `greenview_pg_helper_bot`) and send it.
7. Copy the **HTTP API token** provided by `@BotFather` (format: `789123456:AAH_xxxxxxxxxxxxxxxxxxxxxxxxxxx`).

---

## Step 2: Get Your Owner Chat ID (`OWNER_CHAT_ID`)
Your bot uses your numeric Telegram ID to identify the Owner/Warden, send **Approve / Decline** inline buttons, and unlock Owner-only features.
1. Search for **`@userinfobot`** in Telegram and open the chat.
2. Click **Start** (or send `/start`).
3. Copy the numeric ID shown next to **`Id:`** (e.g., `8380481234`).

---

## Step 3: Add Credentials to Your `.env` File
1. Open your project folder in VS Code and open the **`.env`** file.
2. Add both values on separate lines without quotes or extra spaces around `=`:
   ```env
   TELEGRAM_BOT_TOKEN=789123456:AAH_xxxxxxxxxxxxxxxxxxxxxxxxxxx
   OWNER_CHAT_ID=8380481234
   ```
3. Press **`Ctrl + S`** to save `.env`.

---

## Step 4: Run & Activate Your Bot
1. Install the Telegram library inside your virtual environment (if not already installed):
   ```bash
   pip install python-telegram-bot
   ```
2. Start your bot from the terminal:
   ```bash
   python bot.py
   ```
   Confirm the terminal outputs `Application started`.
3. **Activate the Chat:** Open Telegram, search for your new bot by its `@username`, and click **Start** (or send `/start`).

> **Important Note:** Telegram blocks bots from initiating messages to any user (including the Owner) until that user has opened the bot and pressed **Start** at least once. Completing Step 4 prevents `telegram.error.BadRequest: Chat not found` errors during approval workflows.






# Credentials Setup Guide (`credentials.json` & `.env`)
Follow these two parts one after another to generate both required configuration files for your agent.



# Part 1: Creating `credentials.json` (Google Service Account)

`credentials.json` is a JSON key file downloaded from Google Cloud that allows your Python code (`gspread`) to read and write to your Google Sheet automatically.

### Step 1: Enable Google APIs
1. Go to the [Google Cloud Console](https://google.com).
2. Click the project dropdown at the top left and select **New Project** (e.g., `Bakery-Agent`).
3. In the top search bar, search for **Google Sheets API**, open it, and click **Enable**.
4. In the top search bar, search for **Google Drive API**, open it, and click **Enable**.

### Step 2: Create a Service Account & Download Key
1. Open the left navigation menu and go to **IAM & Admin → Service Accounts**.
2. Click **+ Create Service Account** at the top.
3. Enter a name (e.g., `sheets-bot`) and click **Create and Continue**.
4. Under **Grant this service account access to project**, select the role **Editor**, then click **Continue** and **Done**.
5. Click on the newly created service account email in the list.
6. Go to the **Keys** tab → click **Add Key** → **Create new key**.
7. Choose **JSON** and click **Create**.
8. A `.json` file will download to your computer. Rename it to **`credentials.json`** and move it into your project folder (right next to `bot.py`).

### Step 3: Connect `credentials.json` to Your Google Sheet
1. Open **`credentials.json`** in VS Code and copy the email address next to `"client_email"` (e.g., `sheets-bot@://gserviceaccount.com`).
2. Go to [Google Sheets](https://google.com) and create a **Blank spreadsheet**.
3. Click the **Share** button in the top-right corner of the sheet.
4. Paste the `client_email` address, set the permission dropdown to **Editor**, uncheck **Notify people**, and click **Share**.

---

# Part 2: Creating `.env` (Environment Variables)

`.env` is a plain-text configuration file that stores your API keys, bot tokens, email credentials, and sheet ID.

### Step 1: Get `GROQ_API_KEY`
1. Visit the [Groq Console](https://groq.com) and log in.
2. Click **Create API Key**, enter a name, and click **Submit**.
3. Copy the key (starts with `gsk_...`).

### Step 2: Get `TELEGRAM_BOT_TOKEN` & `OWNER_CHAT_ID`
1. **Bot Token:** Open Telegram, search for **`@BotFather`**, send `/newbot`, follow the naming steps, and copy the HTTP API token.
2. **Owner Chat ID:** Search for **`@userinfobot`** on Telegram, click **Start**, and copy your numeric ID.

### Step 3: Get `SHEET_ID`
1. Open the Google Sheet you created in Part 1.
2. Look at the browser URL:
   ```text
   https://google.com
   ```
3. Copy only the string between `/d/` and `/edit` (e.g., `1aBcDeFgHiJkLmNoPqRsTuVwXyZ1234567890`).

### Step 4: Get `GMAIL_ADDRESS`, `GMAIL_APP_PASSWORD` & `OWNER_EMAIL`
1. Go to your [Google Account Security Settings](https://google.com).
2. Turn **ON** **2-Step Verification** if it is not already enabled.
3. Search for **`App passwords`** in the top search bar of your Google Account settings.
4. Enter an app name (e.g., `Bakery Agent`), click **Create**, and copy the **16-character password** (remove spaces).

### Step 5: Save Your `.env` File
Create a file named **`.env`** in your project folder (next to `bot.py` and `credentials.json`) and paste this exact layout with your values:

```env
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxxxxxxxxxx
TELEGRAM_BOT_TOKEN=1234567890:ABCdefGHIjklMNOpqrsTUVwxyz
SHEET_ID=1aBcDeFgHiJkLmNoPqRsTuVwXyZ1234567890
GMAIL_ADDRESS=yourname@gmail.com
GMAIL_APP_PASSWORD=abcdefghijklmnop
OWNER_EMAIL=ownername@gmail.com
OWNER_CHAT_ID=8380481234
```
