# AI-Powered Support Ticket Triage Automation

## Project overview

An n8n workflow prototype that receives a support ticket over HTTP, asks Google Gemini to classify it, and appends the classification and ticket details to Google Sheets. Gemini errors are routed to Slack after the configured retry handling.

> **Status:** The workflow was developed in a hosted n8n environment. It is currently paused because the free trial expired; the exported configuration has been preserved here. The planned improvements below have not been implemented or tested.

## Project objectives

- Automate an initial category and urgency assessment for incoming support tickets.
- Record the ticket and classification in a spreadsheet.
- Route model errors to a manual-review notification path.
- Demonstrate an AI-assisted workflow that connects a webhook, an LLM, JavaScript, conditional routing, and third-party services.

## Technologies and integrations

- **n8n** — workflow orchestration
- **Google Gemini** — ticket classification (the export specifies `models/gemini-3.8-flash`)
- **JavaScript** — parses the model's JSON text
- **Google Sheets** — stores ticket and classification fields
- **Slack** — receives a notification when Gemini's error output is used

The exported workflow does not contain usable account credentials. Spreadsheet and Slack channel identifiers in the sanitized export are placeholders.

## Workflow architecture

The diagram reflects the exported connections. The high-urgency branch writes to Sheets; it does **not** send a Slack escalation. The form trigger is present but has no outgoing connection.

```mermaid
flowchart LR
    form["On form submission<br/>(disconnected)"]
    webhook["Webhook<br/>HTTP POST"]
    gemini["Message a model<br/>Google Gemini"]
    parse["Code in JavaScript<br/>JSON.parse"]
    condition{"If<br/>urgency = high?"}
    high["Append row in sheet<br/>(true / high)"]
    other["Append row in sheet1<br/>(false / not high)"]
    slack["Send a message<br/>(Gemini error output)"]

    webhook --> gemini
    gemini -->|success| parse
    gemini -->|error output| slack
    parse --> condition
    condition -->|true| high
    condition -->|false| other
```

![Screenshot of the n8n workflow](docs/workflow-screenshot.png)

## Node-by-node explanation

| Node | Behavior in the exported workflow |
| --- | --- |
| **Webhook** | Accepts an HTTP `POST` at the workflow's webhook path. The downstream prompt expects `subject` and `body`; the Sheets mapping also uses `email`. |
| **Message a model** | Sends the subject and body to Gemini and asks for only JSON containing a `category` (`billing`, `technical`, or `general`) and `urgency` (`low`, `medium`, or `high`). Retry handling is enabled with `maxTries: 3` and a 2-second wait. Its error output is configured to continue to the Slack node. |
| **Code in JavaScript** | Reads `content.parts[0].text`, parses it with `JSON.parse`, and returns the resulting object. |
| **If** | Compares `urgency` with `high`. |
| **Append row in sheet** | Appends the webhook email and subject, current timestamp, category, and urgency for the `true` (high urgency) branch. |
| **Append row in sheet1** | Appends the same fields for the `false` (not high urgency) branch. Both Sheets nodes are configured for the same spreadsheet and `Sheet1`. |
| **Send a message** | Sends a manual-review message with the ticket subject and email when Gemini's error output reaches this node after the configured retry handling. This is not a high-urgency escalation. |
| **On form submission** | A form submission trigger exists in the workflow, but it has no outgoing connection and is not part of the webhook processing path. |

## Execution process

1. A client submits a ticket to the webhook with `subject`, `body`, and `email` fields.
2. The webhook passes the ticket to Gemini, which is prompted to return one category and one urgency value as JSON.
3. If Gemini's main output succeeds, the JavaScript node parses the response text.
4. The IF node checks whether urgency equals `high`.
5. Either branch appends a row to the configured Google Sheet. The high branch does not send an additional Slack message.
6. If Gemini fails through its configured error output after retry handling, the Slack node sends a manual-review notification.

The exported workflow is inactive. It has not been run as part of preparing this repository.

## Example input and classification

The sample files use fictional customer information and illustrate the input and output shapes; they are not results from an executed workflow.

**Sample ticket** ([file](examples/sample-ticket.json)):

```json
{
  "subject": "Refund not received for order 4821",
  "body": "Hello, my refund was approved five business days ago, but I have not seen it on my card yet. Could you check the status?",
  "email": "jordan.lee@example.com"
}
```

**Illustrative classification** ([file](examples/sample-classification.json)):

```json
{
  "category": "billing",
  "urgency": "medium"
}
```

## Error handling and limitations

- Gemini has configured retry handling and an error output connected to Slack.
- The JavaScript node calls `JSON.parse` directly. There is no dedicated handling for malformed JSON or an unexpected response shape.
- The export does not configure a separate error route for parsing or Google Sheets failures.
- The high-urgency path only appends a row to Sheets; a high-priority Slack escalation is not implemented.
- The form submission trigger is disconnected.
- Usable credentials and a real spreadsheet/channel configuration are not included. The sanitized export replaces external identifiers with placeholders.
- The hosted n8n workflow is paused because its free trial expired.

## Current project status

The original workflow export and screenshot are preserved in this repository in sanitized/documentation form. Credentials and environment-specific identifiers must be configured in an n8n environment before the workflow can be run.

## Future improvements

These are **planned only** and have not yet been implemented or tested:

- Dedicated Slack notifications for high-urgency tickets.
- Improved Gemini JSON response validation.
- Error handling for JavaScript parsing failures.
- Expanded workflow testing.
- Review and optimization of trigger configuration.

## Learning outcomes

This project provides practical experience with:

- Designing an event-driven workflow around an HTTP webhook.
- Prompting a generative AI model for a constrained classification response.
- Passing model output through a JavaScript parsing step.
- Routing workflow execution based on a classification field.
- Connecting workflow nodes to spreadsheet storage and error notifications.
- Documenting disconnected components, runtime dependencies, and unimplemented improvements accurately.

## Repository contents

```text
.
├── README.md
├── .gitignore
├── workflow/
│   └── support-ticket-triage-sanitized.json
├── docs/
│   └── workflow-screenshot.png
└── examples/
    ├── sample-ticket.json
    └── sample-classification.json
```
