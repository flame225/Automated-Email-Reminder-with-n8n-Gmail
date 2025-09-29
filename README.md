# 📧 Automated Email Reminder with n8n & Gmail

This project demonstrates how to build an **automated email reminder workflow** using [n8n](https://n8n.io).

## 🚀 Features
- Triggered by a **chat message**
- Uses an **AI Agent** with memory to process messages
- Sends automated **reminder emails via Gmail**
- Can be connected with Google Sheets for logging or additional data

---

## 📂 Workflow Overview
1. **Trigger** → "When chat message received"  
2. **AI Agent** → Processes the input using OpenAI Chat Model + Simple Memory  
3. **Gmail Node** → Sends an email reminder  
4. *(Optional)* Log messages into Google Sheets  

---

 🛠️ Requirements
- [n8n](https://n8n.io) account (self-hosted or cloud)  
- Gmail API credentials (set up in Google Cloud Console)  
- OpenAI API Key (if using GPT-based processing)  

---

## ⚙️ Setup Instructions
1. Clone this repo:
   ```bash
   git clone https://github.com/YOUR_USERNAME/n8n-email-reminder.git
   cd n8n-email-reminder

   git clone https://github.com/YOUR_USERNAME/n8n-email-reminder.git
   cd n8n-email-reminder
