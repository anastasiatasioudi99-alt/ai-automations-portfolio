# Marketing Content Organizer

Four n8n workflows for the fictional company **Train Today**. Colleagues send marketing ideas to a shared inbox as short notes, long emails, links or attachments. The workflows turn them into one clean, organised list in Google Sheets and send a summary every Monday.

## The four workflows

| File | Name | What it does |
|---|---|---|
| `01_Marketing_Content_Organizer_main.json` | The front door | Checks the ideas inbox, reads text, PDF/TXT attachments, images and linked pages, and lets AI turn each message into structured ideas (title, topic, audience, channel, format, priority). |
| `02_Store_idea.json` | The filing clerk | Compares each new idea with the existing list (AI duplicate check) and saves it to Google Sheets. |
| `03_Error_handler.json` | The safety net | Logs technical errors and rejected emails in the *Errors* tab, replies to the sender and alerts me. |
| `04_Weekly_summary.json` | The Monday report | Every Monday at 07:30, AI summarises last week's ideas, channels and recurring themes in an email to the Head of Marketing. |

## Design choices
- **AI only where needed:** fixed rules do everything else, which keeps the system predictable and cheap.
- **People stay in control:** the team can check and change every idea, status or rating in the sheet.
- **Data protection first:** an external AI service reads the emails, so this must be checked before going live.

## Setup
1. Import the four files into n8n.
2. In workflow 01, select workflows 02 and 03 in the three *Execute workflow* nodes.
3. Add Gmail, Google Sheets and OpenAI credentials, and select your spreadsheet (tabs: *Ideas*, *Errors*).
4. In the settings of workflow 01, set **03 Error handler** as the error workflow.
5. Use **Test run** in workflow 01 to process the sample emails without Gmail.
