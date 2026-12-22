# Glovo: when an automated "no" ends the conversation

**Product teardown** · Glovo Spain, post-order help flow 
*Independent work, not affiliated with Glovo. Researched December 2026.*

2-minute summary below. The [full case study](full-case-study.md) has the evidence, numbers and sources (about 15 minutes).

---

## The problem

I ordered in Barcelona, a sauce was missing, and I reported it with a photo. An automated check said no refund. It didn't say why I wasn't eligible, and the chat ended. The agent in the chat couldn't overrule the system. My escalation got "as soon as possible", a reply I was never notified about, and a request to send the photos again. When I pushed back, the escalation agent apologised and gave me a €2.56 credit, almost two weeks after the order.

**3 contacts and almost 2 weeks for a €2.56 credit.**

It's not only me: **61 of 191** recent Spanish App Store reviews (32%) are about support after an order problem, the largest theme.

## Three insights

1. **The flow answers a question the customer didn't ask.** I never asked for a refund, and nobody asked what I wanted. The system only checked "refund: yes or no", said no and closed the chat. I didn't feel heard.
2. **The right answer was two weeks away.** The first agent couldn't overrule the system. The escalation agent could, and refunded me. That authority belongs at the first "no".
3. **In food, evidence perishes.** A photo request seen days later can't be met. Capture evidence once, at first contact, and keep it with the case.

## Why it matters

- **Cost:** in my case, the rejection saved nothing. Glovo credited €2.56 anyway, after 3 agent contacts. At public benchmarks of €2 to €8 per contact, that path cost about **€9 to €27**, vs about **€4** to credit me at the first contact. Sources in the full case study.
- **Timing:** Spain's Customer Service Act (Ley 10/2025) applies from **28 Dec 2026**: a person on request, and reasoned answers to complaints.

## Today vs proposed

```mermaid
flowchart TD
    subgraph Today
        A1["Report missing item + photo"] --> B1{"Automated check"}
        B1 -->|No| C1["No reason why I wasn't eligible"]
        C1 --> D1["Chat ends"]
        D1 --> E1["Separate request<br/>reply 'as soon as possible'"]
        E1 --> F1["Reply with no notification<br/>asks for photos again"]
        F1 --> H1["€2.56 credit<br/>almost 2 weeks later"]
    end
    subgraph Proposed
        A2["Report + choose what you want<br/>tell restaurant, credit or refund"] --> B2{"Automated check"}
        B2 -->|Yes| G2["Resolved"]
        B2 -->|No| C2["Reason shown, chat stays open"]
        C2 --> D2{"Accept?"}
        D2 -->|Yes| G2
        D2 -->|No| E2["Person who can overrule<br/>history attached, reply time shown"]
        E2 --> G2
    end
```

## What I'd do

**Phase 1: fix the exit (a few weeks, mostly UX)**
- Ask what the customer wants before deciding
- Take a live photo at first contact, with gallery as backup
- Explain every "no"
- Don't end the chat without the customer's OK, or until a set time passes with no reply
- Disputes go to a person who can overrule, with the case history attached
- Show the expected reply time and notify on reply

**Phase 2: smarter decisions (after a baseline)**
- Auto-credit small claims (under ~€5) from customers with a clean history
- Use the restaurant's missing-item history

**Not building:** a person reviewing every claim, refunds for everyone, or a new risk model before there's data.

## How I'd measure it

| | Metric |
|---|---|
| **Primary** | Follow-up contacts per complaint |
| **Outcome** | 90-day reorder rate after a complaint, test vs control |
| **Guardrails** | Refund cost per 1,000 orders · abuse rate · human contacts per 1,000 orders |

## Evidence

My own case (recorded as a think-aloud), 191 App Store reviews and 6 interviews. Directional, not representative. Every cost figure is sourced or observed.

→ **[Read the full case study](full-case-study.md)**

---
