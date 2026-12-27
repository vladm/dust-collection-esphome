# Dust Collection Automation — Project Summary

ESPHome-based, Home-Assistant-independent automation for a 4-machine workshop
dust collection system. A hub senses which machine is drawing current, opens the
matching blast gate over ESP-NOW, and starts the dust collector. All control
logic runs on the ESP32s themselves; HA is used only for monitoring and optional
remote control. Validated against the **latest ESPHome release** (unpinned).

Current build = the PCBs in `KiCAD/` (all ESP32-C5) with the firmware in `esphome/`.
The original hand-wired build (C6 hub, C6 gate 2) is still running in production;
its configs and schematics are frozen in `ver-1/` — don't change them for new work.

## Architecture

```
                      ESP-NOW broadcast (encrypted, rolling code)
  esp32-dust-hub  ────────────────────────────────────────────────►  esp32-dust-gate1..4
  (Waveshare ESP32-C5-MINI-KIT)                                       (Seeed XIAO ESP32-C5)
   • 4x ACS724-20AB current sensors (ADC GPIO1/3/4/5)                 • MG996R servo ball valve
   • dust collector relay (GPIO10)                                    • cover entity (damper)
   • latching external switch (GPIO23): collector + one gate          • open/closed LEDs
   • collector-on LED (GPIO9)                                         • manual open button (GPIO23)
   • latching manual switch (GPIO24)                                 • optional SCT-013-030 clamp (GPIO1)
```

- **Transport**: native ESPHome `espnow` + `packet_transport` (broadcast mode).
  Hub is the provider; gates register the hub MAC as a peer. Gates also broadcast
  `manual_open`, `ct_running` + a heartbeat; the hub takes `manual_open` from
  `esp32-dust-gate1..4` and `ct_running` only from the `ct_gate_num` gate. ESPHome drops
  packets from unknown senders, so the hub sets `auto_add_peer` (no gate MACs needed;
  the PSK authenticates). Chosen over
  UDP/TCP for independence from Wi-Fi infrastructure and lowest latency.
- **Security**: XXTEA encryption (shared PSK) + `rolling_code_enable` for
  replay protection. On a **consumer**, the key goes under
  `providers: - name: ... encryption:` — top-level `encryption:` is for
  outgoing broadcasts and fails on a receive-only node
  ("No sensors or binary sensors to encrypt").
- **Traffic**: immediate transmission on any state change; full-state
  reconciliation broadcast plus a more frequent heartbeat (uptime sensor).
- **Timings** are deliberately not quoted here: the YAML `substitutions:` are the
  source of truth, and README "Tuning" lists starting ranges. Keep exact values out
  of both docs. Hard constraints: `sense_interval` > `sample_duration`; fail-safe
  timeout = several heartbeats; PSU-sharing gates' `boot_close_delay` must differ by
  more than the boot hold.

## Control logic

