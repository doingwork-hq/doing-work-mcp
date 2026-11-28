# Doing Work MCP Server

Run a service shop by text, WhatsApp or voice, with no app to download (`doingwork.work`). Agents handle jobs, quotes, invoices and schedules over MCP, REST, and A2A. You approve anything customer-facing.

Try before you buy: text a job to (208) 783-4027, or start at [doingwork.work/start/](https://doingwork.work/start/). Free to try by text. No card needed. This is a demo, not a free trial.

## Remote MCP Endpoint

- **URL:** `https://doingwork.work/mcp`
- **Transport:** Streamable HTTP (`POST https://doingwork.work/mcp`)
- **MCP Protocol Versions:** `2026-07-28` (`server/discover`), `2025-11-25`, `2025-06-18`
- **Server Card:** [`/.well-known/mcp/server-card.json`](https://doingwork.work/.well-known/mcp/server-card.json)
- **Authentication:** OAuth 2.1 with PKCE and RFC 7591 Dynamic Client Registration (see [`auth.md`](https://doingwork.work/auth.md) and [`/.well-known/oauth-authorization-server`](https://doingwork.work/.well-known/oauth-authorization-server)), plus optional shop-scoped Bearer agent keys (`dwk_...`).
- **Official MCP Registry:** `work.doingwork/shop` 1.0.4

## Quickstart Prompt

Copy and paste this into an always-on agent (such as Meta Muse, Grok Bot, ChatGPT Dots, or Claude Duet):

> Help me set up Doing Work using https://doingwork.work/docs/onboarding/. I need an always-on agent. Check the connection before proceeding. Use what you know about my business, ask for anything needed for setup, and explain how to use it after setup.

Need help connecting your agent? Call **(208) 783-4027** and our AI support agent will walk you through it.

## Key Capabilities

- **Jobs, Scheduling & Dispatch:** Track homes, visits, crew roles, overlap/time-off checks, night-before kit lists, and route ordering.
- **Quotes & Stripe Invoices:** Draft Good/Better/Best options from your price book, send hosted quote signing pages, convert to invoices, and take card or bank payments straight into your shop's own Stripe account.
- **Online Booking & Google Business Profile:** Publish a hosted `/p/book/<slug>` appointment request page for Google Search and Maps (`schedule.setBookingPage`) with ZIP and diagnostic-fee filtering.
- **AI Phone Answering:** 24/7 missed-call answering on a dedicated local business line, plus optional connection of your shop's own Twilio number for live booking, emergency call triage, and arrival texts.
- **Photos, Videos, Job Costing & Customer Hub:** Store agent-written walkthrough summaries, SVG photo markups, time tracking, materials, margin alerts, self-service customer portal links, and maintenance plans.
- **Proactive Checkups:** Read-only `agent.checkup` surface for stale quotes, overdue invoices, double-booked visits, margin flags, and setup nudges.

## Pricing

Flat **$79/month** or **$790/year** (2 months free). 1 assistant phone included, then **$15/month** per extra phone. **0%** Doing Work payment fee.

- No per-worker seat fees
- Unlimited web dashboard, customers, quotes, and invoices
- Standard Stripe processing fees are separate, only when you take online card or bank payments
- There is no free trial. Try before you buy: text a job to (208) 783-4027, or start at [doingwork.work/start/](https://doingwork.work/start/). Free to try by text. No card needed.

Full details: [doingwork.work/docs/pricing/](https://doingwork.work/docs/pricing/)

## Documentation & Discovery

- **Overview for shops:** [doingwork.work/ai/](https://doingwork.work/ai/)
- **Start / demo:** [doingwork.work/start/](https://doingwork.work/start/)
- **Features hub:** [doingwork.work/features/](https://doingwork.work/features/)
- **Agent onboarding guide:** [doingwork.work/docs/onboarding/](https://doingwork.work/docs/onboarding/)
- **Agent guide (all actions):** [doingwork.work/agent-guide.md](https://doingwork.work/agent-guide.md)
- **OpenAPI 3.1 spec:** [doingwork.work/openapi.json](https://doingwork.work/openapi.json)
- **A2A agent card:** [`/.well-known/agent-card.json`](https://doingwork.work/.well-known/agent-card.json)
- **LLM index & full docs:** [`/llms.txt`](https://doingwork.work/llms.txt) · [`/llms-full.txt`](https://doingwork.work/llms-full.txt)
