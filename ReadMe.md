# AI Call Agent

AI Call Agent is a realtime Node.js DIFINES telephone assistant. It answers callers using only the DIFINES RAG knowledge base.

## Architecture

- **Twilio Programmable Voice:** incoming telephone calls
- **Twilio bidirectional Media Streams:** realtime μ-law audio over WebSocket
- **ElevenLabs Scribe v2 Realtime:** streaming speech-to-text and VAD turn detection
- **Local multilingual-e5-base and Supabase pgvector:** DIFINES knowledge retrieval
- **Vercel AI SDK with `@ai-sdk/groq`:** concise rendering of retrieved knowledge
- **ElevenLabs Flash:** streaming text-to-speech
- **Node.js and Express:** HTTP and WebSocket orchestration
- **Landing-page demo transport:** browser microphone and playback over a separate WebSocket

The active server does not use Python, temporary audio files, or audio transcoding.

### Project Structure

```text
server.js                 HTTP/WebSocket bootstrap
src/config.js             Environment validation and runtime configuration
src/routes.js             Health and Twilio webhook routes
src/demo-routes.js        Public landing-page demo configuration
src/call-session.js       Per-call state, streaming pipeline, and barge-in
src/assistant.js          RAG-only phone prompt and streaming response adapter
src/rag.js                DIFINES E5 retrieval adapter
src/embedding.js          Local multilingual-e5-base query embeddings
src/elevenlabs.js         Realtime STT and TTS WebSocket factories
src/websocket.js          Shared safe JSON WebSocket sender
old/                      Archived Python implementation
```

This feature-oriented structure is used instead of MVC because the application is a realtime media gateway rather than a CRUD API. Routes remain thin, provider details stay isolated, and all mutable call state is owned by one `CallSession` instance.

```mermaid
flowchart LR
    Caller[Caller] <-->|Phone audio| Twilio[Twilio Voice]
    Twilio <-->|μ-law 8 kHz WebSocket| Server[Node.js Server]
    Server -->|Audio chunks| STT[ElevenLabs Realtime STT]
    STT -->|Partial and committed text| Server
    Server -->|Caller question| RAG[Local E5 + Supabase RAG]
    RAG -->|Relevant DIFINES chunks| Server
    Server -->|Retrieved context only| Groq[AI SDK + Groq LLM]
    Groq -->|Streaming text| Server
    Server -->|Text chunks| TTS[ElevenLabs Streaming TTS]
    TTS -->|μ-law 8 kHz audio| Server
```

## Realtime Call Flow

1. Twilio sends an incoming call webhook to `/incoming-call`.
2. Express returns TwiML with `<Connect><Stream>` for a bidirectional WebSocket.
3. Twilio streams caller audio to `/media-stream` as μ-law 8 kHz chunks.
4. The server forwards those chunks directly to ElevenLabs Scribe Realtime.
5. ElevenLabs VAD commits a transcript after the caller stops speaking.
6. The server retrieves relevant chunks from the DIFINES Supabase knowledge base.
7. Groq turns only those retrieved chunks into a short, natural response.
8. Text chunks are sent immediately to ElevenLabs streaming TTS.
9. ElevenLabs returns headerless μ-law audio that is forwarded directly to Twilio.
10. When partial speech is detected while the assistant is talking, the server cancels generation and clears Twilio's playback buffer for barge-in.

### Call Logic Diagram

