# Redaction Safe Example

## Input payload example

```json
{
  "messageId": "REDACTED_MESSAGE_ID",
  "conversationId": "REDACTED_CONVERSATION_ID",
  "receivedTime": "2026-02-17T12:34:56Z",
  "subject": "Question about PTO carryover",
  "from": "employee@redacted.example",
  "toRecipients": ["hr-inbox@redacted.example"],
  "ccRecipients": [],
  "body": "Hello HR, can you confirm PTO carryover rules for this year?"
}
```

## Agent response example

```text
<<<REPLY_START>>>
Thanks for your message. We need a manual review because approved knowledge was not found for this request.
<<<REPLY_END>>>
<<<ROUTING_START>>>
Folder=INBOX
Category=No Knowledge
SubCategory=No Knowledge
Sentiment=neutral
<<<ROUTING_END>>>
```

## Notes

- This sample uses placeholder values only
- No tenant identifiers, connection references, or mailbox addresses are included
