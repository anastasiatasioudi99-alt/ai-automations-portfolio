# Onboarding Coordinator

Five n8n workflows for the HR team of the fictional company **Train Today**. HR fills in one form for a new marketing employee. The workflows create all 31 onboarding tasks in Notion, send the access requests, draft the welcome texts for HR to approve and follow up every day.

**Video walkthrough (3 minutes):** [`media/onboarding-coordinator-walkthrough.mp4`](../../media/onboarding-coordinator-walkthrough.mp4)

## The five workflows

| Workflow | AI | What it does |
|---|---|---|
| 1 Intake and planning | No | Checks the form, saves the employee in Notion, copies the 31 checklist tasks with owner and due date, emails the access requests to IT and the Head of Marketing, and informs the manager. Then it starts workflow 2. |
| 2 Communication Agent | Yes, agent 1 | Reads the first-day facts in Notion and drafts a welcome email and a Slack announcement. HR edits both in a form and decides on each one. |
| 3 Daily follow-up | No | Every day at 08:00: posts approved announcements on the start date, reminds owners of overdue tasks and sends HR a summary. |
| 4 Status Agent | Yes, agent 2 | HR asks in a chat, for example "What is still open for Jane Doe?". The agent reads the task list with a built-in Notion tool and other pages through the **Notion MCP server** (only search and read are switched on). |
| 5 Error alert | No | Posts a Slack message with the workflow, the step and the reason when a published workflow fails. |

**In total:** 2 AI agents, 1 MCP server, no code nodes.

## Human involvement

| Level | Tasks | Examples |
|---|---|---|
| Full automation | 3 | Checking the form, informing the manager, sending the brand guidelines link |
| Human on the loop | 20 | Access requests, trainings and meetings, followed up by daily reminders |
| Human in the loop | 6 | Welcome email and announcement (HR approves), Personio record, partner emails |
| Entirely human | 2 | Sending the welcome package, choosing an onboarding buddy |

The prototype handles 17 of the 31 tasks. The other 14 are tracked in Notion and done by people.

## Design choices

- **Fixed steps run the process, AI only writes and answers.** A fixed workflow can't forget a task or change the order.
- **One job per agent.** The Communication Agent only drafts texts and has no tool for sending. The Status Agent can only read.
- **Facts live in Notion, not in the prompts.** HR can change a checklist, a contact or the first-day information without touching n8n.
- **Built-in tool and MCP.** The built-in Notion tool always reads the same table. The MCP server is for questions that can't be predicted.
- **Less personal data for the AI.** The Communication Agent never receives the home address or the personal email address.

## Limitations

- Only Marketing roles without managerial responsibilities have a checklist. The form sends all other cases back to HR.
- Personio, voiio, DataGuard and the calendar are not connected. Those tasks stay with people.
- Tasks are matched by employee name, so two new hires with the same name would be mixed up.
- n8n must be running at 08:00 for the daily follow-up.

# Setup

## Files

| File | Purpose |
|---|---|
| `1_Onboarding_Coordinator_Intake_and_planning.json` | Form, task list, access requests, manager email |
| `2_Onboarding_Coordinator_Communication_Agent.json` | Welcome texts and HR approval |
| `3_Onboarding_Coordinator_Daily_follow-up.json` | First-day announcement, reminders, HR summary |
| `4_Onboarding_Coordinator_Status_Agent.json` | Chat for HR questions |
| `5_Onboarding_Coordinator_Error_alert.json` | Slack alert when a workflow fails |
| `checklist_templates.csv` | The 31 tasks from both checklists, ready to import into Notion |

## 1. Prepare Notion

Create a page and add these databases. Property names must match exactly.

| Database | Properties |
|---|---|
| **Checklist Templates** | Import `checklist_templates.csv`. Make Task the title, No and Days from Start numbers, and Checklist, Owner, Oversight, Handled by and Task Type selects. |
| **New Employees** | Full Name (title), Personal Email (email), Company Email (email), Home Address (text), Department (select), Role (text), Manager (text), Manager Email (email), Start Date (date), Welcome Email (select: Open, Sent, Rejected), Announcement (select: Open, Approved, Posted, Rejected), Announcement Text (text) |
| **Onboarding Tasks** | Task (title), Employee (text), Status (select: Open, Requested, Done), Owner (select), Due Date (date), Checklist (select), Oversight (select), Task Type (select), No (number) |
| **Contacts** | Owner (title), Email (email). One row each for HR, IT, Head of Marketing and System. |
| **Company Info** | Topic (title), Information (text). Facts the agent may use, for example first-day arrival, agenda, what to bring, contact for questions and tone of voice. |

Also create a page for the brand guidelines, because the welcome email links to it. Then give your n8n Notion connection access to the page with **••• → Connections**.

## 2. Credentials

Create in n8n: **OpenAI API**, **Gmail OAuth2**, **Slack API** (bot token), **Notion API** and **Notion MCP OAuth2**. **No credentials or API keys are included in this repository.**

## 3. Import

Import the files in the order 5, 2, 1, 3, 4. Then select your credentials in every node with a warning, and pick your own databases in every Notion node.

- **Workflow 5:** choose your Slack channel, then **Publish** it, because n8n only accepts a published workflow as an error workflow.
- **Workflow 2:** in **Send welcome email**, replace the brand guidelines link with your own page. Publish it.
- **Workflow 1:** in **Start Communication Agent**, select workflow 2.
- **Workflow 3:** in **Post announcement**, choose your Slack channel. Publish it only when you want the daily run.
- **Workflows 1 to 4:** in **⋯ → Settings → Error workflow**, select workflow 5.

## 4. Test

1. Enter your own email address in all four rows of **Contacts**.
2. Run workflow 1 with **Execute** and fill in the form for a sample person, with your own address as personal and manager email. Use today as the start date to test the Slack post.
3. Open the review email, edit the texts if you like, choose **Yes** twice and submit.
4. Run workflow 3 with **Run a test now**, then ask workflow 4: "What is still open for [name]?"

Train Today is a fictional company, and all people and email addresses in the test data are made up.
