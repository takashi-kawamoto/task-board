# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`task-board.html` is a single self-contained HTML file implementing a Japanese-language team kanban/task board ("タスクボード"). There is no build system, no package manager, no dependencies, and no test suite — everything (HTML, CSS, JS) lives in this one file.

## Running / testing changes

There is no dev server or build step. Open `task-board.html` directly in a browser (double-click, or `start task-board.html` on Windows) to run and manually test it. Reload the page after edits.

Since there's no automated test suite, verify changes by exercising the UI directly in a browser: add/edit/delete a task, drag a card between columns, add/remove a member, edit the title, and export/import JSON.

## Architecture

Everything is defined inside one IIFE at the bottom of the file (`<script>(() => { ... })()</script>`).

- **State**: a single `state` object (`{ title, members, tasks }`) is the source of truth. `tasks` are flat objects `{ id, title, note, assignee, status }` with `status` one of `"todo" | "doing" | "done"`.
- **Persistence**: `state` is persisted to `localStorage` under the key `team-kanban-board-v1` via `saveState()`, and reloaded via `loadState()` on init. There is no backend — this is entirely client-side/local.
- **Render loop**: there is no reactive framework. Any state mutation is followed by an explicit call to `render()`, which re-renders members, tasks, and dashboard stat counts, then persists to `localStorage`. When adding new mutations, follow this same call-then-`render()` pattern.
- **Task cards**: built via `createTaskElement()` and use native HTML5 drag-and-drop (`draggable`, `dragstart`/`dragend` on cards; `dragover`/`dragleave`/`drop` on `.column` elements) to move tasks between status columns.
- **Dialog**: task add/edit uses a single native `<dialog>` element (`#taskDialog`) reused for both create and edit, gated by the `editingTaskId` variable (`null` = creating new).
- **Import/export**: `exportJson()` downloads the current state as a JSON file; `importJson()` reads a file via `FileReader`, validates shape loosely, and replaces `state` wholesale.
- **XSS safety**: all user-supplied strings (task titles/notes, member names) are passed through `escapeHtml()` before being interpolated into `innerHTML`. Preserve this when adding any new interpolated HTML.

## Conventions

- UI strings and code comments in this file are Japanese; keep new user-facing text in Japanese to match.
- No external libraries or CDN scripts — keep the file dependency-free.
