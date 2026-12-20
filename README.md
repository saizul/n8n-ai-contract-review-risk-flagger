# AI Contract Review & Risk Flagger

Five connected n8n workflows review a contract the way a careful business owner would, only faster. Phone numbers, email addresses, NID and bank account numbers are masked first. A free AI model splits the text into clauses (parties, term, payment, late fee, termination, liability, IP, confidentiality, non-compete, governing law, auto-renewal and more) and code checks every quote against the original text. A rules engine in code then scores the risks with points you can trace to the exact wording: one-sided termination, unequal notice, unlimited liability, late penalties turned into a yearly rate, automatic renewal, foreign courts, one party deciding disputes, long payment terms, IP that takes your own tools, long non-competes, large or forfeitable advances and missing essential clauses. AI only explains each risk in plain English or Bangla, drafts safer wording and writes the negotiation email and a one-page summary. Not legal advice.

**Live web UI:** https://n8n.saizul.com/webhook/contract-review  
**n8n form version:** https://n8n.saizul.com/form/demo-contract-review  
**Case study:** https://saizul.com/project/?id=ai-contract-review

![Live reviewer: risk gauge, verdict and counts for the sample service agreement, with every risk traced to the contract wording](screenshots/ui-report.webp)

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

## The problem

Small businesses, freelancers and tenants in Bangladesh sign contracts they have not really read. A client sends a 10-page service agreement on WhatsApp, a landlord hands over a Bangla deed on stamp paper, and the pressure is to sign today. The dangerous parts are easy to miss: the client can cancel any time but you must give six months notice, you carry unlimited liability for indirect losses, a 2% per day penalty that works out to more than 700% a year, a contract that renews itself unless you cancel 90 days ahead, Singapore courts, or a landlord whose "decision is final". A lawyer is the right answer for big deals, but most people need a fast first read that tells them what to question and how to ask for it politely.

## Architecture

```mermaid
flowchart LR
  S0["Contract in<br/><small>English or Bangla · PII masked</small>"]
  S1["SW1 · Clause extraction<br/><small>AI splits and classifies clauses</small>"]
  S2["Quote check<br/><small>code verifies every quote, splitter fallback</small>"]
  S3["SW2 · Rules engine<br/><small>code: 15+ explainable risk rules, score /100</small>"]
  S4["Plain explanations<br/><small>AI: what it means, what to ask for</small>"]
  S5["SW3 · Redlines<br/><small>AI safer wording, email, summary</small>"]
  S6["Report<br/><small>gauge · risks · redlines · download</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
  S5 --> S6
  classDef ai fill:#eef0ff,stroke:#5e5ce6
  class S1 ai
  class S4 ai
  class S5 ai
```

Five workflows: one main workflow with the web UI and JSON API, three sub-workflows, and a separate form-entry workflow (an n8n Form Trigger cannot share a workflow with Respond to Webhook nodes, so the form calls the main workflow through Execute Workflow).

| Entry point | URL | Returns |
|---|---|---|
| Custom web UI | `GET /webhook/contract-review` | HTML page (in `ui/index.html`), served by a Respond to Webhook node |
| JSON API | `POST /webhook/contract-review-api` | JSON used by the web UI (CORS enabled, errors returned as `{ok:false,error}`) |
| n8n form | `/form/demo-contract-review` | Form workflow → main workflow → n8n completion page with the result |

## Workflows (5)

