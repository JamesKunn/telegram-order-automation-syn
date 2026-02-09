# Telegram Order Management & CRM Automation

A high-efficiency, bi-directional automation ecosystem built with **Make.com** that syncs form submissions with **Google Sheets** and provides a **Telegram-based** staff interface.

## 🚀 The Workflow
1. **Trigger:** Customer submits a form (Typeform/Jotform).
2. **Database:** Record is created in Google Sheets with formatted dates and sanitized data.
3. **Internal Alert:** Staff receives a Telegram message with order details and a dynamic **WhatsApp link**.
4. **Action:** Staff clicks a "Mark as Done" button in Telegram.
5. **Update:** The specific Google Sheet row is updated, and a confirmation email is sent via **Gmail API**.



## 🛠️ Technical Features
* **Regex Data Sanitization:** Uses Regular Expressions (`/\D/g`) to clean phone numbers for valid `wa.me` API integration.
* **Dynamic Callbacks:** Implemented Telegram Inline Keyboard Buttons to handle bi-directional data flow using unique Row IDs.
* **Date Standardization:** Automated conversion of system timestamps into human-readable `DD MMMM YYYY` formats.
* **Error Handling:** Configured scenarios to manage API authentication and data type mismatches.

## 📦 How to Use
1. Download the `.json` blueprint files in this repo.
2. Import them into your **Make.com** account.
3. Map your own Google Sheet and Telegram Bot Token to the modules.
