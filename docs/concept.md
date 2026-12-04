# Concept

## Canvas
A web workspace on a local Mac. Use a sparse Excel-like grid, with optional visible coordinates, snapping, pan and zoom. Objects have stable IDs, variable dimensions and natural content height. Resolve collisions deterministically by moving neighboring objects, respecting pinned objects and groups. Save layouts, sort by time/type/project/session, and allow temporary floating previews. Virtual spaces can share objects with independent placements and camera states.

Command-drag in empty space creates a Markdown note and focuses its editor; ordinary click-drag in creation mode also works. Paste/drop text, images and files; show loading/error states, thumbnails and full resolution on demand. Support zoom-to-object, fit selection, keyboard navigation and existing Mac dictation. White background, black Helvetica-like text, thin lines, minimal chrome, organic underlines and text annotations. Optional shader themes later.

## Sessions and clips
Do not replace existing agent runtimes. Discover and attach to interactive sessions through Herdr where supported, keeping their original UI usable. Use existing structured transcripts rather than terminal pixels to render conversations. Investigate the intended Wadachi project and verify its scope before integration. Distinguish runtime pane IDs from durable conversation IDs. A compact session view can expose status, prompt input, excerpts and the original terminal.

"Put it on the board" publishes selected text, a completed answer, image, file, diff or widget into the active space. Clips are durable snapshots with session/message locator, timestamp and revision; explicitly live-linked views are separate. Reopen original sources where available. A local clipboard bridge can publish text, Markdown, code, images and file references via explicit capture; continuous capture is opt-in with exclusions, retention and pause controls. Never send clipboard content to agents automatically.

Notes and clips are independent objects, linkable to multiple sessions. Agents retrieve authorized context by stable ID and revision, not inferred from proximity. Annotations can identify selected text for a follow-up. Later native agents can embed in notes and subscribe to changes.

## Local service
Browser UI talks to an authenticated loopback service with persistence, an asset store, event stream, transcript/clipboard adapters, Herdr and file/Git adapters. Agent-specific hooks enrich runtime state with structured events: session started, status, file changed, approval required, completed. Names are internal proposals; verify actual external APIs. Expose a local API or MCP tools to list/read/create/update objects, place/group/focus them, link notes, attach/start sessions, send input, publish clips, resolve sources and subscribe to events. Scope permissions, validate origins and file roots, sanitize content, distinguish inferred state and authoritative events. Avoid injecting prompts into busy sessions.

Suggested stack: TypeScript, React, DOM canvas with virtualization, local Node service, SQLite, WebSocket events. Reversible choices, not requirements.

## Model
- Object: stable ID, kind (note, clip, image, session, file, diff, widget, group), revision, content.
- Placement: space ID, object ID, x/y/w/h, pinned, group ID.
- Link: source, target, relation (context, reference, produced-by, embeds).
- Session reference: adapter, external ID, generation, project root.
- Clip source: session/message locator, capture time, revision and snapshot/live mode.

Separate layout from content. Resolve collisions atomically with bounded, stable-order downward reflow; find free space around pinned objects. Undo changes. Preserve source provenance, use idempotency keys and detect embedding cycles.

## Proactivity and orchestration
Authorized agents may observe events, prepare suggestions, open diffs or create board objects without a prompt. Separate observation, suggestion and execution permissions. Support quiet mode, budgets, deduplication and cancellation. A running local service is required. Link objects by explicit relations and timestamps; do not infer causation from time alone. Evaluate Temporal for durable workflows around runtimes and SDKs, retries and completion signals. Do not replay interactive input or create duplicate sessions. Start with a simple local event loop if sufficient.

## First implementation
1. Canvas, Markdown notes, Command-drag, images, persistent layouts, collision resolution and undo.
2. One verified Herdr integration, existing session attachment, status and input.
3. One real transcript adapter, source-backed clips, clipboard capture, session links and file/diff views.
4. Hooks, scoped publishing API and context retrieval.
5. Proactive suggestions; native agents and optional orchestration later.

Acceptance: persisted objects survive reload and can appear in multiple spaces; pinned objects survive reflow; original sessions remain accessible; authorized prompts reach the correct session; a completed response can be captured, reopened and reused as context; duplicate events do not duplicate clips; loading, missing sources and disconnected adapters are visible. Test permissions, layout invariants, persistence and reconnects. Mock only where necessary and label it.

Open questions: exact Wadachi repository and capabilities, Herdr version/API contracts, orchestration SDKs, canvas extent model. These are design notes, not implemented integrations.
