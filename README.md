# 💆 Aesthetic Clinic Booking Agent

> AI-powered WhatsApp agent that qualifies leads and auto-books appointments for aesthetic clinics — built with n8n.

## 🔥 What It Does

A customer messages on WhatsApp → Sara (AI agent) responds instantly → qualifies the lead through natural conversation → if HOT lead, alerts the broker AND creates a Google Calendar appointment — all automatically.

## 🧠 How It Works

| Step | What Happens |
|------|-------------|
| 1 | Customer sends WhatsApp message |
| 2 | Sara AI qualifies: treatment → concern → timeline → location |
| 3 | HOT lead detected → broker gets instant WhatsApp alert |
| 4 | Google Calendar appointment auto-created |
| 5 | WARM lead → nurture message sent |

## 🛠️ Built With

- **n8n** — workflow automation
- **OpenAI GPT-4o-mini** — AI conversation engine
- **WhatsApp API (Whapi.cloud)** — messaging
- **Google Calendar API** — appointment booking
- **Window Buffer Memory** — conversation history per user

## 📋 Setup

1. Import `Aesthetic_Clinic_Agent.json` into your n8n instance
2. Add credentials: OpenAI API, Whapi.cloud token, Google Calendar OAuth
3. Update webhook URL in your WhatsApp provider
4. Activate workflow

## 💡 Key Features

- Speaks Roman Urdu, English, or Urdu script — mirrors the user automatically
- Never reveals it's an AI
- Collects all 4 qualifiers before classifying lead
- HOT lead = immediate broker alert + calendar event
- WARM lead = nurture message sent

## 📁 Files

| File | Description |
|------|-------------|
| `Aesthetic_Clinic_Agent.json` | Complete n8n workflow — ready to import |
