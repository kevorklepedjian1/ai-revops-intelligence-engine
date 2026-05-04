# 🧠 AI RevOps Intelligence Engine

An end-to-end AI-powered Revenue Operations system that analyzes sales calls, CRM data, and customer interactions to automatically detect deal risk, extract insights, and update your GTM stack in real time.

Built with **n8n + OpenAI + HubSpot + Gong + Supabase + Notion + Slack**.

---

## ⚡ What this project does

Every hour, this system:

### 📥 Ingests data from:

* Sales calls from Gong
* Deals from HubSpot
* Contacts from HubSpot CRM

### 🧠 Uses AI to analyze:

* Pain points
* Objections
* Competitors
* Sentiment
* Deal risk scoring
* Key topics

### 🚨 Takes automated actions:

* Sends Slack alerts for high-risk deals
* Updates HubSpot with AI-generated insights
* Stores structured insights in Supabase
* Logs deal intelligence in Notion

---

## 🏗️ Architecture Overview

![GTM Architecture](gtm.png)

Gong + HubSpot (Deals & Contacts)
↓
Data Normalization
↓
Deduplication Layer
↓
OpenAI Analysis Engine
↓
Risk Classification System
↙        ↘
Slack Alert   Supabase DB
↘        ↙
Notion CRM Sync
↓
HubSpot Deal Updates

---

## 🧠 AI Capabilities

The system uses OpenAI to extract structured intelligence:

```json
{
  "pain_points": [],
  "objections": [],
  "competitors": [],
  "sentiment": "positive | neutral | negative",
  "deal_risk": "low | medium | high",
  "key_topics": []
}
```

---

## 🛠️ Tech Stack

* ⚙️ n8n — workflow automation engine
* 🤖 OpenAI GPT (via LangChain agent)
* 📞 Gong — sales call intelligence
* 🧩 HubSpot — CRM (deals + contacts)
* 🗄️ Supabase — structured database
* 📝 Notion — knowledge & CRM layer
* 💬 Slack — real-time alerts

---

## 🚀 Key Features

* Real-time GTM intelligence pipeline
* AI-powered deal risk scoring
* Multi-source CRM + call data fusion
* Automated Slack alerting for high-risk deals
* Structured insights stored across tools
* Modular n8n workflow design

---

## 📦 Use Cases

* RevOps automation
* Sales intelligence systems
* AI SDR augmentation
* Deal risk monitoring
* Customer sentiment analysis
* CRM enrichment pipelines

---

## 🔧 Setup (High-Level)

1. Import workflow into n8n
2. Configure credentials:

   * OpenAI API
   * HubSpot API
   * Gong API
   * Supabase
   * Slack Bot Token
   * Notion Integration
3. Set schedule trigger (hourly or custom)
4. Deploy and monitor workflows

---

## 📊 Example Output

### 🚨 High Risk Deal Alert (Slack)

🚨 High Risk Deal Detected

Company: Acme Corp
Source: Gong Call
Risk: high

Objections:
["too expensive", "need more time"]

Competitors:
["Salesforce", "HubSpot"]

---

## 📌 Future Improvements

* Vector database integration (semantic memory layer)
* Email automation based on deal risk
* AI-driven next-best-action recommendations
* Dashboard UI for RevOps analytics
* Predictive revenue forecasting

---

## 👨‍💻 Author

Kevork Lepedjian

Email: [kevorklepedian1@gmail.com](mailto:kevorklepedian1@gmail.com)
LinkedIn: [https://www.linkedin.com/in/kevork-lepedjian](https://www.linkedin.com/in/kevork-lepedjian)

---

## ⭐ If you like this project

If this helps you or inspires your own AI RevOps systems, consider giving it a ⭐ on GitHub.
