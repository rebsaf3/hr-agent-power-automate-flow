# HR Inbox Agent and Power Automate Automation

## What this solution is

This repo documents an HR Inbox automation made of two parts that work together.

- Part 1: HR Inbox agent
- Part 2: Power Automate flow

The flow handles email intake and drafting. The agent handles the language work and routing guidance.

## What the solution does end to end

When a new email arrives in the HR inbox, the flow:

1. Pulls the newest email message and metadata.
2. Normalizes the email into a bounded JSON payload.
3. Sends that payload to the HR Inbox agent.
4. Receives one text response that contains:
   - Reply content for the email body
   - Routing metadata used for folder and category handling
5. Extracts reply and routing values using strict markers.
6. Creates an Outlook draft reply using a consistent HTML format and includes the original email below the reply.
7. Runs folder and category conditional logic after the draft is created.
8. Writes a processing record to a tracking store.

## Component 1: HR Inbox agent

### Purpose

Draft the reply body for the newest inbound HR email using only approved internal knowledge, and provide routing metadata for downstream automation.

### What the agent receives

A JSON payload representing the newest inbound message. Typical fields include:

- `messageId`
- `conversationId`
- `receivedTime`
- `subject`
- `from`
- `toRecipients`
- `ccRecipients`
- `body`

The payload is normalized by the flow before it ever reaches the agent.

### What the agent returns

A single text response with two marked blocks.

Reply block markers:

- `<<<REPLY_START>>>`
- `<<<REPLY_END>>>`

Routing block markers:

- `<<<ROUTING_START>>>`
- `<<<ROUTING_END>>>`

Routing fields inside the routing block:

- `Folder=...`
- `Category=...`
- `SubCategory=...`
- `Sentiment=...`

### Agent operating rules

- The agent must only work from the newest message content.
- The agent must not invent policy or guess.
- If approved knowledge is not found, the agent must return a standard no knowledge reply in the reply block.
- The agent must always include the reply block markers even when no knowledge is found.
- The agent should include routing markers whenever possible. If routing is omitted, the flow will apply defaults.

### Standard no knowledge reply behavior

When approved knowledge is missing, the reply block should be a polite response stating that no approved information was found and that the request will need manual follow up. The exact wording is controlled by your agent instructions and knowledge.

## Component 2: Power Automate flow

### Purpose

Own the mailbox operations and deterministic processing.
The flow is responsible for intake, payload prep, calling the agent, parsing the response, and drafting the reply.

### Trigger

When a new email arrives in Outlook.

### Payload normalization

Before calling the agent, the flow:

- Sanitizes quotes
- Replaces line breaks with spaces for transport safety
- Trims the body to a safe maximum length
- Builds a predictable JSON object for the agent

This keeps the agent input stable and prevents oversized payload failures.

### Agent call

The flow sends the normalized JSON payload to the HR Inbox agent as the message input.

### Parsing logic

The flow extracts content using marker based parsing.

Reply extraction:

- Take only the text between `<<<REPLY_START>>>` and `<<<REPLY_END>>>`.
- Trim whitespace.

Routing extraction:

- Take only the text between `<<<ROUTING_START>>>` and `<<<ROUTING_END>>>`.
- Extract values using key boundaries so Category never accidentally captures Sentiment.

Routing defaults when routing block is missing:

- Folder defaults to `INBOX`
- Category defaults to `No Knowledge`
- SubCategory defaults to `No Knowledge`
- Sentiment defaults to `neutral`

### Draft email creation

The flow creates an Outlook draft reply with a standard HTML layout:

- Reply content first
- Separator line
- Original email headers `From`, `Sent`, `To`, `Cc`, `Subject`
- Original email body

Line breaks in reply content and original body are converted to `<br/>` so the draft renders correctly.

### Folder and category handling

Folder management and category management are handled in separate conditional blocks after the draft is created. This ensures the draft is produced even if routing is missing or defaults are used.

### Tracking

After processing, the flow writes a record to a tracking store for auditing and operational visibility.

### Operational constraints

- If the AI provider usage limit is reached, the agent call or prompt steps can fail. That is a capacity issue, not a logic issue.
- If safety enforcement blocks the content, the agent may not return a normal response. The flow should treat that as an exception path and still avoid producing misleading output.

## What is intentionally removed from this public repo

- Mailbox addresses
- Tenant and environment identifiers
- Connection references
- Agent IDs
- Internal list and tracking store names
- Company specific folder names, categories, and taxonomy values
- Any keys, secrets, or unique identifiers

## Repo contents

This repo should contain:

- High level architecture documentation
- Agent contract and markers
- Flow overview and parsing approach
- Redaction safe examples

This repo should not contain:

- Raw exported flow JSON unless fully redacted
- Any environment specific IDs
- Any actual mailbox addresses

## Documentation map

- `docs/architecture-overview.md`
- `docs/agent-contract.md`
- `docs/flow-processing.md`
- `docs/redaction-safe-example.md`
- `SECURITY.md`
- `CONTRIBUTING.md`
- `SUPPORT.md`
