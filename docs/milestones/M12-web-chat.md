# M12: Web Chat

| | |
|---|---|
| Phase | P2: User web app |
| Previous milestone here | M11 |
| Read | In `docs/requirements/`: `CHAT_AND_MODERATION`; `docs/STANDARDS.md` §3 |

**Goal (all projects together):** a web user and a mobile user can chat with each other in real time.

## Slices in build order

**1. Chat in the browser**
- M12-01 Chat WebSocket login: Safe browser login for the chat WebSocket (DEC-190). _(needs `ejaab-api`)_ [F12.1: DEC-064]
- M12-02 Web text chat: Text chat with sender labels, receipts, typing and online (DEC-046, DEC-063). [F12.1: DEC-064]
- M12-03 Web images and archive: Images, edit and archive (DEC-018, DEC-074, DEC-075). [F12.1: DEC-064]
- M12-04 Web wali view: Wali view, and hidden, deactivated or deleted profiles (DEC-036, DEC-061). [F12.1: DEC-064]

**2. Web notifications**
- M12-05 Email notifications. _(needs `ejaab-api`)_ [F12.2: DEC-183]
- M12-06 Browser notifications. _(needs `ejaab-api`)_ [F12.2: DEC-183]

## Main rules

- Chat uses a WebSocket straight to the Go API. Everything else still goes through tRPC.
- Notification text is generic: no names and no message content.

## Acceptance criteria

Same as mobile M6.

## Open points

- **How the browser proves who it is to the WebSocket** is decided in the M12-01 spec.
