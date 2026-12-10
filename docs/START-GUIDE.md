# Start Guide

Install + first notes. Entry map: [ENTRY.md](./ENTRY.md). Rules: [LAW.md](./LAW.md).

## Three ideas

1. **Notes on disk are the record** — not the chat
2. **Load little** — short index, at most two notes
3. **Nothing permanent until you accept**

## The wiring (why it works cold)

Two homes, one authority:

| Home | Role |
|------|------|
| **Projects folder on disk** | Single source of truth. Markdown vault, git-backed. |
| **Agent memory slot** (Grok 16KB, Claude project memory, etc.) | Residue pointers only. Never facts, never law. |

Any CLI that clones the repo reads three files in order and knows how to operate — no prompt engineering:

```text
1. AGENTS.md   — how to claim work on the repo
2. RECOLLECT.md (public: LAW.md) — how to read/write the vault
3. CONNECTORS.md — which adapters exist, what they must not become
```

The agent composes a small **Active Overlay** (session context + index hits + at most one hub) capped at four thousand tokens, works inside it, and closes it. Truth never lives in the chat or the memory slot — only on disk.

## Install

**Unix:**

```bash
npx -y recollect-os init ~/recollect
npx -y recollect-os smoke --root ~/recollect --gate
```

**Windows (recommended):**

```bash
npm i -g recollect-os
recollect-os.cmd init %USERPROFILE%\recollect
recollect-os.cmd smoke --root %USERPROFILE%\recollect --gate
```

Connect a host: [ATTACH.md](./ATTACH.md) · fixtures [`../examples/attach/`](../examples/attach/).

| Path | Do |
|------|----|
| **Any MCP host** | Use ATTACH + examples |
| **Cursor** | `init` already wrote the wire — open the vault folder |
| **No tools yet** | Draft in chat; you write the file yourself |

**Known limit:** tools cannot block free-form host edits. Permanent path = draft then accept.

## First notes

1. Name **one** thing to track.
2. Draft a short note (title · what's true now · next).
3. Write only after you accept.
4. Stop when you say you're done with onboarding.

After that: short index → **what's true now** only. More depth only when the task needs it → [LAW.md](./LAW.md) · [WRITE-CLASSES.md](./WRITE-CLASSES.md).