| File | Workflow | What it does |
|---|---|---|
| `workflows/sub-1-clause-extraction-ai-quote-check-in-code.json` | CS-C · Contract · 1 Clause extraction (AI) + quote check in code | A free LLM splits the contract into clauses, classifies each one into 17 types and copies a short exact quote plus the key terms (start date, duration, price or rent, payment due, notice period, governing law, disputes). Code normalises both texts (Bangla digits included), keeps only quotes that really appear in the contract, drops duplicates and unknown types, and falls back to a numbered-clause splitter when the AI answer cannot be verified. |
| `workflows/sub-2-risk-rules-engine-code-plain-word-explanations-ai.json` | CS-C · Contract · 2 Risk rules engine (code) + plain-word explanations (AI) | Pure code finds the risks and scores them: missing essential clauses for the contract type, one-sided termination (it works out who holds the right and whether that is you), unequal notice periods, unlimited liability without a cap, late fees converted to a yearly percentage or daily fines, automatic renewal and its cancellation window, foreign law or courts, one party deciding disputes, payment terms over 45 days, IP that includes pre-existing tools, long non-competes, large or non-refundable advances and unilateral price changes. Clauses in your favour are shown but not scored. The free LLM then explains each risk in two sentences and says what to ask for; code falls back to its own text for any missing answer. |
| `workflows/sub-3-redlines-negotiation-email-summary-ai.json` | CS-C · Contract · 3 Redlines, negotiation email, summary (AI) | For every flagged clause a free LLM drafts balanced replacement wording in the language of the contract, plus a polite negotiation email and a one-page plain-language summary grounded in the extracted key terms. Code drops suggestions that only repeat the risky clause, uses tested template wording (English and Bangla) when the model fails, inserts the numbered change list into the email itself and builds the key-terms table. |
| `workflows/main-ai-contract-review-risk-flagger.json` | CASE C · AI Contract Review & Risk Flagger (public demo · main) | Serves the custom review page and a JSON API from one workflow, and is also called by the form workflow. Accepts 300 to 30,000 characters of contract text, detects the contract type (service, rental, NDA, supply, employment), masks phone numbers (Latin and Bangla digits), email addresses, NID and bank account numbers, applies an hourly and daily rate limit, runs the three sub-workflows in order and returns friendly errors as JSON. |
| `workflows/form-entry-public-n8n-form.json` | CS-C · Contract · Form entry (public n8n form) | A separate workflow with an n8n Form Trigger (an n8n form cannot share a workflow with Respond to Webhook nodes). It collects your side, contract type, language and the contract text, calls the main workflow through Execute Workflow and shows the review on the n8n completion page. |

### Workflow canvases

**Main workflow: web UI, JSON API and form caller share one pipeline of three sub-workflows**

![Main workflow: web UI, JSON API and form caller share one pipeline of three sub-workflows](screenshots/workflow-main.webp)

**Sub-workflow 1: AI clause extraction with every quote checked in code**

![Sub-workflow 1: AI clause extraction with every quote checked in code](screenshots/workflow-sw1-extract.webp)

**Sub-workflow 2: risk rules engine in code, plain-word explanations by a free model**

![Sub-workflow 2: risk rules engine in code, plain-word explanations by a free model](screenshots/workflow-sw2-risk.webp)

**Sub-workflow 3: redlines, negotiation email and summary with code guards**

![Sub-workflow 3: redlines, negotiation email and summary with code guards](screenshots/workflow-sw3-redlines.webp)

**Form entry workflow: public n8n form that calls the main workflow**

![Form entry workflow: public n8n form that calls the main workflow](screenshots/workflow-form.webp)

### More screenshots

**Risks found by the rules engine, each with a plain explanation and what to ask for**

![Risks found by the rules engine, each with a plain explanation and what to ask for](screenshots/ui-risks.webp)

**Redlines: the current wording next to safer wording drafted by AI and checked by code**

![Redlines: the current wording next to safer wording drafted by AI and checked by code](screenshots/ui-redlines.webp)

**Negotiation email, one-page summary with key terms, and the clause table with quote checks**

![Negotiation email, one-page summary with key terms, and the clause table with quote checks](screenshots/ui-email-clauses.webp)

**Bangla rental deed reviewed as the tenant: explanations, redlines and email in Bangla**

![Bangla rental deed reviewed as the tenant: explanations, redlines and email in Bangla](screenshots/ui-bangla-rental.webp)

**Start screen with the sample service agreement loaded**

![Start screen with the sample service agreement loaded](screenshots/ui-start.webp)

## Try the demo

1. Open the live contract reviewer and press "Service agreement sample": a fictional agreement between a Dhaka software company and a food company with several unfair clauses.
2. Keep "Service provider / vendor" as your side and press Review contract. The risk gauge, verdict and every flagged clause appear in about 10 to 30 seconds.
3. Open "Show the contract wording" under any risk to see the exact text that triggered the rule, then scroll to the redlines to compare the current and safer wording side by side.
4. Copy the negotiation email or download the whole report as a text file.
5. Press "Bangla rental sample" to review a fictional Mirpur flat rental deed in Bangla as the tenant, with the explanations, email and summary in Bangla.
6. Paste your own contract (fictional names only). Phone, email, NID and bank numbers are masked before any AI call. This is not legal advice.

## What it changes

