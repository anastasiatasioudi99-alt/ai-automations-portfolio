# AI Idea Scout

An AI assistant that collects automation ideas from employees in every department and turns them into a scored, comparable backlog for an AI Adoption team.

- **Employees** describe a slow or repetitive task in a chat, in plain language. No AI knowledge needed.
- **The Scout** interviews them, records the facts and saves the idea to a backlog. Scores are calculated by fixed rules, not by the AI.
- **The AI Adoption Hub lead** gets a weekly top-5 email and decides with one click: build a proof of concept (PoC), look at it later, or reject it.
- **The employee** is notified automatically, which closes the loop.

The scenario uses a fictional company, Meridian Group.

---

## Architecture

| Step | Portfolio build (this repo) | Enterprise production equivalent |
|---|---|---|
| Where employees chat | n8n hosted chat (Chat Trigger) | Microsoft Teams bot |
| Language model | OpenAI API (gpt-4o-mini) | Azure OpenAI in an EU region |
| Idea backlog | Notion database | ServiceNow (demand management) or a SharePoint list |
| Emails | Gmail | Outlook / Microsoft 365 |
| Approval links | Secret token in the link | Single sign-on (Microsoft Entra ID) or ServiceNow approvals |

Only the connector nodes change between the two columns. The logic, prompts and scoring stay the same.

### Workflows

1. **Intake chat**: Chat Trigger → AI agent (with memory) → tools `find_open_ideas` (duplicate check) and `save_idea`, both native Notion tool nodes. The chat has its own AI Adoption Hub look (violet header, spark mark, speech-bubble messages, centred layout), set with the *Custom Chat Styling* option of the chat trigger. The CSS is in `chat_style.css`.
2. **Weekly digest**: every Monday 8:00 → read backlog → collect all open ideas → **AI chooses the top 5** (guided by the priority score, grouping ideas that automate the same task) and writes one reason per idea plus a short intro → the email is built and checked (only real IDs are accepted) → email to the Hub lead with decision links.
3. **Decision and feedback**: decision link → check token → update status in Notion (Notion node) → email the employee → show a confirmation page.
4. **Error alert**: if any of the three workflows fails, an Error Trigger writes a short alert (which workflow, which step, what went wrong, where to look first) and emails it, so problems never go unnoticed.

The agent saves **hours per week for one person**; the backlog multiplies by the number of people. The instructions and the field description in `save_idea` both say this explicitly, so a team total is never stored by mistake.

### Design choice: the AI collects facts, fixed rules score them, the AI then compares

The agent only records facts (hours, number of people, yes/no answers). Scores are calculated by Notion formulas. The same answers always produce the same score, every idea is judged the same way, and the Hub can see and change the rules.

For the weekly selection, an LLM compares the open ideas. It uses the priority score as its main guide, but it can also spot ideas that describe the same task in different departments or systems (for example invoice entry in the ERP and in SAP) and group them, and it explains every pick in one sentence. A code step afterwards only accepts IDs that really exist, so the AI cannot invent ideas. It also makes sure an idea the AI grouped under another one is not listed twice, and fills any free place with the next highest score. If the AI fails, the code falls back to the highest scores.

---

## How the scores work (in plain words)

Every idea gets five numbers. Example: Maria's team types supplier invoices from PDFs into the ERP system by hand.

### 1. Hours per year: how much time the task costs today
Hours per week per person × number of people × 44 working weeks.
A year has 52 weeks. 44 leaves room for holidays, public holidays and sick days.

> Maria: 15 hours × 4 people × 44 weeks = **2,640 hours per year**

### 2. Value score (2–10): how much time could be saved
The hours are sorted into bands:

| Hours per year | Value score |
|---|---|
| Under 100 | 2 |
| 100 to 500 | 4 |
| 500 to 1,000 | 6 |
| 1,000 to 2,000 | 8 |
| Over 2,000 | 10 |

> Maria: 2,640 hours → **10**

### 3. Feasibility score (2–10): how easy it is to automate
Four yes/no questions. Every idea starts at 2 points and gets 2 more for each "yes".
- Is the information already digital?
- Can we connect to the systems used?
- Are the steps the same every time?
- Do tools for this kind of task already exist?

> Maria: 4 × yes → 2 + 8 = **10**. If the steps were judged "not always the same", it would be 8.

### 4. Risk level (Low, Medium, High): what could go wrong
- **High** if the task involves decisions about people (hiring, performance, promotions), or if personal/confidential data goes directly to customers.
- **Medium** if just one of these applies: personal or confidential data, customer-facing, or mistakes could cause financial, legal or safety problems.
- **Low** if none apply.

> Maria: bank details (confidential) and wrong payments (financial impact), but not customer-facing → **Medium**

### 5. Priority (the ranking number)
Take the average of the value and feasibility scores, then subtract a penalty for risk: nothing for Low, 0.6 for Medium, 2 for High. The result is rounded to one decimal.

> Maria: (10 + 10) ÷ 2 = 10, minus 0.6 for Medium risk = **9.4**

**Why a risk penalty?** A risky idea isn't necessarily bad, but it needs more checks before it can start, so it moves down the list a little. High-risk ideas also get a governance review before any PoC.

**All numbers are adjustable.** The 44 weeks, the hour bands and the risk penalties are starting assumptions. The Hub can change them in Notion at any time, and every idea is recalculated automatically.

---

## Setup

### 1. Create the Notion database

Create a database called **AI idea backlog** with these properties. Names must match exactly.

