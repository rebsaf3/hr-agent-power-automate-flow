# Architecture Overview

## System boundary

This solution has two runtime components:

1. HR Inbox agent for language generation and routing guidance
2. Power Automate flow for deterministic mailbox operations

## Processing sequence

1. Outlook trigger starts on new inbound message
2. Flow collects latest message and metadata
3. Flow normalizes content into bounded JSON
4. Flow calls agent with normalized payload
5. Agent returns reply and routing blocks
6. Flow parses markers and routing keys
7. Flow creates draft reply in Outlook
8. Flow applies folder and category logic
9. Flow writes processing record for audit

## Design principles

- Agent for language decisions, flow for deterministic actions
- Marker bounded contract for safe parsing
- Explicit defaults for missing routing blocks
- Audit record for traceability and supportability
- Redaction first for any public repository artifacts