- Every risk comes from a fixed rule with points and the exact wording as evidence, not from an AI opinion
- Quotes are checked against the original text, so the clause table shows only what the contract really says
- Works on English and Bangla contracts, with explanations, redlines and email in either language
- Knows which side you are on: a one-sided clause in your favour is marked as such, not counted against you
- Late fees are turned into a yearly rate (2% a day is about 730% a year) so the real cost is obvious
- Ready-to-send negotiation email with a numbered change list and safer wording for every flagged clause
- Personal numbers are masked before AI, and the page says clearly that it is not legal advice

## Run it on your own n8n

1. Create two credentials in n8n: **Groq** (free key from console.groq.com) and **OpenRouter** (free key from openrouter.ai). Only free models are used: Groq `openai/gpt-oss-120b` and `openai/gpt-oss-20b`, with OpenRouter `:free` NVIDIA Nemotron as the automatic fallback.
2. Import the JSON files from `workflows/` in this order: the three sub-workflows, then the main workflow, then the form entry:
   - `workflows/sub-1-clause-extraction-ai-quote-check-in-code.json` — CS-C · Contract · 1 Clause extraction (AI) + quote check in code
   - `workflows/sub-2-risk-rules-engine-code-plain-word-explanations-ai.json` — CS-C · Contract · 2 Risk rules engine (code) + plain-word explanations (AI)
   - `workflows/sub-3-redlines-negotiation-email-summary-ai.json` — CS-C · Contract · 3 Redlines, negotiation email, summary (AI)
   - `workflows/main-ai-contract-review-risk-flagger.json` — CASE C · AI Contract Review & Risk Flagger (public demo · main)
   - `workflows/form-entry-public-n8n-form.json` — CS-C · Contract · Form entry (public n8n form)
3. Open every HTTP Request node and select your Groq or OpenRouter credential (the files contain placeholders, never keys).
4. In the main workflow, point each *Execute Workflow* node to the imported sub-workflow, and in the form-entry workflow point *Run the main workflow* to the imported main workflow (n8n may give imported workflows new ids).
5. In the *Serve the web UI* node, change the API URL inside the HTML to your own `/webhook/...-api` address (or regenerate everything from `generator/`).
6. Publish the sub-workflows, then the main workflow, then the form entry, and open the webhook URL in a browser.

`generator/` holds the Python that builds every workflow JSON and the web UI (`SZ_OUT=out python3 projects_e.py`; it imports `szlib.py`, the shared helpers in `projects_c.py`, `ui_e.py` and the shared styles in `ui_c.py` / `ui_b.py`). Every public entry point has an hourly and daily rate limit and validates its input. All sample data is fictional.

## FAQ

**Is this legal advice?**  
No. It is a fast first read that flags common risks with fixed rules and explains them with a free AI model. It can miss things. For anything important, ask a qualified lawyer, and use this report to prepare your questions.

**How is the risk score calculated?**  
In code, not by AI. Each rule adds points when it fires: for example unlimited liability 15, one-sided termination 14, a missing payment, termination or liability clause 10, foreign courts 8, a late fee above 36% a year 10. The total is capped at 100. Below 25 is low risk, 25 to 49 medium, 50 and above high. Clauses that favour your side are listed but add no points.

**Can it read Bangla contracts?**  
Yes. Clause detection, the rules and quote checking work on Bangla text and Bangla digits (for example "যেকোনো সময়", "নোটিশ", "জরিমানা", "অগ্রিম", "সিদ্ধান্তই চূড়ান্ত"). You can also choose Bangla output for an English contract.

**What happens to personal data in the contract?**  
Phone numbers (Latin and Bangla digits), email addresses, NID and bank account numbers are replaced with tags like [phone] before any AI call. The demo does not store the contract. In production it can run on your own server with a model of your choice.

**What if the free AI model is busy or wrong?**  
Every AI step has guards. If the clause extraction cannot be verified, a code splitter is used. Missing explanations and redlines fall back to tested template text, and redlines that only repeat the risky clause are replaced. The risk score never depends on the AI.

**Can this be connected to my real workflow?**  
Yes. Contracts can arrive from email, Google Drive or a WhatsApp number, the report can go to Slack or WhatsApp, High items can be routed to your lawyer for review, and the rules can be tuned for your industry and your standard terms.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. Want this connected to your real systems? https://saizul.com/ai-automation-services/ · https://saizul.com/contact/

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
