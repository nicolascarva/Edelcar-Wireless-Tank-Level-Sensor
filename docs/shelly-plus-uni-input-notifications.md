# Shelly Plus Uni — Notifications When an Input Changes

How to make a Shelly Plus Uni notify you (phone push, Node-RED dashboard, or
any HTTP/MQTT consumer) whenever one of its digital inputs changes state —
e.g. a float switch, door contact, pump-run signal, or alarm relay wired to
the tank installation.

> Written against Gen2 firmware 1.x. Exact menu labels can vary slightly
> between firmware versions — if something is named differently, look for the
> equivalent under **Settings** or the input's channel page.

---

## 0. Prerequisites

1. Power the Uni (12–24 V DC or 24 V AC on its power terminals) and wire your
   dry-contact signal to **IN1** (and optionally **IN2**). The inputs are
   voltage-sensing — check the wiring diagram on the box for whether your
   signal source needs the supplied voltage divider.
2. Get the Uni on Wi-Fi: join its AP (`ShellyPlusUni-XXXX`), open
   `http://192.168.33.1`, and configure your Wi-Fi. Note the IP your router
   assigns (set a DHCP reservation — you'll use this IP in webhooks/Node-RED).
3. Open the local web UI at `http://<uni-ip>`.

### Set the input mode

On the input's channel page → **Settings → Input/Output settings** set the
input type:

- **Switch** — for level signals (float switch, contact open/closed). This is
  what you want for "notify when the input changes". Events fired:
  `toggle_on` / `toggle_off`.
- **Button** — for momentary pushes (`push`, `long_push`, `double_push`).

Use **Switch** unless you specifically have a pushbutton.

---

## Option A — Phone push notification (Shelly app, no extra infra)

Easiest if you just want a notification on your phone.

1. Add the Uni to the **Shelly Smart Control** app (device must be cloud-connected:
   web UI → **Settings → Cloud** → enable).
2. In the app, create a **Scene**:
   - **When**: the Uni's input (e.g. *Input 1*) is **On** (and a second scene
     for **Off** if you want both edges).
   - **Then**: **Send push notification** — write the message, e.g.
     `"Edelcar tank room: float switch CLOSED"`.
3. Save and test by toggling the input.

Notes:
- Requires internet + Shelly Cloud; latency is usually 1–5 s.
- Scenes run in the cloud, so this won't work during an internet outage. For
  anything operationally critical, pair it with Option B or C (both are LAN-local).

---

## Option B — Webhook (Action URL) → Node-RED

This is the best fit for our stack: the Uni calls a Node-RED HTTP endpoint
directly over the LAN the instant the input changes. No cloud dependency.

### B.1 Create the Node-RED endpoint

Import `node-red-flows/shelly-uni-input-webhook.json` (in this repo), or build
it by hand:

