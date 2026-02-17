# Flow Processing and Parsing

## Trigger and intake

- Trigger: new email in Outlook inbox
- Pull latest message and relevant metadata

## Payload normalization

- Sanitize quotes
- Replace line breaks with spaces
- Trim body to maximum safe length
- Build predictable JSON object

## Agent call

- Send normalized JSON to HR Inbox agent
- Receive a single marker based text payload

## Reply parsing

- Parse only text between `<<<REPLY_START>>>` and `<<<REPLY_END>>>`
- Trim output before draft generation

## Routing parsing

- Parse only text between `<<<ROUTING_START>>>` and `<<<ROUTING_END>>>`
- Extract `Folder`, `Category`, `SubCategory`, `Sentiment` using key boundary logic

## Routing defaults

If routing markers are missing or incomplete, apply:

- Folder: `INBOX`
- Category: `No Knowledge`
- SubCategory: `No Knowledge`
- Sentiment: `neutral`

## Draft creation

Build Outlook draft HTML in this order:

1. Reply body
2. Separator line
3. Original headers `From`, `Sent`, `To`, `Cc`, `Subject`
4. Original body

Convert line breaks to `<br/>` in both reply and source body sections.

## Post draft deterministic handling

- Run folder logic
- Run category logic
- Write processing record to tracking store

## Exception paths

- Capacity limits in AI provider can fail call steps
- Safety enforcement may block standard response pattern
- Flow should fail safely and avoid misleading outputs
