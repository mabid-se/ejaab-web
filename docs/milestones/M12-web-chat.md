# M12: Web Chat

| | |
|---|---|
| Phase | E. User web app |
| Previous milestone here | M11 |
| Read | In `docs/requirements/`: `CHAT_AND_MODERATION`; `docs/STANDARDS.md` §3 |

**Goal:** two connected users can chat in the browser as they do on mobile.

## Slices in build order

> These are features, not slices. Before starting, the owner splits them into slices in `DELIVERY_PLAN.md`.

**1. Chat**
- F12.1 Real-time chat in the browser (WebSockets), images with moderation, presence, edit, archive, wali view.
- F12.2 Web notifications by email and browser notifications.

## Main rules

- Chat uses a WebSocket straight to the Go API. Everything else still goes through tRPC.
- Notification text is generic: no names and no message content.

## Acceptance criteria

Same as mobile M6.

## Open points

- **How the browser proves who it is to the WebSocket** is decided in this milestone's first spec.
