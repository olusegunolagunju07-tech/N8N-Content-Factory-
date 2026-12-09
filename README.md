[README (1).md](https://github.com/user-attachments/files/36106729/README.1.md)
# Content Factory

An n8n workflow that turns a content idea in a Google Sheet into a blog outline, five social posts, and hashtags, then writes them back into the same row.

Type an idea, audience, and tone into a new row. A minute or so later the row fills itself with a first draft, ready for you to review and edit.

## How it works

```mermaid
flowchart LR
    A[Google Sheets Trigger<br/>new row added] --> B[Basic LLM Chain]
    M[Google Gemini<br/>Chat Model] -.-> B
    P[Structured Output<br/>Parser] -.-> B
    B --> C[Split JSON<br/>Code node]
    C --> D[Update Row<br/>Google Sheets]
```

1. **Google Sheets Trigger** polls the sheet every minute and starts the workflow for each newly added row.
2. **Basic LLM Chain** sends the row's `Idea`, `Audience`, and `Tone` to the model, along with a system prompt holding your brand voice.
3. **Google Gemini Chat Model** generates the content.
4. **Structured Output Parser** forces the reply into a fixed JSON shape: `blog_outline` (text), `posts` (list), `hashtags` (list).
5. **Split JSON** (Code node, runs once per item) flattens that JSON into separate fields: `blog_outline`, `post_1` to `post_5`, and `hashtags`.
6. **Update Row** finds the original row by matching the `Idea` text and fills in the output columns. It also sets `Status` to `Draft ready`.

## Requirements

- An [n8n](https://n8n.io) instance (cloud or self-hosted)
- A Google account with access to Google Sheets
- A Google Gemini API key (or another chat model, see [Customization](#customization))

## Setup

### 1. Create the Google Sheet

The file must be a **native Google Sheet**, not an uploaded Excel file. If you have an `.xlsx`, open it in Drive and use *File → Save as Google Sheets*.

Use these headers in row 1, spelled exactly like this:

| Column | Filled by |
|---|---|
| `Idea` | You |
| `Audience` | You |
| `Tone` | You |
| `Status` | Workflow |
| `Blog Outline` | Workflow |
| `Post 1` | Workflow |
| `Post 2` | Workflow |
| `Post 3` | Workflow |
| `Post 4` | Workflow |
| `Post 5` | Workflow |
| `Hashtags` | Workflow |

Example input rows:

| Idea | Audience | Tone |
|---|---|---|
| 5 habits of productive freelancers | Solo freelancers | Friendly, practical |
| Why small businesses should start an email newsletter | Small business owners | Confident, no-nonsense |
| How to build a morning routine that sticks | Busy professionals | Warm, encouraging |

### 2. Import the workflow

1. In n8n, create a new workflow.
2. Open the menu (⋯) and choose **Import from file**.
3. Select `content_factory.json`.

### 3. Connect your accounts

- **Google Sheets Trigger** and **Update Row:** add a Google Sheets OAuth credential, then re-select your spreadsheet and the `Sheet1` tab in both nodes. They must point at the same sheet.
- **Google Gemini Chat Model:** add your Gemini API credential.

### 4. Add your brand voice

Open the **Basic LLM Chain** node and edit the system message. Replace the placeholders:

```
BRAND VOICE:
[Describe your voice here: e.g. warm, direct, practical, no buzzwords.]

EXAMPLE POST 1:
[Paste a post you love]

EXAMPLE POST 2:
[Paste another post]
```

Real example posts make the biggest difference to output quality.

### 5. Check the Update Row node

Open **Update Row** and confirm that **Column to match on** is set to `Idea`. If you refresh the columns list, this setting can be cleared and needs to be set again.

### 6. Test, then activate

1. Open the **Google Sheets Trigger** and click **Fetch Test Event**.
2. Click **Execute workflow**.
3. Confirm that Split JSON and Update Row each output one item per row, and that your sheet fills in.
4. Switch the workflow to **Active**.

## Usage

Once active, add a new row at the bottom of the sheet with an `Idea`, `Audience`, and `Tone`. Leave the other columns blank. Within about a minute the row fills in and `Status` changes to `Draft ready`.

## Known limitations

- **Only new rows trigger it.** The trigger is set to *Row Added*, so rows that existed before activation are ignored.
- **Ideas must be unique.** Update Row finds the row by matching the `Idea` text. If two rows have identical ideas, the first match gets overwritten.
- **One AI call per row.** Adding many rows at once uses more of your API quota.
- **Output needs review.** The model can produce generic wording or incorrect claims. Treat results as first drafts.
- **Do not edit the output columns' headers** without updating the Update Row mapping.

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Trigger shows "Your request is invalid or could not be processed" | The selected document is an Excel file, not a native Google Sheet. Convert it with *Save as Google Sheets* and re-select it in both Google Sheets nodes. |
| `columns.matchingColumns is required` | Set **Column to match on** to `Idea` in Update Row. |
| Idea field in Update Row is empty | Set it to `{{ $json.idea }}`, and run the earlier nodes first so input data exists. |
| 5 rows in, only 1 row written | Split JSON must be set to **Run Once for Each Item**. |
| Workflow keeps re-running by itself | The trigger must be **Row Added**. With *Row Updated*, Update Row's own writes retrigger it. |
| Posts contain literal `\n` text | Handled by the `clean()` helper in Split JSON. Check that the code was not overwritten. |

## Customization

- **Different model:** replace the Gemini node with any chat model node (OpenAI, Anthropic, etc.) and connect it to the chain's model input.
- **Email output:** add a Gmail → *Create Draft* node after Split JSON.
- **Approval step:** add a column such as `Approved` and only publish rows a human has marked.
- **Skip finished rows:** add an IF node that stops rows where `Status` is already `Draft ready`.
- **More or fewer posts:** change the prompt wording, the parser schema, and the Split JSON code together.

## Files

| File | Description |
|---|---|
| `content_factory.json` | The importable n8n workflow |
| `README.md` | This document |

## License

Add your preferred license here.