**Hub** (per line): ADC (multi-sample avg) → `ct_clamp` (AC RMS, cancels ACS724 DC
offset) → `calibrate_linear` (V→A) → `analog_threshold` (`lineN_sensed`, on/off
hysteresis + short delayed_off) → `lineN_detect` = sensed OR `gateN_manual_open` OR
(`ct_demand` AND N == `ct_gate_num`). `gateN_manual_open` is gate N's button, dropped by a
`timeout` filter when that gate goes silent; the filter clears `has_state()` but not
`.state`, so read it with `get_state_default(false)`. `ct_demand` is the CT gate's `ct_running`, dropped when its heartbeat
is older than `ct_link_timeout_ms` (a dead gate must not hold the collector on). What gets broadcast is a template
wrapper `lineN_current` = `lineN_detect` OR (external switch AND N ==
`external_gate_num`) — the id the gates bind to, so the external switch opens
its gate with zero gate-side changes. The wrapper also self-latches through
the run-on: once ON it holds while the collector relay is energized and no
other demand source (other lines' detect, manual, external, remote) is active,
so the last machine's gate closes only after the relay drops — ducts purge
through the open gate, collector never dead-heads. Another active demand
releases the hold immediately (a stale open gate would bleed suction). Collector relay demand = any machine ON
(`any_machine_on` reads `lineN_detect`), OR latching manual switch, OR latching
external switch (GPIO23; machine-path timing — start delay + run-on —
and opens gate `external_gate_num`), OR "Remote Collection" HA template switch.
The start delay (`collector_start_delay`; debounce only, no real gate head start —
collector motor spin-up outlasts gate travel) applies on every path except
Remote Collection:
machine via `delayed_on` on `any_machine_on`, manual via `delayed_on` on its
GPIO sensor, external via internal `external_demand` template (raw switch
drives the gate wrapper immediately; all demand checks read `external_demand`,
so the periodic reconciliation can't bypass the delay; its `delayed_off` gives
release the same run-on as a stopping machine, and the designated gate's
wrapper ORs `external_demand` in directly, so that gate closes on the same
edge that stops the relay — independent of the latch, which phantom detect
blips from floating ADCs can release early on the bench).
Sequencing: start delay (gate opens while the motor spins up), run-on
(`collector_runon`) after last machine stops or external release, **minimum-off
lockout** (`collector_min_off`, plain number of seconds; starts during lockout are queued and,
when it expires, re-check LIVE demand — raw `lineN_detect`, manual, raw
external switch, remote — never the run-on-extended `any_machine_on` /
`external_demand`, else a short run during lockout starts the collector after
the machine already stopped; a reboot implies a fresh lockout). Relay is `internal:` — every
path goes through `collector_start_req` / `collector_stop` scripts; state is
exposed via the "Dust Collector Running" sensor. Relay + LED are
`restore_mode: ALWAYS_OFF`. A periodic reconciliation makes the relay
level-driven (converges to demand even if a boot-time edge is missed).

**Gates**: `on_press`/`on_release` of the received line state drive the
calibrated servo sweep scripts. Periodic reconciliation treats hub state as
authoritative. **Fail-safe close** on heartbeat loss (`failsafe_timeout_ms`; one-shot, re-arms
on link return); since the collector relay is on the hub, a dead hub also
means the collector is off. **HA hold-open override** (`ha_override` global):
the cover's `open_action` sets it, `close_action` clears it; while set, the
line `on_release` close and the reconciliation close branch are skipped, so
a gate opened from HA stays open until closed from HA. Fail-safe and reboot
clear it. Gate-only — the hub is unaware; collector needs Remote Collection.
**Local current sensor** (`ct_fitted`): same ADC → threshold chain, only broadcast to
the hub; the gate never opens on its own reading (hub stays authoritative). With
`ct_fitted` false `ct_running` is forced OFF, since the ADC pin floats.
**Manual open button** (`manual_open`, momentary): open while held — it blocks
the same two hub closes as `ha_override`; release closes unless the override is
set or the line is ON with a live hub link. The hub sees the press as demand on that
line, so the collector starts and the line stays ON through the run-on after release.
Fail-safe still closes a held gate.
Boot closes the valve after `boot_close_delay` (none by default; the
second gate of a pair sharing a PSU waits longer than the first one's boot hold —
production gates 1+2 and 3+4 each share one, and simultaneous seat-stall at
power-on browned it out), then briefly holds the closed signal. `open_valve`
must `script.stop: boot_close` (boot race fix — boot_close's delays would
otherwise resume after an early ESP-NOW open and clobber position to closed);
`close_valve` instead does `script.wait: boot_close` (it is already a close;
stopping it would sweep from the unknown boot position, `servo_pos` 0.0).
Servo detaches at closed (seat holds), stays attached at open (holding torque;
detaching caused fall-back).

## Files

| File | Role |
|---|---|
| `esphome/esp32-dust-hub.yaml` | Complete hub config (standalone) |
| `esphome/esp32-dust-gate.yaml` | Complete gate config (standalone), shipped as gate 1; users copy it per gate |
| `KiCAD/dust-hub`, `KiCAD/dust-gate` | Schematics + PCBs (edited in Kelvin); shared library in `KiCAD/lib` |
| `media/*.svg` | README schematics, exported from `KiCAD/` and cropped |
| `ver-1/` | Frozen hand-wired build: hub, gate package + 4 per-gate files, schematics |
| `.github/workflows/validate.yml` | CI: `esphome config` on all `esp32-dust-*.yaml` (current and `ver-1/`) in the `latest` ESPHome Docker image (unpinned); secrets come from the sample file, whose dummy values must stay format-valid |

There is deliberately **one** gate config, no per-gate files: the "Per gate"
substitutions at its top (names, `line_channel`, `boot_close_delay`, servo trim) are
all that differs. Gate↔line pairing: gateN ↔ lineN_current.

Secrets (`secrets.yaml`): `wifi_ssid`, `wifi_password`, `wifi_domain`,
`wifi_fallback_password`, `api_key` (shared fleet key), `ota_password`,
`espnow_psk`, `dust_hub_mac` (hub MAC for gate peer registration),
optional `wifi_bssid_2g`.

## Hardware notes

- **ACS724LLCTR-20AB** (SOIC-8 on the hub PCB): 100 mV/A at 5 V, 2.5 V idle midpoint. Each VIOUT feeds a
  **5.1k/10k divider** (OUT → 5.1k → node A → 10k → GND; ADC taps node A;
  100 nF node A → GND) → 66.2 mV/A, ~1.66 V midpoint, ±20 A inside the C5 ADC's
  0–3.3 V range. `calibrate_linear: 0.0662 → 1.0` assumes this. Hub boards with
  ACS712-30A modules need `0.0437`; `ver-1/` boards use 10k/10k and `0.033`. Don't mix them.
  Grounds of the 5 V sensor rail and ESP32 must be common.
- **Floating ADC pins read up to 0..0.2 phantom amps** (noise RMS) — expected on
  the bench with no sensors attached; disappears once the low-impedance ACS724
  outputs are connected. Thresholds need per-line calibration against real
  machine draw.
- **Hub mains**: one 120 V line on J101 powers the board (via F101) and, unfused, pin 1 of
  J110–J113; pin 2 is the sensed hot out. All machines share it: 15 A breaker max. The hot
  bus copper needs a 14 AWG wire soldered along it. Machine neutrals return on J102 (both pins N).
- **Hub board**: on-board IRM-10-5 (5 V / 2 A) with C105 470 µF + C106
  100 nF at its output (no max capacitive load in the datasheet: stay near 470 µF).
  The C5-MINI-KIT ties 5 V to USB VBUS; D101 (1N5819, optional: a wire link if left
  out) keeps USB power out of the 5 V rail, so on USB alone the sensors and relay
  module are unpowered. Still disconnect mains before plugging in USB. The kit
  itself uses GPIO6 (battery sense), 13/14 (USB), 27 (RGB LED), 28 (BOOT).
- **Gate CT input** (J206, SCT-013-030, 33.3 mV/A): R203/R204 10k + C203 10 µF bias to
  1.65 V, R205 5.1k limits ADC pin current on inrush past the ±1.65 V range, C204
  100 nF. GPIO1 is the only ADC pin on the XIAO's side headers.
- **Servo endpoints** are per-rig. Production gates (in `ver-1/`): gate 1
  `5.1%`/`10.6%`, gate 2 `5.4%`/`10.3%`, gate 3 `5.1%`/`10.0%`, gate 4
  `5.4%`/`10.7%`; `sweep_step` is `0.045` on all four. The new gate config
  defaults to `5.4%`/`10.0%` (tightest of the four). Use the commented Test
  Min/Max Endpoint buttons to trim.

## Wi-Fi / mesh / dual-band (the big operational hazard)

ESP-NOW requires all five radios on the **same 2.4 GHz channel**. Every node is
now a dual-band C5, and a C5 node once went deaf by associating to 5 GHz (symptom:
zero reception — remote sensor "unknown", Hub Link OK disconnected; hub reboots
don't help). Mitigations in config: `band_mode: 2.4GHZ` on hub and gates (hard
radio restriction; **C5-only option**, breaks C6 builds),
`enable_rrm: false` / `enable_btm: false` on the gates (default on the hub; roaming assist invites
AP/band hops), optional `bssid:` pin (valid **only inside a `networks:`
entry**, never top-level). Also recommended: pin the mesh's 2.4 GHz channel.
`power_save_mode: none` matters — modem sleep drops ESP-NOW packets.
`reboot_timeout` side effect: during long AP outages gates reboot (and
boot-close) each time it expires, even though ESP-NOW itself would keep working.

## Diagnostics

- **"Hub Link OK"** (gate): ON = heartbeat flowing, fail-safe armed. OFF while
  "Machine Running (remote)" has a state = heartbeat missing → reconciliation
  disabled. Both dead = radio path broken (check band/channel first).
- **Gate LED link-down blink**: while the hub heartbeat is missing (never
  received since boot, or stale — same condition that drops Hub Link OK), the
  LED for the current position flashes rapidly (closed LED if closed, opened
  LED if open, both if mid-travel); steady LED returns with the heartbeat.
  Distinct from the travel indication, which *alternates* the two LEDs.
- Log narrative: gates log open/close/reconcile/fail-safe decisions; hub logs
  every collector decision incl. "Collector start deferred: ... minimum-off
  lockout active" / "Starting dust collector" / "Lockout expired but demand
  gone". `logs: packet_transport: VERBOSE` shows every received item
  ("Got sensor heartbeat ...").
- **`[S]` log-viewer lines are not firmware logs** — the dashboard/HA viewer
  renders API *state updates* interleaved with logs; no `logger:` setting can
  remove them. Fixed by making the fast ct_clamp sensors `internal:` (full
  rate for detection) and exposing throttled `copy` sensors
  for HA reporting.
- Debug component + Reset Reason / Device Info text sensors on all nodes
  (watch for brownout boot loops on the bench).

## ESPHome 2026.9.0 gotchas encountered

1. Consumer `packet_transport`: `encryption` belongs under the provider entry.
2. `packet_transport` binary sensor with `name:` requires explicit `internal:`.
3. `analog_threshold` takes `sensor_id:`, not `sensor:`.
4. `bssid` only valid inside `wifi: networks:` entries.
5. `band_mode` exists only on ESP32-C5 targets.
6. `publish_initial_state` → renamed `trigger_on_initial_state` (same codegen).
7. Fallback AP SSID limit 32 chars — `${device_name} Fallback` fits; the old
   "... Fallback Hotspot" suffix did not.
8. GPIO binary sensors do NOT trigger automations on boot state unless
   `trigger_on_initial_state: true` (needed for the latching manual switch).

## Remaining / deployment checklist

- [ ] Wire machines through J110–J113; calibrate per-line on/off thresholds from the
      throttled amp sensors (idle floor vs smallest machine draw).
- [ ] New hub board = new MAC: update `dust_hub_mac`, reflash the gates.
- [ ] Set each new gate's servo trim.
- [ ] Set `wifi_bssid_2g` + uncomment bssid pins if the mesh mis-channels.
- [ ] Pin the mesh 2.4 GHz channel; delete stale HA entities from renames.
- [x] Gate travel measured under load: shorter than collector spin-up, so
      `collector_start_delay` only needs to debounce.
- [ ] Don't wire the physical collector to the relay until sensors are in
      (floating pins create phantom demand and will run it).
