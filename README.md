# Customer Support Agent — Concept Note

## Overview
An AI-powered customer support agent that plugs into WhatsApp, Telegram, or web chat to handle customer inquiries 24/7. Businesses configure it with their FAQs, products, and policies — the agent handles first-line support and escalates complex issues to humans.

## Problem
East African SMEs lose customers because they can't respond fast enough on WhatsApp/Telegram. Hiring 24/7 support staff is expensive. Customers expect instant replies.

## Solution
A configurable AI agent that:
- Answers FAQs from a knowledge base (products, services, pricing, hours, location)
- Handles order status inquiries
- Collects customer information and creates support tickets
- Escalates to human agents when it can't help
- Supports multiple languages (English, Luganda, Swahili)
- Works on WhatsApp, Telegram, and web embed

## Architecture
```
┌─────────────────────────────────────────────┐
│              Customer Support Agent           │
├─────────────────────────────────────────────┤
│  Channels        │  Core Engine              │
│  ├─ WhatsApp     │  ├─ LLM Provider (any)    │
│  ├─ Telegram     │  ├─ Knowledge Base (RAG)   │
│  └─ Web Widget   │  ├─ Conversation Memory    │
│                  │  ├─ Escalation Logic       │
│  Config          │  └─ Analytics/Logging      │
│  ├─ config.yaml  │                           │
│  ├─ knowledge/   │  Integrations             │
│  └─ templates/   │  ├─ Email notifications    │
│                  │  └─ Webhook callbacks      │
└─────────────────────────────────────────────┘
```

## Tech Stack
- **Runtime:** Node.js
- **LLM:** Any provider (OpenAI, Anthropic, Google, local models via Ollama)
- **Knowledge Base:** Markdown/JSON files + vector embeddings (ChromaDB or in-memory)
- **Channels:** Baileys (WhatsApp), Telegraf (Telegram), Express (Web widget)
- **Database:** SQLite (conversations, tickets, analytics)
- **Config:** YAML-based configuration

## Configuration (Developer Flow)
```bash
git clone https://github.com/AiStudioUg/customer-support-agent.git
cd customer-support-agent
cp .env.example .env          # Add your LLM API key
nano config/business.yaml     # Add business info, FAQs, products
npm install && npm start
```

### config/business.yaml
```yaml
business:
  name: "Mama's Kitchen"
  description: "Restaurant in Kampala serving local and international cuisine"
  hours: "Mon-Sat 8am-10pm, Sun 10am-8pm"
  location: "Plot 23, Kampala Road, Kampala"
  phone: "+256700000000"

channels:
  whatsapp:
    enabled: true
    phone_number: "+256700000000"
  telegram:
    enabled: true
    bot_token: "YOUR_TELEGRAM_BOT_TOKEN"
  web:
    enabled: true
    port: 3000

llm:
  provider: "openai"  # openai | anthropic | google | ollama
  model: "gpt-4o-mini"
  api_key: "${OPENAI_API_KEY}"

behavior:
  language: "en"  # en | lg | sw | multi
  tone: "friendly"  # friendly | professional | casual
  escalation_after: 3  # escalate after 3 failed attempts
  escalation_email: "owner@example.com"
```

## Browser Extension (Non-Technical Flow)
- Install from Chrome Web Store / Firefox Add-ons
- Click extension icon → Enter business details in wizard
- Add LLM API key (with link to get one)
- Extension injects chat widget on their website
- Dashboard shows conversations and analytics

## Monetization on Marketplace
- **Free tier:** 100 conversations/month, 1 channel
- **Pro tier:** Unlimited conversations, all channels, analytics — $15/month
- **Enterprise:** Custom integrations, SLA — custom pricing

## File Structure
```
customer-support-agent/
├── README.md
├── LICENSE
├── .env.example
├── package.json
├── config/
│   ├── business.yaml.example
│   └── knowledge/
│       ├── faq.md
│       ├── products.md
│       └── policies.md
├── src/
│   ├── index.js
│   ├── agent/
│   │   ├── core.js          # Main agent logic
│   │   ├── knowledge.js     # RAG/knowledge base
│   │   ├── memory.js        # Conversation memory
│   │   └── escalation.js    # Escalation handling
│   ├── channels/
│   │   ├── whatsapp.js
│   │   ├── telegram.js
│   │   └── web.js
│   ├── db/
│   │   └── sqlite.js
│   └── utils/
│       ├── config.js
│       └── logger.js
├── extension/               # Browser extension
│   ├── manifest.json
│   ├── popup/
│   ├── content/
│   └── background/
├── docs/
│   ├── setup.md
│   ├── configuration.md
│   ├── channels.md
│   ├── knowledge-base.md
│   └── deployment.md
└── tests/
```

## Success Metrics
- Agent resolves 70%+ of inquiries without human intervention
- Average response time < 3 seconds
- Setup time < 15 minutes for developers, < 5 minutes via extension

## Target Users
- Restaurants, shops, clinics in Kampala
- E-commerce businesses on Instagram/WhatsApp
- Service providers (plumbers, electricians, tutors)
- Any SME with a WhatsApp business number
