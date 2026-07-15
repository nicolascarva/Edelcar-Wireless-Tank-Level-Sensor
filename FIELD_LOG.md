## Entries

### 2026-07-15 — [Phase 1] Shelly Plus Uni input notifications
**Who:** Claude (session)
**Location:** Remote
**Status:** ✅ Done

**What happened:**
- Wrote `docs/shelly-plus-uni-input-notifications.md`: how to configure the
  Shelly Plus Uni to notify on input change — app push (scene), webhook →
  Node-RED, MQTT → Node-RED, and on-device script options
- Added importable flow `node-red-flows/shelly-uni-input-webhook.json`
  (webhook endpoint + MQTT branch)

**Next steps:**
- Wire signal to IN1, set input type to Switch, create the two webhooks
- Test against Node-RED on the office PC (browser-test the endpoint first)

### 2026-03-26 — [Phase 1] Repo initialization
**Who:** Nicolas
**Location:** Office
**Status:** ✅ Done

**What happened:**
- Created GitHub repo structure

**Next steps:**
- Complete office test with Node-RED dashboard on own PC
- Export first working flow to `node-red-flows/`
