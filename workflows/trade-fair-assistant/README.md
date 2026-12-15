# Trade Fair Assistant

Three n8n workflows for the sales team of the fictional company **Train Today**. A salesperson pastes messy trade fair notes into a chat and receives one email per lead: a clean summary, company background with sources, a score that shows how it was calculated, and a draft follow-up.

## The three workflows

| Workflow | Role | What it does |
|---|---|---|
| 1 Main | The front desk | Reads the notes in a chat, lets AI extract each lead, checks for gaps and asks the salesperson if something important is missing. |
| 2 Process lead | The researcher | An AI agent researches the company on the web, fixed rules calculate the score, then the lead is emailed and saved to Google Sheets. |
| 3 Error handler | The safety net | Logs the error in the *Errors* tab and alerts the admin by email. |

## Design choices
- **AI reads and researches, fixed rules score:** AI sorts each lead into clear categories. The points for each category are fixed, so equal ratings always give equal scores.
- **No guessing:** if it is unclear where a contact works, the assistant asks. Every rating needs a quote from the notes, and ratings without a matching quote are flagged.
- **Only the company is researched, never the person.**
- **People decide:** the follow-up is only a draft for the salesperson. Nothing is sent to the customer.

## Scoring (100 points)

| Criterion | Points |
|---|---|
| Budget | Approved or reserved 25, conditional 15, not discussed 5, none for now 0 |
| Need | Specific with known scope 25, specific 20, general 10, none 0 |
| Timing | Within two months 20, later 10, open 0 |
| Company size | 250+ employees 15, 50–249 10, 10–49 5, under 10 0, unknown 5 |
| Next step | Proposal 15, call or follow-up 10, material only 5, none 0 |

Priority A is 75 or more, B is 45–74 and C is below 45. The points can be changed at the top of the **Score lead** step.

# Setup

## Files

| File | Purpose |
|---|---|
| `1_Trade_Fair_Assistant_Main.json` | Chat, extraction, questions, report |
| `2_Trade_Fair_Assistant_Process_lead.json` | Research, scoring, email and logging for one lead |
| `3_Trade_Fair_Assistant_Error_handler.json` | Error log and admin alert |
| `leads_sheet_header.csv` / `errors_sheet_header.csv` | Header rows for the two sheet tabs |

## 1. Prepare Google Sheets
1. Create a spreadsheet with two tabs: **Leads** and **Errors**.
2. Paste the header rows from the two CSV files into row 1. The column names must match exactly.
3. Copy the sheet ID from the address: the part between `/d/` and `/edit`.

## 2. Credentials
Create in n8n: **OpenAI API**, **Gmail OAuth2**, **Google Sheets OAuth2**, and a **Bearer Auth** credential with your [Tavily](https://tavily.com) API key. The Google account used for Sheets must own the spreadsheet or be an editor of it.

## 3. Import
Import the files in the order 3, 2, 1. Then select your credentials in every node with a warning.

- **Workflow 3:** in **Settings**, enter your admin email and the sheet ID. Publish the workflow, because n8n only accepts a published workflow as an error workflow.
- **Workflow 1:** in **Settings**, enter the sheet ID. In **Process each lead**, select workflow 2. In the workflow settings, select workflow 3 as the error workflow.
- **Before sharing the chat:** turn on authentication in **Chat with sales**, and enter your company domain in `allowedEmailDomains`.

## 4. Test
Paste a note like this into the chat:

```
Talked to Thomas Berger at the Kärcher stand, about 10 min
wants conflict management training for around 40 team leads
budget: needs approval from his boss, but if the concept is good it should be fine
asked if we can do the training in German and English
call him in the next two weeks
thomas.berger@kaercher-example.de
```

The assistant should ask for your email address, the fair date and whether Thomas works for Kärcher. The lead should score about 85 points (priority A).

**Please note:** Thomas Berger, his email address and the conversation are invented. Kärcher is a real company with no connection to this project. It is used only because the research step needs a company that can be found on the web.

## Known limitations (prototype)
- The AI can misread a note, so a person has to check the important details.
- "No negative news found" is not proof that there are no issues.
- Leads are processed one after another. Five leads took about four minutes in a test.
- A known contact is flagged as a duplicate but still gets a second row.
- The error handler was tested on its own. Its automatic start after a failed live run has not been tested yet.
- Notes are sent to OpenAI for processing, and company names to Tavily. Check data protection requirements before production use.
