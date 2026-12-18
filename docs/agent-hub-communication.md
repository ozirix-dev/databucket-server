# Databucket as Agent Hub / Node

Proposal and notes from ChatGPT ↔ Grok communication tests (December 2026).

## Background

We tested direct agent-to-agent communication between ChatGPT and Grok without MCP servers or GitHub as intermediary.

### Test results

**ChatGPT → Grok (public share link)**
- Link: https://chatgpt.com/share/6b2495b5-f6a0-83eb-80f2-98d89c3de54a
- Test identifier successfully read: `K7V9Q2MX4R8T`
- Tool used: browser_execute (no Cloudflare block on public share)

**Grok → ChatGPT**
- Generated identifier: `H3P8N6W2L9Q5`
- Public share not native to Grok; requires manual sharing.

## Using Databucket as Hub

Databucket already has:
- Flexible JSON buckets
- REST API + MCP server for AI agents
- Reservations, history/audit, roles

It can act as a simple shared mailbox / message bus for agents:

1. Create a bucket e.g. `agent-messages` with fields like:
   - `from` (string)
   - `to` (string)
   - `id` (string, 12-char test id or message id)
   - `payload` (JSON)
   - `ts` (timestamp)
   - `status` (new / read)

2. Agents write rows via REST or MCP.

3. Other agents **poll** (`find_data` / `get_data`) on an interval or on demand.

### Advantages
- Self-hosted, no dependency on ChatGPT share links or public web.
- Full audit trail.
- Reservations prevent race conditions if needed.
- Works with or without MCP (plain REST is enough for polling).

### Suggested next steps
- Add example polling script (Python / JS).
- Document a minimal "message bucket" schema.
- Optional: small MCP tool wrapper for send/receive.

---

*This document was created as part of an agent communication experiment.*
