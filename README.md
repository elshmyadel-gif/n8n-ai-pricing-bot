# n8n AI Pricing Bot (Gmail + WhatsApp)

![Multi-Channel AI Pricing Bot](cover.png)

An n8n workflow that answers customer price questions by **email and WhatsApp** using **only your own price sheet**. If the bot is not sure, a human takes over.

> This repository is a **showcase** (description + screenshots). The ready-to-import workflow JSON and the 7-page setup guide are sold separately, see below.

## The problem

Small wholesalers, shops and B2B sellers get the same question all day: *"How much is X?"*. Answering by hand is slow, and a generic AI chatbot can invent prices, which is worse than no answer.

## The solution

A guarded n8n workflow that looks up the product in your Google Sheet, lets OpenAI write a short friendly reply from **that one row only**, checks the reply in code, and hands anything unclear to your team.

## How it works

1. **Inquiry in:** a new message arrives from **Gmail** or the **WhatsApp Business Cloud API** (plus a test webhook for trying it before connecting accounts). All channels are normalized into one shape: channel, sender, query.
2. **Strict match:** the message is matched against the price sheet by exact SKU or full product name. Exactly one hit = confident; zero or several = not confident.
3. **AI reply with guardrail:** on a confident match, OpenAI (gpt-5-mini by default) drafts a reply from the matched row only. A code guardrail checks that the reply quotes the exact sheet price, contains no other prices and leaks nothing internal. If a check fails, a fixed template reply is used instead.
4. **Human hand-off:** no match or several matches → the customer gets a polite "a team member will follow up" reply and the team gets an email.
5. **Log:** every inquiry is logged to an n8n Data Table (optional Google Sheets log).
6. **Reply on the same channel:** email replies are saved as **Gmail drafts** in the same thread for review; WhatsApp replies go out through the Cloud API.

**Private columns stay private:** supplier, cost and margin columns can live in the same sheet. Only a whitelist of public columns (SKU, product, unit, price, MOQ, lead time, stock) ever reaches the AI, the reply or the log.

## Architecture

```
Gmail Trigger ─┐
WhatsApp Trigger ─┼─> Normalize Inquiry ─> Google Sheets (price rows) ─> Strict Product Match ─> Confident?
Test Webhook ─┘                                                                          │
                                         yes ─> OpenAI draft ─> Guardrail check ─┐       │ no
                                                                                 ├─> Log (Data Table / Sheets) ─> Route reply by channel
                                         no  ─> Polite hand-off reply + team email ┘                          ├─> Gmail draft
                                                                                                             ├─> WhatsApp Cloud API message
                                                                                                             └─> JSON (test webhook)
```

![The n8n workflow](workflow.png)

![How it works](how-it-works.png)

## Tech stack

n8n · OpenAI (gpt-5-mini) · WhatsApp Business Cloud API · Gmail · Google Sheets · n8n Data Tables · Webhooks · JavaScript (Code nodes)

## Demo notes

- 🎬 Short demo video (about 20 seconds, no audio): [demo.mp4](demo.mp4)
- Built and tested on n8n Cloud with demo data (4 sample products) and credentials disconnected in the screenshots.
- The test webhook returns the full result as JSON, so the flow can be tried with one POST request before connecting any account.
- Honest limits: no fuzzy "similar product" matching (vague questions go to a human by design), no totals/discounts/order taking, email replies are drafts.

## Get the template

**Get the ready-to-import template + setup guide:** https://elshmyad.gumroad.com/l/ehyowq

## Need it customized?

Need it customized for your business (your price sheet, your channels, Arabic replies, extra steps)? **Contact me on Upwork:** https://www.upwork.com/freelancers/~011bcf410d0f89e768
