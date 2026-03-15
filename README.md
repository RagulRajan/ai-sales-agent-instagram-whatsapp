# 🛍️ AI Sales Agent — Instagram & WhatsApp Automation

An AI-powered sales assistant built with **n8n**, **OpenAI GPT**, and **Instagram/WhatsApp APIs**. Automatically engages customers, collects lead information through natural conversation, searches products based on budget, and logs leads to Google Sheets — all without human intervention.

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=flat-square&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT%204-412991?style=flat-square&logo=openai&logoColor=white)
![Instagram](https://img.shields.io/badge/Instagram-API-E4405F?style=flat-square&logo=instagram&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-API-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Lead%20Tracking-34A853?style=flat-square&logo=google-sheets&logoColor=white)

---

## 🎯 Overview

Small businesses lose potential customers every day because they can't respond to Instagram DMs and WhatsApp messages fast enough. This AI Sales Agent solves that by responding instantly, 24/7, with natural conversation that feels human.

The bot acts as a friendly sales consultant — it greets customers, understands what they're looking for, collects their details conversationally (never asking the same thing twice), searches for matching products within their budget, and sends the lead data to the business via email + Google Sheets.

**Built for:** A jewellery business — but easily adaptable to any retail/e-commerce business.

---

## ✨ Key Features

### 🤖 Intelligent Conversational AI
- **Natural dialogue** — Asks only one question at a time, remembers everything the customer says
- **Smart memory** — Never asks for information the customer already provided
- **Context-aware** — If customer says "I want gold bangles", the bot knows the product and moves to the next question
- **Multi-language understanding** — Processes natural language inputs in various formats

### 📱 Multi-Platform Support
| Platform | How It Works |
|----------|-------------|
| **Instagram** | Receives DMs via webhook, responds automatically |
| **WhatsApp** | Integrates via webhook, same AI agent handles both |
| **Unified AI** | Single AI brain handles both platforms seamlessly |

### 🎯 Automated Lead Collection
The AI naturally collects 5 key data points through conversation:

```
1. 👤 Customer Name
2. 🛍️ Product Interest (necklace, bangles, rings, earrings, etc.)
3. 🏙️ City
4. 📱 Phone Number
5. 💰 Budget
```

Once all 5 are collected → automatically searches products → shows options → logs the lead.

### 🔍 Smart Product Search
- Searches product catalog based on customer's budget
- Shows products within ±20% of stated budget
- Includes direct links to product categories
- Supports multiple product types: necklaces, harams, bangles, rings, earrings, chains

### 📊 Automated Lead Management
- **Google Sheets** — Every lead auto-logged with timestamp, name, product, city, phone, budget
- **Email Alerts** — Instant Gmail notification with formatted lead details for every new lead
- **Structured Data Extraction** — AI output parsed for clean CRM-ready data

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────┐
│              AI SALES AGENT WORKFLOW (16 Nodes)           │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  📱 INPUT LAYER                                          │
│  ┌────────────────┐    ┌────────────────┐               │
│  │ Instagram DM    │    │ WhatsApp Msg   │               │
│  │ (Webhook)       │    │ (Webhook)      │               │
│  └───────┬────────┘    └───────┬────────┘               │
│          └──────────┬──────────┘                         │
│                     ▼                                    │
│          ┌────────────────────┐                          │
│          │ 🔀 Merge Webhooks  │                          │
│          └────────┬───────────┘                          │
│                   ▼                                      │
│  ┌──────────────────────────────────────┐               │
│  │         🧠 AI SALES AGENT            │               │
│  │    OpenAI GPT + Buffer Memory        │               │
│  │    + Product Search Tool             │               │
│  │                                      │               │
│  │  Modes:                              │               │
│  │  • Greeting & Engagement             │               │
│  │  • Lead Qualification                │               │
│  │  • Product Recommendation            │               │
│  │  • Data Collection                   │               │
│  └──────────┬───────────────────────────┘               │
│             ▼                                            │
│  ┌────────────────────┐                                  │
│  │ 📋 Extract Customer │                                  │
│  │    Data (Parser)    │                                  │
│  └──────┬──────┬──────┘                                  │
│         ▼      ▼                                         │
│  ┌──────────┐ ┌──────────┐  ┌──────────────────┐       │
│  │📧 Gmail  │ │📊 Sheets │  │🔀 Route by       │       │
│  │Lead Alert│ │Lead Log  │  │   Platform        │       │
│  └──────────┘ └──────────┘  └────┬────────┬────┘       │
│                                  ▼        ▼             │
│                           Instagram  WhatsApp           │
│                            Reply      Reply             │
└──────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Workflow Engine** | n8n | Orchestrates the entire sales pipeline (16 nodes) |
| **AI Model** | OpenAI GPT | Natural conversation + lead qualification |
| **Memory** | Buffer Window Memory | Maintains conversation context across messages |
| **Product Search** | Custom LangChain Tool | Searches product catalog by type and budget |
| **Messaging** | Instagram Graph API | Receives and responds to Instagram DMs |
| **Messaging** | WhatsApp Business API | Receives and responds to WhatsApp messages |
| **Lead Storage** | Google Sheets | Automated lead logging with timestamps |
| **Notifications** | Gmail API | Instant email alerts for new leads |
| **Data Processing** | JavaScript (Code nodes) | Customer data extraction and response routing |

---

## 💬 Conversation Flow Example

```
Customer: Hi, I'm looking for gold bangles

Bot: Beautiful choice! 😊 May I know your name?

Customer: I'm Priya

Bot: Nice to meet you, Priya! Which city are you from?

Customer: Chennai

Bot: Great! Could you share your phone number so we can 
     assist you better?

Customer: 9876543210

Bot: Thanks, Priya! What's your approximate budget for 
     the gold bangles?

Customer: Around 50,000

Bot: Wonderful! Let me find some options for you... 🔍

     Here are some beautiful gold bangles in your range:
     
     1. 💎 Classic Gold Bangles (Set of 2) — ₹42,000
     2. 💎 Designer Antique Bangles — ₹48,000  
     3. 💎 Ruby Stone Gold Bangles — ₹55,000
     
     Would you like to visit our store to try these on?

     [Lead automatically saved to Google Sheets + Email sent]
```

**What happens behind the scenes:**
- AI extracts structured data: Name, City, Phone, Budget, Product
- Product search tool queries catalog within budget range
- Lead logged to Google Sheets with timestamp
- Email alert sent to business owner immediately

---

## 🚀 Setup & Installation

### Prerequisites
- [n8n](https://n8n.io/) instance (self-hosted or cloud)
- [OpenAI API Key](https://platform.openai.com/api-keys)
- [Instagram Graph API](https://developers.facebook.com/) — Business account + App
- [WhatsApp Business API](https://developers.facebook.com/) — Business account
- [Google Sheets API](https://developers.google.com/sheets/api) — OAuth2 credentials
- [Gmail API](https://developers.google.com/gmail/api) — OAuth2 credentials

### Step 1: Import the Workflow
1. Download `Instagram_WhatsApp_AI_Sales_Agent.json` from this repo
2. Open your n8n instance
3. Go to **Workflows** → **Import from File**
4. Select the JSON file

### Step 2: Configure Credentials

| Credential | Where to Set Up |
|-----------|----------------|
| OpenAI API | console.openai.com → API Keys |
| Instagram Graph API | developers.facebook.com → Your App |
| WhatsApp Business API | developers.facebook.com → WhatsApp |
| Google Sheets OAuth2 | console.cloud.google.com → APIs |
| Gmail OAuth2 | console.cloud.google.com → APIs |

### Step 3: Update Configuration
1. Replace `YOUR_EMAIL@gmail.com` in the Gmail node with your email
2. Create a Google Sheet with columns: `Date | Time | Customer Name | Product/Jewelry Type | City | Phone | Budget | Platform`
3. Update the Google Sheet ID in the "Append row in sheet" node
4. Configure your Instagram/WhatsApp webhook URLs

### Step 4: Customize for Your Business
1. Edit the AI Agent's system prompt to match your business:
   - Change the business name and consultant name
   - Update product categories
   - Modify conversation style
2. Update the `search_grt_products` tool with your actual product catalog
3. Adjust the email notification template

### Step 5: Activate
1. Connect all credentials in n8n
2. Click **Activate** on the workflow
3. Test by sending a DM to your Instagram business account

---

## 🔧 Customization Guide

### Change Business Type
This bot works for **any retail business**. To adapt:

1. **Update the AI prompt** — Change "jewellery" to your product type
2. **Update product catalog** — Replace the product database in `search_grt_products` with your inventory
3. **Update data fields** — Modify what information the bot collects (e.g., add size, color, delivery address)

### Add More Platforms
The webhook-based architecture supports adding:
- Facebook Messenger
- Telegram
- Website live chat
- Any platform with a webhook API

### Connect to Real CRM
Replace Google Sheets with:
- HubSpot API
- Salesforce API
- Zoho CRM API
- Any CRM with REST API support

---

## 📁 Project Structure

```
├── Instagram_WhatsApp_AI_Sales_Agent.json   # n8n workflow (import this)
├── README.md                                  # This file
├── LICENSE                                    # MIT License
└── screenshots/                               # Screenshots (optional)
    ├── workflow-overview.png
    ├── conversation-demo.png
    └── lead-sheet-example.png
```

---

## 📈 Business Impact

| Metric | Before (Manual) | After (AI Agent) |
|--------|-----------------|------------------|
| **Response Time** | 2-24 hours | Instant (< 3 seconds) |
| **Availability** | Business hours only | 24/7/365 |
| **Lead Capture Rate** | ~30% (missed DMs) | ~95% (every message gets a response) |
| **Data Collection** | Manual entry, inconsistent | Automated, structured, complete |
| **Cost per Lead** | Staff salary | ~₹0.5 per conversation (API costs) |

---

## 🤝 Contributing

Ideas for improvements:
- [ ] Add image recognition for product photos sent by customers
- [ ] Integrate with payment gateways for direct ordering
- [ ] Add appointment booking for store visits
- [ ] Multi-language support (Tamil, Hindi, Telugu)
- [ ] Connect to real-time inventory management system
- [ ] Add follow-up automation (if customer doesn't respond in 24hrs)

---

## 👤 Author

**Ragul Varatharajan** — AI Automation Specialist

- 🔗 LinkedIn: [linkedin.com/in/ragulvaratharajan](https://www.linkedin.com/in/ragulvaratharajan/)
- 💻 GitHub: [github.com/RagulRajan](https://github.com/RagulRajan)
- 🛠️ Skills: n8n • LangChain • Python • Claude API • OpenAI API • AI Agents • Prompt Engineering

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">
  <b>Built with 🤖 AI + ⚡ n8n Automation</b><br>
  <i>If you found this useful, give it a ⭐!</i>
</p>