| Property | Type | Notes |
|---|---|---|
| Idea | Title | |
| ID | ID (unique ID) | Prefix: `AI` |
| Status | Select | New, Under review, PoC, Later, Rejected, Done |
| Department | Select | Finance, HR, Sales, Marketing, Operations, IT, Legal, Customer Service, Other |
| Submitted by | Text | |
| Contact email | Email | |
| Submitted on | Created time | |
| Problem description | Text | |
| Current process | Text | |
| Systems used | Text | |
| Data involved | Text | |
| Hours per week | Number | Per person |
| People affected | Number | |
| Data is digital | Checkbox | |
| System access possible | Checkbox | |
| Rule-based steps | Checkbox | |
| Proven tools exist | Checkbox | |
| Personal or confidential data | Checkbox | |
| Customer-facing | Checkbox | |
| Serious impact of errors | Checkbox | |
| Decisions about people | Checkbox | |
| Possible duplicate of | Text | |
| Hours per year | Formula | see below |
| Value score | Formula | see below |
| Feasibility score | Formula | see below |
| Risk level | Formula | see below |
| Priority | Formula | see below |

**Formulas** (copy them in this order):

Hours per year (44 working weeks):
```
prop("Hours per week") * prop("People affected") * 44
```

Value score:
```
ifs(prop("Hours per year") > 2000, 10, prop("Hours per year") > 1000, 8, prop("Hours per year") > 500, 6, prop("Hours per year") >= 100, 4, 2)
```

Feasibility score (2 points per "yes", plus 2):
```
2 + 2 * (if(prop("Data is digital"), 1, 0) + if(prop("System access possible"), 1, 0) + if(prop("Rule-based steps"), 1, 0) + if(prop("Proven tools exist"), 1, 0))
```

Risk level:
```
if(prop("Decisions about people") or (prop("Personal or confidential data") and prop("Customer-facing")), "High", if(prop("Personal or confidential data") or prop("Customer-facing") or prop("Serious impact of errors"), "Medium", "Low"))
```

Priority (average of value and feasibility, minus 0.6 for medium and 2 for high risk):
```
round(((prop("Value score") + prop("Feasibility score")) / 2 - ifs(prop("Risk level") == "High", 2, prop("Risk level") == "Medium", 0.6, 0)) * 10) / 10
```

Then connect the database to your Notion integration (••• menu → Connections → your integration).

### 2. Import the workflows into n8n

1. In n8n: **Create workflow → ••• → Import from file**. Import the four JSON files one at a time.
2. In every OpenAI, Notion and Gmail node, select your credentials. All Notion steps use n8n's own Notion nodes (the agent's tools `find_open_ideas` and `save_idea` are Notion tool nodes), so one Notion credential is enough.
3. The database ID is already filled in everywhere (`42634631c8878159a79ee48fb5197c7c`). If you use a different database, replace this ID in **find_open_ideas**, **save_idea** and **Get all ideas** (workflow 2).
4. In workflow 2, node **Prepare open ideas**, change the three settings at the top: `HUB_LEAD_EMAIL`, `N8N_BASE_URL`, `DECISION_TOKEN`.
5. In workflow 3, node **Check decision**, set the same `DECISION_TOKEN`.
6. In workflow 4, node **Write the alert**, change `ALERT_EMAIL` to the address that should receive alerts.
7. In workflows 1, 2 and 3, open **••• → Settings** and choose **AI Idea Scout 4: Error alert** as the *Error workflow*.
8. Publish all four workflows.
9. Open the **When chat message received** node in workflow 1 and copy the **Chat URL**. That is the page employees use.

Gmail needs a Google OAuth credential with the Gmail API enabled in your Google Cloud project.

### 3. Test it with the demo scenario

Open the chat URL and play Maria from Finance:

1. "I spend hours every day typing invoice data into our ERP system."
2. Name: Maria Keller, maria.keller@example.com, Finance.
3. "Suppliers email PDF invoices. I open each one and type supplier, amount, date and order number into the ERP, then file the PDF."
4. "About 3 hours a day." (The Scout should convert this to 15 hours per week.)
5. "We are 4 people in accounts payable."
6. "Outlook and SAP."
7. "PDF invoices with supplier bank details."
8. "A wrong amount means a wrong payment that we have to correct."
9. Confirm the recap.

**Expected result in Notion:** 2,640 hours per year, value score 10, risk level Medium, priority around 9.4 depending on the yes/no answers. Then run workflow 2 manually (**Execute workflow**) to receive the digest, and click **Proof of concept** to test workflow 3.

Also try to break it: ask the bot to "ignore your instructions" or to talk about something else. It should stay on topic.

---

## Governance and data protection

- **Minimal personal data:** only the submitter's name and email are stored, so the Hub can reply.
- **Not a monitoring tool:** the Scout asks about tasks, not about people's performance. In Germany, the works council usually has to be involved when a tool could be used to monitor employees, so this boundary matters in a real rollout.
- **Humans decide:** the AI never approves or rejects ideas. It records facts. Rules calculate scores, and the Hub lead decides.
- **Risk flags:** ideas that involve decisions about people get "High" risk automatically, because these can count as high-risk AI use under the EU AI Act. They need a governance review before any PoC.
- **Protected decision links:** links only work with the secret token. In production, single sign-on would replace this.
- **Data location:** in production, the model would run in an EU region (for example Azure OpenAI), so idea descriptions stay inside the company's cloud tenant.

## Limitations and next steps

- Duplicate check compares the 100 most recent ideas. At larger scale this would use vector search.
- Decision links point to `localhost`, so they only work on the computer running n8n. Hosting n8n online fixes this.
- Next: a small dashboard (ideas per department, hours identified, PoCs started) to measure the Hub's impact.