- **http in** node: method `GET`, URL `/shelly/input`
- wire to a **function**/**change** node that reads `msg.req.query`
  (`device`, `input`, `state`)
- wire to an **http response** node (returns 200 so the Shelly marks the hook
  as delivered)
- fan out to whatever you want: dashboard notification node, debug, email, etc.

The endpoint is then reachable at:

```
http://<node-red-pc-ip>:1880/shelly/input?device=uni1&input=1&state=on
```

Test it in a browser first — you should see the request appear in the debug
sidebar.

### B.2 Create the webhooks on the Uni

In the Uni web UI → the input's channel page → **Actions** (a.k.a.
**Webhooks**) → **Add action**:

| Field | Value |
|---|---|
| Condition / event | **Input toggled ON** (`input.toggle_on`) |
| URL | `http://<node-red-pc-ip>:1880/shelly/input?device=uni1&input=1&state=on` |
| Enabled | ✔ |

Add a second action for **Input toggled OFF** with `state=off` in the URL.
Repeat for IN2 if used. A device supports up to 20 webhooks, each with up to
5 URLs.

Useful extras on the action form:

- **Repeat/retrigger interval** — minimum seconds between two firings. Set
  this (e.g. 30–60 s) if the signal can chatter, so you don't get spammed.
- **Active time window** — restrict to working hours if desired.

Equivalent RPC call, if you'd rather script the setup than click through the UI
(run from a browser or `curl`):

```
http://<uni-ip>/rpc/Webhook.Create?cid=0&enable=true&event="input.toggle_on"&urls=["http://<node-red-pc-ip>:1880/shelly/input?device=uni1&input=1&state=on"]
```

(`cid` is the input channel: 0 = IN1, 1 = IN2. List existing hooks with
`http://<uni-ip>/rpc/Webhook.List`.)

### B.3 Gotchas

- Node-RED's PC must have a **fixed IP** and Windows Firewall must allow
  inbound TCP 1880 on the private network.
- Webhooks are fire-and-forget with limited retries — if the PC is off when
  the edge happens, that event is lost. MQTT (Option C) with a broker gives
  you a more robust pipe.

---

## Option C — MQTT → Node-RED

Best long-term option, and consistent with how the NCD tank sensors already
feed Node-RED. Requires an MQTT broker (e.g. Mosquitto on the dashboard PC).

### C.1 Enable MQTT on the Uni

Web UI → **Settings → MQTT**:

- **Enable**: ✔
- **Server**: `<broker-ip>:1883`
- Leave the client ID / topic prefix at its default (`shellyplusuni-<deviceid>`)
  or set something readable like `edelcar/uni1`.
- Enable **"Generic status update over MQTT"** if present (publishes status
  changes to `<prefix>/status/...`).

Reboot the device when prompted.

### C.2 What gets published on an input change

Two useful topics (with prefix `edelcar/uni1`):

- `edelcar/uni1/events/rpc` — a `NotifyStatus` JSON frame on every change:

  ```json
  {"src":"shellyplusuni-a8032ab12345","dst":"...","method":"NotifyStatus",
   "params":{"ts":1752555600.12,"input:0":{"id":0,"state":true}}}
  ```

- `edelcar/uni1/status/input:0` — the input's status object, e.g.
  `{"id":0,"state":true}`.

### C.3 Node-RED side

- **mqtt in** node subscribed to `edelcar/uni1/status/input:0` (or
  `.../events/rpc` and filter `params["input:0"]`).
- JSON node → switch node on `msg.payload.state` → notification/dashboard.

The importable flow in `node-red-flows/shelly-uni-input-webhook.json` includes
a commented MQTT branch alongside the webhook branch.

---

## Option D — On-device script (advanced)

The Uni runs mJS scripts (web UI → **Settings → Scripts**). Useful when you
need logic before notifying (debounce, only-if-both-inputs, etc.):

```js
// Notify Node-RED when input 0 changes, with the new state in the URL
Shelly.addStatusHandler(function (e) {
  if (e.component === "input:0" && typeof e.delta.state !== "undefined") {
    let state = e.delta.state ? "on" : "off";
    Shelly.call("HTTP.GET", {
      url: "http://<node-red-pc-ip>:1880/shelly/input?device=uni1&input=1&state=" + state
    });
  }
});
```

Save, **Start** the script, and enable **Run on startup**.

---

## Which option should we use at Edelcar?

- **Now (office test):** Option B — zero extra software, easy to demo.
- **Field deployment:** Option C (Mosquitto broker on the dispatch PC) so
  Shelly inputs and NCD sensor data arrive through the same MQTT pipe, plus
  Option A scenes for phone pushes on critical alarms.

## Troubleshooting

- Nothing fires → check the input type is **Switch**, and watch the input's
  state change live on the device's web UI home page while you toggle it.
- Webhook created but Node-RED sees nothing → test the URL from a browser on
  another machine; if that fails it's IP/firewall, not the Shelly.
- Notifications flood → set the action's repeat interval; note the device
  also rate-limits (~80 notifications per 60 s).
- Check delivery log: `http://<uni-ip>/rpc/Webhook.List` shows configured
  hooks; the **Debug → Logs** page in the web UI shows firing attempts.
