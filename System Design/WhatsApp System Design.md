# HLD: Design a Real-Time Chat System (WhatsApp)

Alice sends a photo to a group with Bob and Carol. Bob is online on another chat server and should see it quickly. Carol is offline and should get it when she reconnects within the retention window. If Alice's send request times out and she retries with the same client message ID, both recipients should still see a single message.

This interview design follows the Hello Interview walkthrough. The retry, receipt, and history choices below make the delivery guarantees explicit. [Written walkthrough](https://www.hellointerview.com/learn/system-design/problem-breakdowns/whatsapp) · [Video walkthrough](https://www.youtube.com/watch?v=cr6p0n0N-VA)

## 1. Requirements and scale

- **Messaging.** Support direct and group chats, text and attachments, and delivery and read receipts. A direct chat is a two-member conversation. Assume up to 100 members per group.
- **Online and offline delivery.** Aim for under 500 ms for online delivery in normal operation. Keep unacknowledged messages available for up to 30 days. Clients keep their own local history, with recent server-side messages available during the retention window.
- **Reliability.** A successful send means the message is durable and there is enough durable state to recover delivery. Retries can deliver the same event more than once, so clients deduplicate by message ID.
- **Scope.** Focus on messaging and media delivery. Leave calls, account management, and end-to-end key management for follow-up discussions.

**Scale estimate.** Assume 200 million daily active users sending 20 messages each. That is 4 billion messages per day, or about 46,000 per second on average. With one message write and one inbox write per direct message, that is about 93,000 logical writes per second before deduplication records, receipts, group fan-out, or replication. Estimate peak traffic and simultaneous sockets separately when sizing the store and chat servers.

## 2. Architecture

Start with one chat server and an in-memory map from user ID to WebSocket. That works while both users are connected to the same server. An inbox gives offline users a way to catch up. Once chat servers scale horizontally, Redis Pub/Sub lets the sender's server signal whichever servers currently hold the recipients' sockets.

```mermaid
flowchart LR
    A["Alice"] <-->|"WebSocket over TLS"| LB["Load balancer"]
    B["Bob"] <-->|"WebSocket over TLS"| LB
    LB <--> G1["Chat server 1"]
    LB <--> G2["Chat server 2"]
    G1 <-->|"Membership, messages and inbox"| DB[("DynamoDB")]
    G2 <-->|"Inbox sync and receipts"| DB
    G1 -->|"Publish to user channel"| R[("Redis Pub/Sub")]
    W["Fan-out worker"] <-->|"Read outbox and write inbox entries"| DB
    W -->|"Publish after inbox writes"| R
    R -->|"Notify subscribed servers"| G2
    G1 -->|"Request signed URLs"| M["Media service"]
    G2 -->|"Request signed URLs"| M
    A -->|"Direct upload"| S[("Private object storage")]
    M -->|"Verify uploaded object"| S
    S -->|"Authorized download"| B
```

| Component | Responsibility |
| --- | --- |
| Load balancer | Route each new connection to a healthy chat server. The socket stays with that server for its lifetime. |
| Chat server | Authenticate the socket, check membership, manage local connections, persist sends, push events, and handle acknowledgments and sync. |
| DynamoDB | Own membership, retained messages, pending inbox entries, send deduplication records, receipts, and outbox jobs. |
| Redis Pub/Sub | Signal live delivery across servers. A server subscribes to `user:{userId}` while it has local connections for that user. |
| Fan-out worker | Process durable outbox jobs when the full inbox fan-out exceeds the send transaction budget. |
| Media service and object storage | Authorize uploads and downloads. Keep large media transfers off the chat sockets and out of the message table. |

## 3. Interface and data model

| WebSocket command or event | Behavior |
| --- | --- |
| `createChat(participantIds)` | Validate the group size and create the conversation and its membership records. |
| `sendMessage(chatId, clientMessageId, body, attachmentIds)` | Check membership. Persist the send and return a stable `messageId`. A retry reuses `clientMessageId`. |
| `newMessage(messageId, chatId, senderId, body, attachmentIds)` | Push a message over a live socket or replay it during inbox sync. |
| `ackDelivered(messageId)` | Record receipt after the device saves the message locally. Clear that device's pending entry. |
| `markRead(chatId, acceptedAt, messageId)` | Mark the visible conversation as read through the supplied message key. |
| `syncInbox(pageToken)` | Read pending entries for the authenticated device and fetch their message payloads. |
| `getHistory(chatId, beforeKey)` | Page through retained messages using the conversation key after checking access. |
| `getReceipts(chatId, messageId)` | Read the authoritative delivery and read state for a message the caller is authorized to inspect. |

| Record | Key or index | Why |
| --- | --- | --- |
| `Chat` | `chatId` | Metadata such as title and creation time. |
| `ChatMember` | Partition `chatId`, sort `userId`. Reverse index on `userId`, then `chatId`. | List a chat's members, or find a user's chats. |
| `Device` | Partition `userId`, sort `deviceId` | List registered devices that should receive inbox entries. |
| `Message` | Partition `chatId`, sort `(acceptedAt, messageId)` | Store one payload per message and page through recent conversation history. Use the full message key in inbox entries. |
| `Inbox` | Partition `deviceId`, sort `messageId` | Find a device's outstanding messages and clear a single entry on acknowledgment. A single-device baseline can use `userId`. |
| `SendRequest` | `(senderId, clientMessageId)` | Map retries to the original message. Store a request fingerprint to detect reuse with a different payload. |
| `OutboxJob` | `messageId` | Track large fan-outs using the same device destination list on every retry. |
| `FanOutProgress` | `(messageId, deviceId)` | Record that the worker created a device's inbox entry, even after that entry is acknowledged and cleared. |
| Receipts | `(messageId, recipientUserId)` for delivery, `(chatId, userId)` for the read position | Track delivery per recipient and advance read positions without updating every prior message. |

### What the sender sees

| State | Evidence |
| --- | --- |
| **Sent** | The server has durably accepted the message and its delivery work. |
| **Delivered** | At least one device for the recipient has saved the message and acknowledged it. Other devices keep their own pending entries. |
| **Read** | The recipient explicitly marked the conversation as read through a position at or beyond this message's key. |

In a group, delivery and read state are per recipient. A delivery acknowledgment identifies the device from the authenticated socket. The server records the user's first delivery and clears that device's inbox entry in one transaction, so repeating the acknowledgment preserves the original receipt and leaves other devices' entries intact. The sender can refresh receipts after reconnecting.

With offline replay, a client can receive duplicates or see messages arrive out of order. It deduplicates by `messageId` and displays messages by the stable `(acceptedAt, messageId)` key. The read position only moves forward, even when updates arrive from several devices. A late-arriving message with a key at or before that position is covered by the read-through action. If the product must confirm that each individual message was viewed, store per-message read receipts. If the product requires strict per-chat ordering across writers, a per-chat sequencer adds coordination and can become a bottleneck in an active chat.

## 4. Walkthrough — one send, two recipients

Alice sends message `m42` to Bob and Carol. Bob's laptop is on chat server 2. Carol's phone has no active socket. The example starts with one device per recipient so the storage and acknowledgment paths are easy to trace.

```mermaid
sequenceDiagram
    actor Alice
    participant S1 as Chat server 1
    participant DB as DynamoDB
    participant PS as Redis Pub/Sub
    participant S2 as Chat server 2
    actor Bob
    actor Carol

    Alice->>S1: sendMessage with client ID a17
    S1->>DB: Check Alice's membership
    S1->>DB: Commit m42, retry key and both inbox entries
    DB-->>S1: Commit succeeded
    S1-->>Alice: Sent, message ID m42
    S1->>PS: Publish m42 to Bob and Carol channels
    PS-->>S2: Bob's channel has a subscriber
    S2-->>Bob: newMessage m42
    Bob->>S2: ackDelivered m42 after saving locally
    S2->>DB: Record Bob's receipt and clear his inbox entry
    Note over DB,Carol: Carol has no socket, so her inbox entry stays pending
    Carol->>S2: Reconnect and sync inbox
    S2->>PS: Subscribe to Carol's channel
    S2->>DB: Read pending inbox and fetch m42
    S2-->>Carol: Replay newMessage m42
    Carol->>S2: ackDelivered m42 after saving locally
    S2->>DB: Record Carol's receipt and clear her inbox entry
```

**Claim the retry key in the send transaction.** Conditionally create `SendRequest` only if the key is absent. If a concurrent attempt wins or the response is lost after a commit, read the committed record by its primary key with strong consistency and return `m42` for the same fingerprint. Reject the same key with a different fingerprint. Keep the record for at least the advertised retry window, and have clients stop retrying at that cutoff.

**Close the gap between saving and fanning out.** A transaction can commit the message, retry key, and both inbox entries together. A larger group or several devices per recipient can exceed DynamoDB's limit of 100 actions and 4 MB per transaction. In that case, commit the message and retry key with an outbox job referencing the intended device snapshot. For each destination, atomically write its inbox entry and conditionally create a completion marker. Retain the marker while the job can be retried, so a retry after Bob's ACK cannot recreate his entry. Publish after the inbox write. If the worker stops before publishing, inbox sync still recovers the message. [DynamoDB transaction limits](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_TransactWriteItems.html)

## 5. Reconnect, retries, and expiry

```mermaid
flowchart TD
    Start["Device opens an authenticated WebSocket"] --> Sub["Register socket and subscribe to the user channel"]
    Sub --> Read["Page through the device inbox"]
    Read --> Send["Deliver eligible entries and deduplicate by ID"]
    Send --> More{"Page token returned?"}
    More -->|"Yes"| Read
    More -->|"No"| Live["Continue receiving live events"]
    Send -->|"Device ACKs after saving"| Clear["Persist receipt and clear that device's entry"]
```

Wait for Redis to confirm the subscription before starting inbox sync. Live notifications include the destination device IDs so the receiving chat server pushes to matching local sockets. The sync and live paths may both deliver a message, so the device deduplicates by ID and can acknowledge it again.

Query the device's base-table partition with strong consistency so previously committed entries are visible. Use DynamoDB's `LastEvaluatedKey` for each next page, including when expiry filtering leaves an empty page. Each new sync starts at the beginning of the pending inbox. An entry inserted behind the page token during a sync can arrive live, or the next full pass can pick it up if the notification was missed. An entry stays pending until the device acknowledges it or it expires. [DynamoDB read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) · [DynamoDB query pagination](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html)

| Failure | Recovery |
| --- | --- |
| Alice times out after the server commits | Alice retries with the same client message ID. The server returns `m42`. |
| Redis drops the live notification | The inbox entry stays pending. Reconnect sync or a periodic inbox check retrieves it. Redis Pub/Sub provides at-most-once notification delivery. [Redis delivery semantics](https://redis.io/docs/latest/develop/pubsub/#delivery-semantics) |
| Bob saves `m42` but his ACK is lost | The server can resend it. Bob's client sees the same ID, keeps one copy, and sends the acknowledgment again. |
| WebSocket silently dies | Ping/pong heartbeats reveal the dead connection. Reconnect with backoff and jitter, then sync. |
| User stays offline beyond the retention window | Filter expired entries and messages at read time. DynamoDB TTL removes them asynchronously, so physical deletion can lag the product cutoff. [DynamoDB TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) |

**Quicker repair while the socket is healthy.** Periodic sync catches missed live events but adds load even when there is nothing to retrieve. An extension is to include a durable inbox version in an existing heartbeat and trigger sync when a client falls behind. Increment the version atomically with each new inbox entry. Compare versions before and after a full pass. If the version changed during the pass, repeat the pass so an insert behind the page token remains discoverable. Keep occasional sync as a backstop.

## 6. Media delivery

```mermaid
sequenceDiagram
    actor Alice
    participant Media as Media service
    participant Store as Private object storage
    participant Chat as Chat server
    actor Bob

    Alice->>Media: Request upload target for the chat
    Media-->>Alice: Attachment ID and short-lived signed PUT URL
    Alice->>Store: Upload photo directly
    Alice->>Chat: Send message referencing the attachment ID
    Chat->>Media: Confirm upload is ready and belongs to this send
    Chat-->>Bob: Deliver message with attachment ID
    Bob->>Media: Request download for the attachment
    Media-->>Bob: Short-lived signed GET URL after authorization
    Bob->>Store: Download photo directly
```

The message stores an attachment ID. At finalization, bind it to the verified object version so a second PUT using the same upload URL cannot change the photo recipients receive. The media service authorizes the download against the linked message and issues a fresh signed GET for that version while the message is retained. Keep the bound object version for the delivery window and clean up abandoned uploads. [Amazon S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) · [S3 versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/versioning-workflows.html)

## 7. Scaling choices and interview recap

| Choice | Trade-off |
| --- | --- |
| **Per-user live channels** | A server needs one subscription per connected user, which suits many direct chats. A group send may publish once per recipient user. |
| **Per-chat live channels** | One publication can signal subscribers to a large chat. Users in many chats create more subscriptions, and membership changes need careful handling. |
| **Fan-out on write for small groups** | One payload and one pending entry per recipient device make inbox reads simple. Write cost grows with the number of devices. For very large channels, a shared message log with reader cursors can reduce per-message writes at the cost of more complex reads and catch-up. |
| **Presence from active sockets** | Keep online status approximate and store last-seen timestamps on connection changes. For multiple devices, one disconnect cannot make the user offline while another socket is still alive. Avoid a durable write on each heartbeat. |

**Practice from memory.** Draw Alice sending across chat servers while Carol is offline. Point to the exact write that allows the server to say “sent.” Then walk through a missed Redis event, a lost acknowledgment, and the change needed when the group gets too large for one transaction.
