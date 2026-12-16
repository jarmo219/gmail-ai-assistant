# Gmail AI Assistant

**A personal inbox and calendar assistant that triages email, drafts replies in my voice and writes prep notes for upcoming events, all in one mobile-friendly morning dashboard.**

Designed and built by [Jarmo Crivelli](https://www.linkedin.com/in/jcrivelli/) · Python · Flask · Claude API · Gmail and Google Calendar APIs

> **About this repository:** this is a public overview of a personal project. The source code is kept private because it runs against my own Gmail and Calendar accounts. No real email or calendar data appears here.

---

## The problem

Every morning starts with the same three questions: what in my inbox actually needs me today, what do I need to reply to, and what is coming up this week that I need to prepare for?

Answering them means scanning 20 or more emails, mentally sorting the urgent from the promotional, and cross-checking the calendar. I wanted that work done before I open my laptop, with a human (me) still making every decision.

---

## What it does

- **Triages the inbox.** Each new email is classified as **Urgent**, **Normal** or **Low**, flagged if it needs a reply, and given a one-sentence reason for its rating.
- **Drafts replies.** For emails that need a response, it writes a ready-to-edit draft in my voice, with clear `[ADD DETAIL HERE]` placeholders wherever it lacks information. Nothing is ever sent automatically.
- **Prepares me for the week.** Each calendar event for the next seven days gets a short prep note: what it is, what to bring or do, travel details and when to start getting ready.
- **Delivers it all in one dashboard,** refreshed automatically every morning, with summary counts, Inbox and Planner tabs, keyword search, priority filters, "mark as done" and one-tap copy for drafts. It is designed to be read on a phone.

---

## How it works

```mermaid
flowchart LR
    subgraph Google["Google APIs (OAuth)"]
        G1[Gmail<br/>latest 20 inbox emails]
        G2[Calendar<br/>next 7 days, read-only]
    end

    subgraph App["Flask web app"]
        S[Scheduler<br/>daily 7am refresh]
        P1[Priority analysis]
        P2[Draft replies<br/>only if a reply is needed]
        P3[Event prep notes]
        C[(Dashboard cache)]
    end

    subgraph AI["Claude API"]
        L[Claude Haiku]
    end

    D[Password-protected<br/>mobile dashboard]

    S --> G1 & G2
    G1 --> P1 --> P2
    G2 --> P3
    P1 & P2 & P3 <--> L
    P1 & P2 & P3 --> C --> D
```

**Structure.** The app is split into small modules, each with one responsibility:

| Module | Responsibility |
|---|---|
| `app.py` | Web routes, login, Google OAuth flow, scheduler, dashboard cache |
| `gmail_helper.py` | Fetches and decodes emails, runs the triage pipeline, sorts by priority |
| `calendar_helper.py` | Fetches upcoming events, formats times, generates prep notes |
| `ai_helper.py` | The single gateway to the Claude API, plus the three prompt designs |

---

## Design choices

**One gateway to the model.** Every AI call goes through a single function that handles authentication, timeouts (30 seconds), error capture and retries with increasing back-off. A pause between calls keeps the app within API rate limits.

**Structured output, verified.** The triage prompt asks the model for JSON only, with exact definitions for each category:

```json
{
  "priority": "URGENT",
  "needs_reply": "YES",
  "reason": "The sender needs a decision before Friday's deadline."
}
```

*(Illustrative example.)* The code doesn't trust that format blindly. It strips stray Markdown fences, parses the JSON and checks every value against the allowed set before anything reaches the dashboard.

**Temperature matched to the task.** Classification runs at 0.1 for consistency, prep notes at 0.3 and reply drafts at 0.4, where a little variety makes the writing sound more natural.

**Human in the loop.** The assistant drafts and recommends, and I decide and send. The dashboard offers a copy button, not a send button.

**Privacy by default.**
- Only the first 300 characters of each email body are sent to the model, which is enough to classify but limits exposure of sensitive content.
- Calendar access is read-only.
- API keys, OAuth tokens and the dashboard password live in environment variables and are excluded from version control.
- The dashboard sits behind a login.

---

## How it evolved

1. **Notebook prototype.** The first version was a Google Colab notebook. Each cell did one step (connect, fetch, classify, draft, prep), and the final cell generated a self-contained HTML dashboard to open on my phone.
2. **Polished dashboard.** Version two added tabs, search, priority filters, "mark as done" and copy-to-clipboard, all in plain JavaScript with no server needed.
3. **Web app.** The notebook logic was refactored into reusable modules behind a Flask app, with a proper Google OAuth flow, a password-protected dashboard and a scheduler that refreshes everything at 7am, so the briefing is ready before I wake up.

---

## What I learned

- **"Respond with JSON only" is a request, not a guarantee.** Models sometimes wrap output in code fences or drift from the expected values, so parsing and validation belong in code, not in the prompt.
- **Email is untrusted input.** Anything in an email body ends up inside a prompt. That makes prompt injection a real design concern for any assistant that reads mail, and a strong argument for keeping a human between the model's output and any action.
- **A prototype notebook is a great specification.** Building cell by cell made each step easy to test, and the refactor into modules was mostly reorganisation, not rewriting.
- **The most useful AI feature was the smallest one.** The one-line "reason" for each priority rating did more for trust than anything else. Being able to see *why* the model called something urgent is what made me rely on it.

---

## What I would build next

- **Fail visibly.** If the model can't classify an email, show it as "Unclassified" rather than quietly defaulting to Normal.
- **Least-privilege access.** Narrow Gmail access to read-only, since the app never changes the mailbox.
- **Persistent storage** in place of the in-memory cache, so a restart doesn't lose the morning's analysis.
- **Background refresh** so a manual refresh doesn't block the page while 20 emails are analysed.
- **Prompt-injection defences,** such as clearly separating email content from instructions and flagging emails that try to address the assistant directly.

---

## Tech stack

| Area | Tools |
|---|---|
| Language and web | Python, Flask, Gunicorn |
| AI | Claude API (Haiku), direct HTTP integration |
| Data sources | Gmail API, Google Calendar API, Google OAuth 2.0 |
| Scheduling | APScheduler |
| Front end | HTML, CSS, vanilla JavaScript (mobile-first) |
| Prototype | Google Colab |

---

## About me

I'm Jarmo Crivelli, a strategic partnerships and go-to-market professional with 15+ years at companies including AWS and IBM, and a former software developer. I build tools like this to stay hands-on with the AI products I work with, and to understand where they shine and where they need guardrails.

[LinkedIn](https://www.linkedin.com/in/jcrivelli/)

---

© 2026 Jarmo Crivelli. All rights reserved.
