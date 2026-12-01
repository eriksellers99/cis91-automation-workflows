# Final Project Proposal: Aurora Support Triage

**Student:** Erik Sellers · **Project idea:** #2 Smart Email Triage System (extended)

**One sentence:** Aurora Support Triage is an n8n system that reads incoming customer emails for a small coffee roaster, uses AI to classify and draft answers from the company FAQ, sends safe replies automatically, and sends risky ones (angry customers, VIPs, low-confidence answers) to a human for approval before anything goes out.

## 1. Problem Statement

Aurora Coffee Roasters (a fictional small online roaster, used as a realistic stand-in) gets support emails about orders, returns, subscriptions, products and brewing. Most are repeat questions already answered in the FAQ, but one person reads every email by hand. Replies get slow, answers vary between staff, and urgent messages (damaged orders, angry customers, wholesale leads) sit in the same queue as "what grind size should I use?"

**Who benefits:** *customers* get fast, consistent answers; *support staff* only handle the emails that need a human, with an AI summary already prepared; *the owner* gets a full audit log showing what was answered, by whom, and why.

## 2. Architecture

```mermaid
flowchart LR
  A[Customer email / support form] -->|POST + header secret| W[Webhook Trigger]
  subgraph MAIN["Main workflow: Support Triage"]
    W --> N[Normalize & validate - Code]
    N --> C[AI Classify - OpenRouter LLM]
    C --> P[Parse & sanitize JSON - Code]
    P --> SW{Switch: route}
    SW -->|safe + KB match| AUTO[Auto-reply path]
    SW -->|angry / VIP / low confidence| HITL[Human approval path]
    SW -->|no KB match / out of scope| ESC[Escalate path]
  end
  P -.Execute Workflow.-> KB[[Sub-workflow: KB Retrieval]]
  KB --- DT1[(Data Table: Knowledge Base)]
  AUTO -.-> DR[[Sub-workflow: Draft Reply - LLM]]
  HITL -.-> DR
  HITL --> G1[Gmail: send & wait for approval]
  G1 -->|approved| SEND
  G1 -->|rejected| ESC
  AUTO --> SEND[[Sub-workflow: Send & Log]]
  SEND --> G2[Gmail: send reply]
  ESC --> SL[Slack: alert team + AI summary]
  SEND --> LOG[(Data Table: Interaction Log)]
  ESC --> LOG
  MAIN -. on failure .-> EW[Error workflow: Error Trigger → Format → Log + Slack]
  EW --> DT2[(Data Table: Error Log)]
```

**Workflows (planned ~28 nodes in total):** 1 main workflow, 3 sub-workflows (KB Retrieval, Draft Reply, Send & Log) called with the Execute Workflow node, and 1 Error Trigger workflow.

## 3. External APIs

| Service | How | Why |
|---|---|---|
| **OpenRouter** (DeepSeek / Claude models) | LangChain chat model nodes | Classification, reply drafting and escalation summaries; one credential, so I can switch models to compare cost and quality |
| **Gmail** | Gmail node: *Send* and *Send and Wait for Response* | Sends customer replies, and emails the reviewer an Approve / Reject request (the human-in-the-loop step) |
| **Slack** | Slack node | Alerts the support channel about escalations and workflow errors, with the AI summary attached |

All three use OAuth or API-key credentials stored in **n8n's Credential Manager**. Nothing is hard-coded in nodes. The webhook uses **Header Auth** (a shared secret), so random POSTs get rejected.

## 4. AI Usage

1. **Classifier:** returns structured JSON `{category, urgency, sentiment, is_vip_signal, confidence, reasoning}` at temperature 0, using a prompt with explicit category definitions. *Why AI:* customers phrase the same problem in many ways ("bag arrived split", "coffee everywhere", "box was crushed"), and tone or sarcasm can't be detected with keyword rules. Rules break on wording; an LLM generalizes.
2. **Reply writer:** drafts a reply that is *only* allowed to use the FAQ entries retrieved for that email, and is told to escalate instead of guessing. *Why AI:* natural, on-brand replies tailored to each message, which templates can't produce.
3. **Escalation summarizer:** writes a 3-line summary plus suggested next step for a human. *Why AI:* saves staff reading time on long, emotional emails.

AI output is never trusted blindly. A Code node checks the JSON against an allowed list of categories, clamps confidence to 0–1, and defaults to `other` / human review if the output is malformed. Retrieval is deterministic keyword scoring (explainable, and the matched FAQ IDs are logged), so the model can't invent policy.

## 5. Conditional Logic & Human-in-the-Loop

A Switch node routes each email:
- **Auto-send:** confidence ≥ 0.75, a FAQ match, and neither angry nor VIP.
- **Human approval:** sentiment angry, VIP/wholesale signal, or confidence 0.5–0.75. The reviewer gets the draft by Gmail and can **Approve** (send) or **Reject** (escalate).
- **Escalate:** no FAQ match, out of scope, or a rejected draft. Goes to Slack with the AI summary.

## 6. Risk Assessment

| Risk | Impact | Mitigation |
|---|---|---|
| LLM gives wrong or invented policy | Customer misinformed | Reply grounded only in retrieved FAQ; "escalate, don't guess" rule; angry, VIP and low-confidence emails always go to a human |
| LLM / OpenRouter outage or malformed JSON | Emails stall | Retry on Fail (3×, 2 s); error output → fallback "a human will reply" path; parser defaults to human review |
| Gmail or Slack API failure | Reply or alert not sent | Retry + error output; failure recorded in log with status `send_failed`; Error Trigger workflow alerts |
| Reviewer never responds | Customer waits | Approval wait has a 24 h timeout → auto-escalates to Slack |
| Spam / abuse of webhook | Cost, bad data | Header Auth secret; input validation (required fields, length limit) returns 400 |
| Personal data in logs | Privacy | Log only needed fields (email, category, IDs, status); no message bodies sent to Slack; credentials never in workflow JSON |
| Unhandled crash | Silent failure | Dedicated Error Trigger workflow logs to Error Log table and posts to Slack |

**Logging:** every execution writes one row to the **Interaction Log** Data Table (ID, timestamp, sender, category, urgency, sentiment, confidence, route, matched FAQ IDs, approver decision, delivery status). Failures go to a separate **Error Log** table.

## 7. Timeline

| Week | Milestone |
|---|---|
| 8 | Proposal submitted; set up credentials (OpenRouter, Gmail, Slack); create Data Tables |
| 9 | Happy path: webhook → classify → KB sub-workflow → draft → Gmail send → log |
| 10 | Switch routing, Gmail approval (HITL), Slack escalation, Send & Log sub-workflow |
| 11 | Error handling (retries, error outputs, Error Trigger workflow), webhook auth, run and record 7+ test cases |
| 12 | Documentation, README, export JSON to `final_project/workflows/`, rehearse demo and record a backup video |

**Starting point:** a working prototype of the classify → retrieve → draft → log core already exists (webhook-based AI auto-responder with a 13-entry FAQ). This project adds routing, sub-workflows, human approval, Gmail/Slack integration, webhook security and the error workflow.
