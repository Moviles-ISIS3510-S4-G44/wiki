# Peer-to-peer chat idea (Android + FastAPI)

## 1) High-level architecture

```text
Android App A <-> FastAPI (auth + signaling + presence) <-> Android App B
                    |                     |
                    |                     -> push notifications (FCM) for offline users
                    -> optional relay/TURN for NAT/firewall traversal
```

For "peer-to-peer" chat in mobile, use this practical split:
- **Client-to-client data path**: WebRTC DataChannel (true P2P when possible)
- **Server responsibilities**: auth, signaling, presence, message metadata, fallback relay

If strict P2P is too complex at first, start with **WebSocket via FastAPI**, then evolve to WebRTC.

---

## 2) Transport options (recommended path)

### Option A (MVP): WebSocket chat through FastAPI
- Easier to build/debug.
- Works reliably across NATs.
- Server relays all messages.

### Option B (Phase 2): WebRTC DataChannel (P2P)
- Lower latency and less server bandwidth when direct connection works.
- Requires signaling + STUN/TURN.
- More operational complexity on mobile networks.

Recommended rollout:
1. Ship WebSocket first.
2. Add WebRTC for 1:1 chat sessions where P2P succeeds.
3. Keep server relay fallback for unstable networks.

---

## 3) Core message contract

```json
{
  "message_id": "uuid-v7",
  "chat_id": "uuid",
  "sender_id": "user_123",
  "recipient_id": "user_456",
  "sent_at": "2026-03-01T23:45:22.123Z",
  "type": "text",
  "body": "hello",
  "attachments": [],
  "status": "sent",
  "client_seq": 42,
  "schema_version": 1
}
```

Status lifecycle:
- `queued` -> `sent` -> `delivered` -> `read`

Always include:
- idempotency (`message_id`)
- ordering hints (`client_seq`, `sent_at`)
- schema evolution field (`schema_version`)

---

## 4) Android implementation (Jetpack Compose)

### Recommended libraries
- **androidx.work:work-runtime-ktx**: retry pending sends in background.
- **androidx.room:room-ktx**: local message store + outbox.
- **org.jetbrains.kotlinx:kotlinx-serialization-json**: message serialization.
- **com.squareup.okhttp3:okhttp**: WebSocket + HTTP APIs.
- **androidx.datastore:datastore-preferences**: session/device/chat settings.
- **Firebase Cloud Messaging (FCM)**: wake app for offline message sync.

For WebRTC path:
- **Google WebRTC Android** (native SDK bindings) for DataChannel.
- STUN/TURN credentials from backend signaling endpoint.

### App-side design
- `ChatRepository` controls local-first flow:
  1. Save outgoing message locally as `queued`
  2. Send via socket/datachannel
  3. Update status when ACK arrives
- Sync worker for reconnection/replay of unsent messages.
- Keep Composables dumb; state and send logic in ViewModel/use-cases.

---

## 5) FastAPI responsibilities

### APIs
- `POST /v1/chat/token` (session/auth token)
- `WS /v1/chat/ws` (if server-relayed mode)
- `POST /v1/chat/signal/offer`
- `POST /v1/chat/signal/answer`
- `POST /v1/chat/signal/ice`
- `POST /v1/chat/ack` (delivery/read ACK)

### Services handled by backend
- User auth + authorization
- Presence (`online`, `last_seen`)
- Signaling exchange for WebRTC
- TURN credential issuing
- Push fallback when recipient offline
- Optional moderation hooks and abuse controls

---

## 6) Reliability and ordering

- Use monotonic `client_seq` per chat for ordering hints.
- Server and client both deduplicate by `message_id`.
- ACK strategy:
  - delivery ACK when recipient device persists message
  - read ACK when chat screen marks as viewed
- Retry failed sends with exponential backoff.
- Persist unsent outbox in Room.

---

## 7) Security and privacy

- TLS for all signaling and API traffic.
- Short-lived chat/session tokens.
- Validate membership in `chat_id` before accepting message.
- Consider end-to-end encryption for message payloads (especially for marketplace private chats).
- Avoid logging plaintext message bodies on backend.

---

## 8) OpenTelemetry for chat (yes, recommended)

You can use OpenTelemetry to trace chat reliability/performance end-to-end.

### Android
- Instrument spans around:
  - connect/reconnect
  - send message
  - receive ACK
  - message sync job
- Add attributes: `chat_id`, `message_type`, `transport` (`ws` or `webrtc`), `retry_count`.

### FastAPI
- Use `opentelemetry-instrumentation-fastapi`.
- Trace signaling endpoints and websocket lifecycle.
- Propagate trace context from client headers where possible.

### Key chat SLO metrics
- p95 message send-to-delivery latency
- reconnect success rate
- message failure rate
- duplicate rate (idempotency health)

---

## 9) Marketplace chat analytics (business events)

For marketplace chats, track business outcomes (not only technical telemetry):

Events:
- `chat_started`
- `first_response_sent`
- `offer_sent_in_chat`
- `offer_accepted_in_chat`
- `chat_to_order_converted`
- `chat_reported`

Useful properties:
- `listing_id`, `seller_id`, `buyer_id`
- `category`
- `response_time_seconds`
- `messages_before_conversion`
- `order_id` (if converted)

KPIs:
- Chat response time (p50/p95)
- Chat -> offer conversion rate
- Chat -> order conversion rate
- Abuse/report rate per 1k chats

---

## 10) Suggested phases

1. **Phase 1 (MVP)**
   - WebSocket relay chat via FastAPI
   - Room outbox/inbox + delivery/read receipts
   - Presence + push fallback
2. **Phase 2**
   - WebRTC DataChannel for 1:1 P2P when available
   - TURN fallback for difficult networks
   - Better moderation and anti-spam
3. **Phase 3**
   - E2E encryption improvements
   - Rich media and typing indicators
   - Full chat-to-transaction analytics dashboards
