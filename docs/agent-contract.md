# Agent Contract

## Input contract

The agent receives normalized JSON with fields such as:

- `messageId`
- `conversationId`
- `receivedTime`
- `subject`
- `from`
- `toRecipients`
- `ccRecipients`
- `body`

## Output contract

The agent must return one text response containing these marker blocks.

Reply markers:

- `<<<REPLY_START>>>`
- `<<<REPLY_END>>>`

Routing markers:

- `<<<ROUTING_START>>>`
- `<<<ROUTING_END>>>`

Routing keys:

- `Folder=...`
- `Category=...`
- `SubCategory=...`
- `Sentiment=...`

## Agent behavior requirements

- Use only newest message content
- Do not invent policy
- Include reply markers always
- Return no knowledge reply when approved knowledge is unavailable
- Include routing markers when possible

## No knowledge behavior

When approved knowledge is missing, return a polite manual follow up style message inside the reply markers.
