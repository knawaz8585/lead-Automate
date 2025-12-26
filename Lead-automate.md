# 📲 Telegram Lead Automation (n8n)

This repository contains an **n8n Telegram Bot workflow** that automatically responds to user messages and handles basic commands like `/start` and `/help`.

It is a beginner-friendly automation project and can be extended into a **lead generation or customer support bot**.

---

## 🚀 What This Workflow Does

- Listens to incoming Telegram messages
- Detects specific commands (`/start`, `/help`)
- Sends an automatic reply
- Replies with a fallback message for unknown inputs

---

## 🧠 Workflow Logic

1. **Telegram Trigger**
   - Activates when a user sends a message to the bot

2. **IF Node**
   - Checks message text
   - `/start` or `/help` → Welcome message
   - Any other text → Default response

3. **Telegram Send Message**
   - Sends reply to the same user chat

---

## 📁 Project File

- `Lead-Automation.json`  
  → Exported n8n workflow file

---

## ⚙️ Setup Instructions

### Step 1: Create a Telegram Bot
- Open Telegram
- Search **@BotFather**
- Create a new bot
- Copy the **Bot Token**

### Step 2: Import Workflow in n8n
- Open n8n dashboard
- Click **Import**
- Upload `Lead-Automation.json`

### Step 3: Add Telegram Credentials
- Open **Telegram Trigger node**
- Add Telegram API credentials
- Paste your Bot Token

### Step 4: Activate Workflow
- Save & activate
- Send `/start` to your bot

---

## 💬 Bot Responses

**Command:** `/start` or `/help`

