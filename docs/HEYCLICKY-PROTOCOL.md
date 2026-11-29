# HeyClicky transport, as observed in 1.1.7

Facts about the wire protocol, read from static analysis of the shipping Windows build. No HeyClicky code is copied here; this is the observable surface, written down so OpenClicky can answer in the same shape.

Verified against `HeyClickyApp-1.1.7-win-x64-full.nupkg` (Nov 2026). Earlier builds differ slightly; 1.1.1 was the same shape with a smaller surface.

## The turn

```
POST {worker}/brain/turn
Authorization: Bearer <supabase access token>
X-Clicky-Usage-Context: <context label>
Accept: text/event-stream
Content-Type: application/json   (gzip when the body is large)
```

Body is OpenAI-Responses-shaped and carries the whole thread every time:

| field | notes |
|---|---|
| `thread` | prior items: `message`, `function_call`, `function_call_output` |
| `turn` | the current input: `words`, `fact`, `time_label`, `front_app`, `front_app_bundle_id`, `input` (`voice`\|`text`), `live_state`, `trigger`, `flow`, `silent`, `screenless` |
| `turn.screenshot` | `{ base64, mimeType: "image/jpeg", widthInPixels, heightInPixels }` |
| `turn.other_screens[]` | same shape, one per additional monitor |
| `turn.attached_images[]` | `{ base64, mimeType }` |
| `turn.page` | browser context when a page is in focus |
| `turn.highlight` | `{ gesture, text }` when the user gestured at something |
| `turn.drawing_on_screen` / `turn.drawing_code` | the current drawing program, replayed so the model can continue it |
| `turn.audio_seconds` + `turn.stt_provider` | `"gemini"` for voice turns |
| `turn_items` | items produced so far this turn |
| `session_id`, `turn_token` | session identity |
| `max_rounds` | `5` |
| `async_tools` | `true` |
| `user_layer` + `user_layer_signature` | a signed system layer the client may cache instead of rebuilding |
| `user_context`, `environment` | fallbacks when no signed layer is sent |
| `brain_model` | optional override; normally absent |
| `takeover` | only on full-drive turns |

**No `tools` array is sent.** The tool catalog lives on the server. The client implements handlers and answers unknown tools with `{"error":"not_implemented","tool":"…"}`. That is how they ship new tools without a client release, and why an old client degrades instead of crashing.

## The stream

SSE, `data:` lines only, each a JSON object with a `type`:

| `type` | payload |
|---|---|
| `text` | `{ type: "text", text: "…" }` streamed answer fragments |
| `meta` | `model`, `user_layer`, `user_layer_signature`, `guided_max_rounds`, `drive_lease_id` |
| `status` | one progress line |
| `items` | conversation items to append |
| `tool_call` / `tool_calls` | function calls to execute |
| `computer_calls` | `{ call_id, actions: [...], pending_safety_checks: [...] }` |
| `search_record` | a server-side search, recorded into the thread |
| `done` | terminal, carries `cost` in USD |
| `error` | terminal, may carry `error_code` |

Client-side rules worth matching:

- 120 s timeout per turn.
- Exactly one retry, within 8 s, 150 ms later, and only when the request never reached the server.
- A stream that ends without `done` is a failure, not a short answer.
- `409` + `screenshot_files_unavailable` is its own error class.
- Paywall responses are detected by shape, not only by status code.

## Voice

- **Ears (STT):** Gemini Live, `BidiGenerateContentConstrained`, with a short-lived token from `POST /brain/ears/token`. Constraints come from the language plus a keyterms list. Deepgram is the fallback transcriber. File audio goes to `POST /brain/ears/transcribe`.
- **Mouth (TTS):** OpenAI Realtime, `?model=<minted>`, token minted by the same worker. Voice list and previews come from the account, not the client.
- PCM is 16-bit mono with a resampler and a time stretcher for barge-in.

Neither provider key is in the client. Everything is a minted, short-lived token.

## Billing

Lease based. Authorize a turn up front, refund if the user stops early:

```
GET  /agent/turn-lease/{id}/status
POST /agent/turn-lease/{id}/continue        { extra_usage_approval: "one_time" | "as_many_as_needed" }
POST /agent/turn-lease/{id}/complete
POST /agent/turn-lease/{id}/refund-early-stop
POST /agent/turn-lease/{id}/continue-after-computer-use-consent
```

Spend is metered per turn and reported as `cost` on `done`. This is a better pattern than post-hoc metering: the user cannot be surprised by a bill for work they cancelled.

## Background jobs (the local harness)

The Windows build ships a Bun-compiled JavaScript harness that runs long jobs locally. Its HTTP surface is a cursor-based long poll, not SSE:

```
POST /jobs/{id}                                create + seed files
POST /jobs/{id}/start
POST /jobs/{id}/turn                           text + images
GET  /jobs/{id}/events?after={seq}&wait=20000
POST /jobs/{id}/steer                          [new in 1.1.7]
POST /jobs/{id}/interrupt                      [new in 1.1.7]
POST /jobs/{id}/cancel                         [new in 1.1.7]
POST /jobs/{id}/answer                         [new in 1.1.7]
POST /jobs/{id}/files                          [new in 1.1.7]
PUT  /jobs/{id}/blob/{name}
GET  /jobs/{id}/workspace.tgz
```

`404`/`410` on a poll means the job is gone and must be restarted. Jobs persist to disk.

## Browser

Two halves: an MV3 extension that talks CDP through `chrome.debugger` and returns a *diff* of the DOM after each action, and a native messaging host bridging it to the app. The app side runs a loopback HTTP server and a loopback MCP server on `127.0.0.1:8787`. The model acts on DOM nodes, not pixels, whenever it can.

## What OpenClicky does differently, on purpose

- One runtime, not two. The executor handles interactive turns and long work in the same loop.
- The user's own model key, so there is no brain server and no lease accounting.
- Tools are declared client-side, versioned with the code, and an unknown tool is a bug rather than an expected degradation.
- No screenshot upload to a third party: images stay local unless the configured model endpoint is remote.

Everything in the tables above is transport shape, which is what `core/src/compat/heyclicky.ts` maps. Behaviour parity is tracked in `HEYCLICKY-COMPAT.md`.
