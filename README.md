<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:412991,100:2575fc&height=200&section=header&text=AI%20Agents%20India&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Production-Ready%20AI%20Agent%20Templates%20for%20Indian%20Businesses&descAlignY=56&descSize=15&descColor=d0d0ff" width="100%"/>

[![Stars](https://img.shields.io/github/stars/mehul82099/ai-agents-india?style=for-the-badge&color=f7c948&labelColor=0d1117)](https://github.com/mehul82099/ai-agents-india/stargazers)
[![Forks](https://img.shields.io/github/forks/mehul82099/ai-agents-india?style=for-the-badge&color=2575fc&labelColor=0d1117)](https://github.com/mehul82099/ai-agents-india/network)
[![License](https://img.shields.io/badge/License-MIT-46E3B7?style=for-the-badge&labelColor=0d1117)](LICENSE)

**AI agents that understand Indian business context, speak your customers' language, and integrate with Indian payment + communication stacks.**

</div>

---

## 🎯 What This Repo Gives You

- Drop-in AI agent code you can deploy in hours, not days
- Agents built for **Indian SMB use cases** (not Silicon Valley ones)
- Works with **Gemini**, **GPT-4**, **Claude**, and **local Ollama models**
- Full Node.js implementations with Telegram + WhatsApp output

---

## 📦 Agent Templates

### 📞 AI Sales Calling Agent
**File:** `agents/sales-calling-agent/`

An AI-powered outbound calling agent that:
- Calls leads automatically using VAPI/Twilio
- Uses Gemini to generate personalized pitches
- Logs call outcomes to Google Sheets
- Sends follow-up WhatsApp messages post-call

```bash
cd agents/sales-calling-agent
npm install
# Set env: GEMINI_API_KEY, VAPI_API_KEY, WHATSAPP_TOKEN
node index.js
```

---

### 🤖 AI Customer Support Agent
**File:** `agents/support-agent/`

A context-aware support bot that:
- Handles FAQs in Hindi + English
- Escalates complex issues to human agents
- Integrates with Telegram, WhatsApp, and web chat
- Stores conversation history in MongoDB
- Supports Gemini + GPT + Claude (switchable)

---

### 🛒 WhatsApp Commerce Agent
**File:** `agents/whatsapp-commerce/`

An end-to-end shopping experience via WhatsApp:
- Product catalog browsing via chat
- Cart management through conversation
- Razorpay payment link generation
- Order status updates
- Return/refund handling

---

### 📊 Lead Qualification Agent
**File:** `agents/lead-qualifier/`

Automatic lead scoring and routing:
- Receives leads from forms/WhatsApp/Telegram
- AI qualifies leads (Hot/Warm/Cold)
- Assigns to right sales rep via Telegram
- Logs to CRM/Google Sheets
- Sends personalized follow-up sequences

---

### 📈 Business Intelligence Agent
**File:** `agents/bi-agent/`

Chat with your business data:
- Ask questions in natural language: "What were my top 5 products last week?"
- Reads Google Sheets / MongoDB data
- Generates charts and summaries
- Sends daily/weekly reports to Telegram

---

## 🛠️ Tech Stack Used

```json
{
  "AI Models": ["Google Gemini 1.5 Pro", "GPT-4o", "Claude 3.5", "Llama3 (Ollama)"],
  "Messaging": ["Telegram Bot API", "WhatsApp Cloud API", "Twilio SMS"],
  "Payments": ["Razorpay", "Cashfree", "UPI Direct"],
  "Backend": ["Node.js", "Express", "n8n"],
  "Database": ["MongoDB", "Google Sheets", "Supabase"],
  "Deployment": ["Render", "Railway", "AWS EC2"]
}
```

---

## ⚡ Quick Start

```bash
# Clone the repo
git clone https://github.com/mehul82099/ai-agents-india
cd ai-agents-india

# Choose your agent
cd agents/support-agent

# Install dependencies
npm install

# Copy env template
cp .env.example .env

# Fill in your API keys
nano .env

# Run
node index.js
```

---

## 🇮🇳 Built for India

```
✅ Hindi + English bilingual support built-in
✅ IST timezone handling
✅ Indian phone number (10-digit) validation
✅ Razorpay & UPI payment link generation
✅ MSME-scale architecture (not enterprise overkill)
✅ Runs on Render free tier
```

---

## 💬 Community & Support

- 🐛 [Open an Issue](https://github.com/mehul82099/ai-agents-india/issues)
- 📬 Email: mehuljhabak10@gmail.com
- 📢 Telegram: [@mehul82099](https://t.me/mehul82099)
- 🔗 Related: [n8n-smb-toolkit](https://github.com/mehul82099/n8n-smb-toolkit)

---

## 📄 License

MIT — free to use, build, and sell with.

---

<div align="center">

**⭐ Star this repo to help more Indian entrepreneurs discover it!**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2575fc,100:412991&height=120&section=footer" width="100%"/>

</div>

<!-- Updated: July 2026 -->
