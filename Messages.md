# Messages

A message is the basic unit of communication through the framework. Every event, command, query and response is considered within the framework as a message.

Messages are represented as envelopes, which consist of two components:

* **Metadata** - information about the message.
* **Payload** - the message itself.

The payload could be anything; the fields it contains depend on the type of message. The metadata could also contain anything, but there are a set of specific fields that we use by convention, some of which are mandatory.

## Metadata

Below are the metadata fields that are known by the framework:

| Field  | Required | Type | Description |
| --- | --- | --- | --- |
| id  | Yes  | UUID | A unique UUID that is used to track the message as it passes through the system. |
| name | Yes | String | The type of message. In the case of commands and queries, this is also referred to as the action name. This is used for many purposes, including dispatching messages to handlers, and for matching messages up with JSON schemas for validation. |
| userId | Yes | UUID | The id of the user that initiated message. This might be a human user or a system user. If a message is generated as a result of another message, the userId is typically propagated. |
| sessionId | No | UUID | If the message originated from a user-based session, this field contains the session id |
| clientCorrelationId | No | UUID | A correlation id supplied by the client if they need to track result of sending a message at a later point. |
| causation | No | Array(UUID) | An list of message ids recording the cause of this message. When a new message is created as a consequence of another message, the id of the original message is appended to the causation id list and copied to the new message. |