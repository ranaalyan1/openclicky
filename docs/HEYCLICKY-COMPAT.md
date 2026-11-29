# HeyClicky compatibility

Generated from `core/src/compat/heyclicky.ts` (`HEYCLICKY_SURFACE`).
OpenClicky copies the *surface* a HeyClicky model or client expects, never its code.

## `browser`

the user's Chrome through the extension: tabs, DOM snapshots, page actions

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `open {url}` | `web.navigate` | implemented | fetches and returns title, text, links |
| `extract {tabId}` | `web.navigate` | degraded | re-reads the page text without refs |
| `snapshot {tabId}` | `web.state` | implemented | indexed role: name [ref] lines |
| `click {ref}` | `web.click` | implemented | ref maps to elementIndex |
| `fill {ref,text}` | `web.type` | implemented |  |
| `search {query}` | `web.search` | implemented | Brave when key 2 is set, DuckDuckGo otherwise |
| `tabs` | — | absent | single-tab runtime; no tab group yet |
| `batch {steps}` | — | absent | chain single calls for now |
| `javascript {code}` | — | absent | needs the Playwright worker tier |
| `press / scroll / wait_for / back` | — | absent | coming with the actor tier |
| `upload / download / dialog` | — | absent |  |
| `screenshot / click_at / hover_at / drag_at / type` | — | absent | pixel tier lands with the sandbox worker |
| `keep {tabId,why}` | — | absent | nothing to keep in a single-tab runtime |

## `mac_step`

one PC step on the user's own screen, shown as a card and approved first

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `inspect screen` | `pc.a11y_tree` | degraded | returns the accessibility tree instead of performing a step |
| `screenshot` | `pc.screenshot` | implemented |  |
| `click / type / keys / scroll` | `pc.click | pc.type_text | pc.press_key | pc.scroll` | degraded | explicit commands instead of one outcome-driven step |
| `launch app` | `pc.launch_app` | implemented |  |
| `single outcome-driven step with a card` | — | absent | compose the pc.* commands above; HITL cards already gate them |

## `sessions_spawn`

hand background work to a helper task

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `spawn` | — | absent | no sub-session runtime yet; the executor handles the whole turn |
| `send / status / interrupt / yield` | — | absent |  |

## `clicky_memory`

the assistant's long-term notes about the user

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `read / save` | — | absent | memory lives in the host agent (Base44), not in the openclicky core |

## `clicky_artifacts`

files and documents the assistant produced

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `list / open / reveal` | `pc.files.read` | degraded | plain file reads only |

## `open_url`

opens a link in the browser the user already has open

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `open {url}` | `web.navigate` | implemented | same call, returns title and page text |

## `copy_to_clipboard`

puts text on the clipboard so the user can paste it somewhere

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `copy {text}` | `pc.clipboard` | implemented |  |

## `insert_text`

types text into whatever field has focus on the user screen

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `insert {text}` | `pc.type_text` | implemented | no field targeting; it types into focus |

## `file_read`

reads a file the user points at

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `read {path}` | `pc.files.read` | implemented | text files, truncated, approval per call |
| `list {folder} / write {path, content}` | — | absent | listing and writing land with the sandbox worker |

## `shell_exec`

runs a shell command on the user machine

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `run {command}` | — | absent | no shell runtime; needs the sandbox worker and a per-call approval card |

## `google_calendar_find_events`

reads the user calendar through their connected Google account

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `find {query, timeMin, timeMax}` | — | absent | no Google connector yet |

## `google_calendar_create_event`

creates an event on the user calendar

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `create {title, start, end}` | — | absent | no Google connector yet |

## `play_on_spotify`

starts a track in the user Spotify

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `play {query}` | — | absent | HeyClicky resolves the track server-side then deep-links into the app; no Spotify connector here |

## `save_memory`

writes a durable note about the user

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `save {text}` | — | absent | memory lives in the host agent, not in the openclicky core |

## `clicky_progress`

streams a progress line to the card while a long job runs

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `report {text}` | — | absent | the executor already emits progress; a dedicated tool lands with sub-sessions |

## `drawing`

draws on the user screen from a small program the app renders

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `draw {code}` | — | absent | needs a renderer; HeyClicky runs the program in a V8 sandbox |
| `save_drawing {id}` | — | absent |  |

## `routines`

schedules the assistant to run a job later or on a repeat

| HeyClicky action | OpenClicky command | Status | Notes |
|---|---|---|---|
| `create / list / cancel` | — | absent | no scheduler in the core yet |

