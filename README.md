# Google Form to Notion Sync

A lightweight Google Apps Script to automatically route Google Form submissions into specific Notion databases based on the project selected.

## Components Needed

* **Google Form**: To collect user input.
* **Google Sheet**: The linked destination for the Form responses.
* **Notion Database(s)**: Where the data will be stored and managed.
* **Google Apps Script**: The "bridge" that sends data from the Sheet to Notion.

---

## Setup Instructions

### 1. Notion Setup
* Create an **Internal Integration** at [notion.so/my-integrations](https://www.notion.so/my-integrations).
* Copy your **Internal Integration Token**.
* Go to the Notion database(s) you want to use.
* Click the `...` menu -> **Connect to** -> Search for and select your integration.
* Copy the **Database ID** for each database (the string of characters in the URL between the `/` and the `?`).

### 2. Google Form & Sheet Setup
* Create your Google Form with the following fields (in order):
    * Timestamp (Automatic)
    * Project Name (Dropdown/Multiple Choice)
    * Client Name
    * PM or Team Contact
    * Interaction Type
    * Key Discussion Points
    * Action Items
    * Risks
    * Follow-up Needed?
    * Attachments/Links
* In the **Responses** tab, click **Link to Sheets** to create the destination spreadsheet.

### 3. Script Setup
* In your Google Sheet, go to **Extensions** > **Apps Script**.
* Paste the code from `notion-sync.gs` into the editor.
* Replace `YOUR_NOTION_TOKEN_HERE` with your integration token.
* Update the `DATABASE_IDS` object with your project names and their corresponding Notion Database IDs.
* **Crucial:** Click the **Triggers** (clock icon) in the sidebar:
    * Add a new trigger.
    * Choose `onFormSubmit` as the function to run.
    * Select `From spreadsheet` as the event source.
    * Select `On form submit` as the event type.

---

## Data Mapping

| Google Form Field | Notion Property Name | Property Type |
| :--- | :--- | :--- |
| Project Name | Project ID | Title |
| Timestamp | Timestamp | Date |
| Client Name | Client Name | Rich Text |
| PM or Team Contact | PM or Team Contact | Rich Text |
| Interaction Type | Interaction Type | Rich Text |
| Key Discussion Points | Key Discussion Points | Rich Text |
| Action Items | Action Items or Decisions Made | Rich Text |
| Risks | Risks or Issues Identified | Rich Text |
| Follow-up Needed? | Follow-up Needed? | Rich Text |
| Attachments/Links | Attachments/Links | URL |
