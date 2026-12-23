# Anastasia Tasioudi – AI Agents & Automations portfolio

I am currently following the **AI Agents & Automations** course at **WBS Coding School**. This repository contains my portfolio page and the n8n workflows I have built so far during the course.

**Live portfolio:** https://anastasia-tas-ai-portfolio.netlify.app

**Contact:** [anastasiatasioudi99@gmail.com](mailto:anastasiatasioudi99@gmail.com) · [LinkedIn](https://www.linkedin.com/in/anastasia-tasioudi-5a9948225/)

---

## Projects

### 1. Onboarding Coordinator
Every new hire means 31 onboarding tasks across HR, IT and Marketing, and most of them are still done by hand.
HR fills in **one form**. Fixed workflows create every task in **Notion** with an owner and a due date, send the access requests and inform the manager. A **Communication Agent** drafts the welcome email and the Slack announcement, and **HR approves** them before anything goes out. Every morning, owners of overdue tasks get a reminder and HR gets a summary. A **Status Agent** answers HR's questions through a built-in Notion tool and the **Notion MCP server**, and a separate error workflow posts in Slack if anything fails.

**Tools:** n8n, OpenAI, Notion, Notion MCP, Gmail, Slack
**Workflows:** [`workflows/onboarding-coordinator`](workflows/onboarding-coordinator) · **Video:** [`media/onboarding-coordinator-walkthrough.mp4`](media/onboarding-coordinator-walkthrough.mp4)

### 2. Onboarding Buddy
New employees ask the same questions again and again, and the answers are buried in the company wiki.
An AI chat assistant answers new hires' questions **only from the company wiki** (Confluence), always with a link to the source page. If the wiki has no answer, it offers to open a **Jira ticket** for the right team and logs the gap in **Notion** (native Notion tool node). The chat has its own company design, and a separate error workflow sends an alert email if anything fails.

**Tools:** n8n, OpenAI, Confluence, Jira Service Management, Notion, Gmail
**Workflows:** [`workflows/onboarding-buddy`](workflows/onboarding-buddy)

### 3. AI Idea Scout
Every department has repetitive tasks that AI could take over, but nobody collects or compares them.
A chat assistant **interviews employees** about time-consuming tasks. Each idea is **scored automatically** in a Notion backlog (time saved, feasibility, risk). Every Monday an **AI step chooses the top 5** (guided by the scores, grouping duplicate tasks, one reason per idea) and the AI team gets an email to decide with one click: build a proof of concept (PoC), look at it later, or reject it. The employee is informed automatically.

**Tools:** n8n, OpenAI, Notion, Gmail
**Workflows:** [`workflows/ai-idea-scout`](workflows/ai-idea-scout)

### 4. Marketing Content Organizer
Marketing ideas arrive every week by email as short notes, long emails or links, and they get lost or sent twice.
Four workflows collect every idea from a shared inbox, let **AI turn it into a structured entry**, check for duplicates, store everything in **Google Sheets**, handle errors and send a **weekly summary** to the Head of Marketing.

**Tools:** n8n, OpenAI, Gmail, Google Sheets
**Workflows:** [`workflows/marketing-content-organizer`](workflows/marketing-content-organizer)

### 5. Trade Fair Assistant
After every trade fair, salespeople polish messy notes and research companies by hand, and everyone scores leads differently.
A chat assistant turns messy notes into structured leads and **asks when something important is missing**. An **AI agent researches each company** on the web with sources, **fixed rules calculate a score** from 0 to 100, and the salesperson gets one email per lead with a draft follow-up. Every lead is saved in Google Sheets, and a separate error workflow logs problems and alerts the admin.

**Tools:** n8n, OpenAI, Tavily, Gmail, Google Sheets
**Workflows:** [`workflows/trade-fair-assistant`](workflows/trade-fair-assistant)

---

## Repository structure

```
index.html                         the portfolio page (one file, screenshots included)
media/                             the Onboarding Coordinator video walkthrough
workflows/
  onboarding-coordinator/          intake and planning, communication agent, daily follow-up, status agent, error alert, checklist CSV, README
  onboarding-buddy/                chat + wiki workflow, error alert workflow, prompt, chat design, README
  ai-idea-scout/                   intake chat, weekly digest, decision workflow, error alert, prompt, chat design, README
  marketing-content-organizer/     workflows 01–04, README
  trade-fair-assistant/            main chat, lead processing, error handler, README
```

## How to try a workflow

1. In n8n, create a new workflow and choose **⋯ → Import from file**.
2. Select one of the `.json` files.
3. Add your own credentials (OpenAI, Notion, Atlassian, Google, Slack, Tavily). **No credentials or API keys are included in this repository.**
4. Follow the setup steps in the README of each project folder.

Meridian Group and Train Today are fictional companies, and all people and email addresses in the test data are made up. The Trade Fair Assistant example names Kärcher, a real company with no connection to this project, only so that the web research has something to find. The contact and the conversation are invented.
