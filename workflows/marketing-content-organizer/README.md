# Marketing Content Organizer

Four n8n workflows for the fictional company **Train Today**. Colleagues send marketing ideas to a shared inbox as short notes, long emails, links or attachments. The workflows turn them into one clean, organised list in Google Sheets and send a summary every Monday.

## The four workflows

| Workflow | Role | What it does |
|---|---|---|
| 01 Main Content Organizer | The front door | Checks the ideas inbox, reads text, PDF/TXT attachments, images and linked pages, and lets AI turn each message into structured ideas (title, topic, audience, channel, format, priority). |
| 02 Store idea | The filing clerk | Compares each new idea with the existing list (AI duplicate check) and saves it to Google Sheets. |
| 03 Error handler | The safety net | Logs technical errors and rejected emails in the *Errors* tab, replies to the sender and alerts me. |
| 04 Weekly summary | The Monday report | Every Monday at 07:30, AI summarises last week's ideas, channels and recurring themes in an email to the Head of Marketing. |

## Design choices
- **AI only where needed:** fixed rules do everything else, which keeps the system predictable and cheap.
- **People stay in control:** the team can check and change every idea, status or rating in the sheet.
- **Data protection first:** an external AI service reads the emails, so this must be checked before going live.

# Setup

## Files

| File | Purpose |
|---|---|
| `01_Main_Content_Organizer.json` | Gmail intake, attachments, links, AI extraction, validation, confirmation reply |
| `02_Store_Idea_subworkflow.json` | Duplicate check (AI), save to Google Sheets and n8n Data Table |
| `03_Error_Handler.json` | Error Trigger (technical failures) + rejected ideas: log, reply to sender, alert you |
| `04_Weekly_Summary.json` | Every Monday 07:30: reads the last 7 days, AI summary, email to Head of Marketing |
| `ideas_sheet_header.csv` / `errors_sheet_header.csv` | Header rows for the two sheet tabs |

## 1. Prepare Google Sheets and the Data Table

1. Create a spreadsheet "Content Ideas" with two tabs: **Ideas** and **Errors**.
2. Paste the header row from `ideas_sheet_header.csv` into row 1 of *Ideas*, and from `errors_sheet_header.csv` into row 1 of *Errors*. Column names must match exactly.
3. In n8n, create a Data Table `content_ideas` with the same columns as the *Ideas* header (all text, except `potential_score` = number).

## 2. Credentials

Create in n8n: **Gmail OAuth2**, **Google Sheets OAuth2**, **OpenAI API**.

## 3. Import (in this order)

1. `03_Error_Handler.json`
2. `02_Store_Idea_subworkflow.json`
3. `04_Weekly_Summary.json`
4. `01_Main_Content_Organizer.json`

## 4. After import – fix every node with a warning

- **All Google Sheets nodes:** select your spreadsheet (tab names are preset: Ideas / Errors).
- **All Gmail and OpenAI nodes:** select the credential.
- **Execute Workflow nodes:** select the target workflow from the list
  (main: *Store idea* → 02, *Report empty submission* and *Report invalid idea* → 03).
- **Save to Data Table (02):** select the `content_ideas` table.
- **Gmail Trigger (01):** replace `YOUR_ADDRESS+ideas@gmail.com` in the search query. Tip: Gmail plus-addressing (`name+ideas@gmail.com`) gives you a dedicated ideas inbox without a new account.
- **Replace placeholders:** `YOUR_EMAIL@example.com` (03, *Alert me*), `HEAD_OF_MARKETING@example.com` (04).
- **Main workflow settings → Error workflow:** select *03 Error handler*.

## 5. Test

1. In 01, click **Test run**: the 11 sample emails are processed (including the empty one, a link, two ideas in one mail, a German mail, a non-idea and a near-duplicate). Check the *Ideas* and *Errors* tabs.
2. Activate **01** and **04**. Workflows 02 and 03 do not need to be active.
3. Send real test emails: plain idea, PDF attachment, screenshot, .docx (unsupported), empty mail, link.
4. Error Trigger test: it fires only for **active** workflows. Temporarily use a wrong OpenAI key and send an email.
5. Weekly summary: open 04 and click **Test run**.

## Known limitations (prototype)

- Only the first attachment is processed. Word/Excel files get a polite "please resend as PDF/text" reply.
- Pages behind logins, paywalls or built with JavaScript return no text; the idea is then processed from the email alone.
- An email with two ideas receives two confirmation replies.
- The duplicate check compares against the last 300 stored ideas.
- Emails are sent to OpenAI for processing – check data protection requirements before production use.
