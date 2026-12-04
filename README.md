# bord

A local web-based board for notes, existing AI sessions, transcript clips, files and diffs.

Draw a rectangle, write a note or ask an agent. Say "put it on the board" to capture an answer or artifact without moving the entire conversation.

![Board concept](docs/board.svg)

## Concept

- Coordinated canvas with snapping, content-driven sizing, collision handling and saved virtual spaces.
- Command-drag to create a note; paste or drop images; pan, zoom and focus on an object.
- Existing interactive sessions controlled through a Herdr adapter. Use existing transcripts for rendering; investigate Wadachi.
- Clipboard-like clips with source references, linked notes and session-scoped context.
- Local API and hooks for agents to publish and update objects. Optional proactive suggestions.
- Native agents and durable workflow orchestration can come later.

![Capture flow concept](docs/capture.svg)

## Status

Design notes only. Images are wireframe mockups, not screenshots of a running app.

See [concept and implementation notes](docs/concept.md).