```mermaid
flowchart TD
    A[Incoming phone call] --> B[Twilio requests /incoming-call]
    B --> C[Server returns TwiML Connect Stream]
    C --> D[Twilio opens /media-stream WebSocket]
    D --> E[Create call-scoped CallSession]
    E --> F[Connect ElevenLabs STT]
    E --> G[Send initial greeting through TTS]
    G --> H[Forward assistant audio to Twilio]

    F --> I{Twilio event}
    I -->|Media| J[Forward caller audio to STT]
    I -->|Stop or disconnect| Z[Close provider sockets and clear call state]

    J --> K{STT result}
    K -->|Partial transcript| L{Assistant speaking and interruption meaningful?}
    L -->|Yes| M[Cancel current generation and clear Twilio audio]
    L -->|No| J
    M --> J

    K -->|Committed transcript| N[Update booking state and conversation history]
    N --> O[Stream conversation context to Groq]
    O --> P{Response received?}
    P -->|No| Q[Retry once or log provider failure]
    Q -->|Retry succeeds| R[Buffer text to phrase boundary]
    Q -->|Retry fails| J
    P -->|Yes| R
    R --> S[Stream text chunks to ElevenLabs TTS]
    S --> T[Forward generated audio to Twilio]
    T --> U{Call still active?}
    U -->|Yes| J
    U -->|No| Z
```

Each call has its own `CallSession`, provider connections, conversation history, booking state, interruption state, and audio buffers. This keeps simultaneous calls isolated from one another.

## Requirements

- Node.js 20 or later
- Groq API key
- Supabase URL and service role key for the DIFINES RAG database
- ElevenLabs API key with realtime STT and TTS access
- ElevenLabs voice ID
- Twilio account and voice-enabled number
- Public HTTPS/WSS deployment URL

## Installation

```bash
npm install
npm run models:download
```

Configure `.env`:

```env
GROQ_API_KEY=your_groq_api_key
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
ELEVENLABS_API_KEY=your_elevenlabs_api_key
ELEVENLABS_VOICE_ID=your_elevenlabs_voice_id
PUBLIC_URL=https://your-domain.example
PORT=8010
CONVERSATION_LANGUAGE=en

# Landing-page browser demo
DEMO_PHONE_NUMBER=+16893997600
LANDING_PAGE_ORIGIN=https://your-landing-page.example
DEMO_RING_DELAY_MS=2000
DEMO_MAX_CALL_SECONDS=300
DEMO_MAX_CONCURRENT_SESSIONS=3

# Optional tuning
GROQ_CHAT_MODEL=openai/gpt-oss-20b
EMBEDDING_MODEL_PATH=./models/multilingual-e5-base
EMBEDDING_DIMENSION=768
EMBEDDING_MAX_CONCURRENCY=2
EMBEDDING_CACHE_SIZE=200
RAG_MATCH_COUNT=3
ELEVENLABS_STT_MODEL=scribe_v2_realtime
ELEVENLABS_TTS_MODEL=eleven_flash_v2_5
VAD_SILENCE_SECONDS=0.7
RAG_MATCH_COUNT=5
RAG_MIN_SIMILARITY=0.45
RAG_REQUEST_TIMEOUT_MS=10000
```

Do not commit `.env` or share API keys. It is already excluded by `.gitignore`.

## Start

```bash
npm start
```

The start command watches `.env` and automatically restarts the server whenever that file changes.

Set the Twilio phone number's incoming voice webhook to:

```text
POST https://your-domain.example/incoming-call
```

The application returns TwiML that instructs Twilio to establish:

```text
wss://your-domain.example/media-stream
```

The deployment proxy must support WebSocket upgrades and long-lived connections.

## Endpoints

| Endpoint | Protocol | Purpose |
| --- | --- | --- |
| `/` | HTTP GET | Health response |
| `/incoming-call` | HTTP GET/POST | Returns bidirectional Media Stream TwiML |
| `/media-stream` | WebSocket | Full-duplex Twilio audio transport |
| `/demo/config` | HTTP GET | Public demo number and browser WebSocket details |
| `/demo-call` | WebSocket | Browser demo call transport |

## Landing-Page Demo

Set the landing page's public backend origin at build time:

```env
VITE_AI_BACKEND_URL=https://your-backend.example
```

The browser fetches `/demo/config`, asks for microphone permission, and opens `/demo-call`. The server validates the dialed number, reports `ringing`, waits `DEMO_RING_DELAY_MS`, reports `answered`, and sends the same configured greeting used by Twilio calls.

