<h1 align="center">Andrii Berendiaiev</h1>
<p align="center"><strong>AI Automation Specialist · n8n · AI Agents · CRM Integrations</strong></p>
<p align="center">
  <a href="https://orchid-helenium-332.notion.site/Andrii-Berendiaiev-AI-Automator-n8n-AI-Agents-40e3ae197da4812e816bf25cb19262a1"><img alt="View my portfolio on Notion" src="https://img.shields.io/badge/Notion-Portfolio-5746BA?style=for-the-badge"></a>
  <a href="https://freelancehunt.com/freelancer/kertomaj.html"><img alt="Contact me on Freelancehunt" src="https://img.shields.io/badge/Freelancehunt-Contact-373080?style=for-the-badge"></a>
</p>

I build n8n workflows for sales and support teams. My projects connect the places where customers reach out with the tools teams use to follow up.

## Featured workflow · [Lead routing](https://github.com/kertomaj/n8n-ai-lead-routing)

A prospect submits a website form. The workflow evaluates the request, records the lead and routes follow-up actions based on the result.

```mermaid
flowchart TD
  A[Website form] --> B[n8n webhook]
  B --> C[Evaluate and route lead]
  C --> D[Zoho CRM]
  C --> E[Telegram alert]
  C --> F[Klaviyo profile]
  C --> G[Google Sheets log]
  style C fill:#373080,color:#fff,stroke:#a5b4fc
```

[View the lead routing case study ↗](https://orchid-helenium-332.notion.site/41e3ae197da48178a3fde730be5e3abe)

## More portfolio projects

| Project | What the workflow does |
| --- | --- |
| [Call analysis](https://github.com/kertomaj/n8n-ai-call-analysis) | Transcribes recordings with AssemblyAI and labels calls by topic and sentiment in an n8n data table, then marks the source row as done in Google Sheets. |
| [Support ticket routing](https://github.com/kertomaj/n8n-ai-ticket-routing) | Classifies requests, tracks response deadlines and escalates overdue tickets through Slack and Gmail. |
| [BANT sales agent](https://github.com/kertomaj/n8n-bant-sales-agent) | Asks about budget, decision authority, needs and timing, then creates a lead in Zoho CRM. |
| [Email assistant](https://github.com/kertomaj/n8n-ai-email-assistant) | Assigns a P1–P4 priority, flags messages for human review and prepares Gmail drafts. |
| [Telegram shop assistant](https://github.com/kertomaj/n8n-telegram-shop-assistant) | Answers questions about a sample embroidered clothing store and remembers earlier messages in the conversation. |

[Browse portfolio examples on Notion ↗](https://orchid-helenium-332.notion.site/Andrii-Berendiaiev-AI-Automator-Portfolio-40e3ae197da4812e816bf25cb19262a1)

## Tools I use

- **Automation** · Self-hosted n8n, Docker, JavaScript, REST APIs, webhooks
- **AI and data** · OpenRouter, OpenAI, AssemblyAI, PostgreSQL
- **Business tools** · Zoho CRM, Klaviyo, Google Workspace, Telegram Bot API

I’m currently exploring document retrieval with Qdrant and how AI agents can use tools through MCP.

## Training

**[AI Automator · GoIT](certificates/GoIT-AI-Automator.pdf)** · 21 December 2026 · Certificate ID 49354

243 hours of training and four individual projects covering AI agents, marketing, sales and customer support automation.

## Beyond workflows

I also built [Deep Indigo Glass](https://github.com/kertomaj/deep-indigo-glass-n8n), a custom CSS theme for the n8n editor.

**Have a workflow in mind?** [Send me a short brief](https://freelancehunt.com/freelancer/kertomaj.html) with the trigger, the apps you use and what should happen next.