Browser microphone frames are base64 PCM16 mono at 16 kHz. ElevenLabs TTS remains μ-law at 8 kHz so the existing low-latency TTS pipeline is shared; the landing page decodes those chunks with Web Audio. Twilio continues to use μ-law at 8 kHz on the independent `/media-stream` endpoint.

Client messages:

```json
{ "event": "start", "number": "+16893997600" }
{ "event": "media", "media": { "payload": "<base64 pcm16>" } }
{ "event": "stop" }
```

Server messages:

```json
{ "event": "status", "status": "ringing" }
{ "event": "status", "status": "answered" }
{ "event": "audio", "audio": { "payload": "<base64 ulaw>", "format": "ulaw_8000" } }
{ "event": "clear" }
{ "event": "status", "status": "ended" }
{ "event": "error", "message": "Safe public error message" }
```

`LANDING_PAGE_ORIGIN` restricts browser WebSocket upgrades in production. Public calls are also bounded by concurrent-session, call-duration, handshake-timeout, and message-size limits. Provider credentials remain backend-only.

## Conversation Behavior

- The assistant greets the caller first.
- VAD identifies natural end-of-turn silence.
- Every factual answer is grounded in relevant DIFINES knowledge-base chunks.
- Groq responses are intentionally short and are prohibited from using global knowledge.
- LLM text and synthesized speech are streamed incrementally.
- Caller speech interrupts queued assistant audio.
- Conversation history is maintained in memory for each call.

## MVP TODO and Performance Plan

The MVP should prioritize a fast, natural conversation loop before adding more booking features. The primary performance target is **less than 1.5 seconds from the end of caller speech to the first assistant audio**, measured at the p95.

- [ ] Add per-call timing metrics for end-of-speech, final transcript, first LLM token, first TTS request, and first audio sent to Twilio.
- [ ] Establish baseline p50, p95, and p99 latency from real test calls before tuning providers or buffer sizes.
- [ ] Tune VAD silence duration to reduce turn-detection delay without cutting callers off.
- [ ] Keep STT and TTS WebSockets warm and measure connection setup time and reconnect frequency.
- [ ] Tune LLM prompt size, conversation-history limits, response length, and model selection for faster first-token latency.
- [ ] Tune TTS phrase boundaries and chunk sizes so speech starts quickly without sounding fragmented.
- [ ] Add WebSocket backpressure and bounded audio queues to prevent memory growth during slow provider connections.
- [ ] Add timeouts, retries, and graceful fallback messages for STT, LLM, and TTS failures.
- [ ] Load-test concurrent calls and record CPU, memory, event-loop delay, error rate, and latency percentiles.
- [ ] Add structured logs and a lightweight performance dashboard with alerts for latency regressions and provider errors.
- [ ] Validate barge-in speed and accuracy under background noise, short interruptions, and overlapping speech.
- [ ] Run regional deployment tests and place the server close to Twilio and AI providers when network latency is significant.

After the latency and reliability targets are stable, complete the remaining MVP capabilities:

- [ ] Validate and confirm all collected booking details with the caller.
- [ ] Add additional DIFINES knowledge sources and retrieval quality tests.
- [ ] Add call outcome tracking, transcript retention rules, and configurable recording consent.
- [ ] Add automated tests for call state, booking extraction, interruption handling, and provider failure paths.

## Production Notes

- Validate Twilio webhook and WebSocket signatures before production deployment.
- Add provider reconnect and retry behavior for long-running calls.
- Move call state to shared storage before running multiple server instances.
- Track first-transcript, first-token, and first-audio latency.
- Confirm ElevenLabs plan limits for Scribe Realtime and concurrent TTS streams.
- Obtain caller consent and review recording privacy and AI disclosure requirements.
- The assistant currently gathers booking information but does not submit a real booking.

## Archived Implementation

The previous Python/OpenAI implementation remains under `old/` for reference only. It is not used by the active server.

## License

This project is licensed under the MIT License.
