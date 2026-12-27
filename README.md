# Dust Collection Automation (ESPHome)

Automatic blast-gate and dust-collector control for a 4-machine workshop, built
entirely on ESPHome. A **hub** watches the current draw of each machine's supply
line, tells the matching **blast gate** to open over ESP-NOW, and starts the dust
collector on a relay.

All control logic runs on the ESP32s themselves — **Home Assistant is optional**.
HA (or the ESPHome dashboard) is used only for monitoring, calibration and remote
override; if the network or HA is down, the system still senses, gates and
collects. Validated against the **latest ESPHome release** (unpinned).

I've published parametric enclosure model for [gate control here](https://makerworld.com/en/models/3235178-dust-blast-gate-control-box-parametric).
You can find several models online for ball valve blast gates and design an interface
adapter between gate controlling module and ball valve.

> This describes the **current PCB build** (`KiCAD/`, all ESP32-C5). The earlier
> hand-wired build, with its firmware, pinouts and schematics, is preserved in
> [`ver-1/`](ver-1/README.md).

## What it does

- Detects which machine is running from AC current (ACS724 hall sensors, RMS with
  hysteresis) — no wiring changes to the machines beyond clamping the supply line.
- Opens only the blast gate for that machine; when the machine stops, the gate is
  held open through the collector run-on and closes only after the relay drops
  (unless another machine takes over, in which case it closes right away).
- Sequences the collector: the gate opens as the collector spins up, the collector
  runs on after the last machine stops to clear the ducts, and a minimum-off lockout
  protects the motor. [Tuning](#tuning) lists starting ranges for every timing.
- Manual paths: a latching hardware switch at the collector, a second latching
  "external" switch that also opens one configured gate (`external_gate_num`,
  currently gate 4) with full machine-path sequencing — start delay, run-on, gate
  held open until the relay drops — plus a "Remote Collection" switch for HA/voice.
- A push-button at each gate opens that gate while it is held down and starts the
  collector; after release the gate stays open through the run-on.
- One gate can carry its own split-core current sensor, for a machine whose supply
  doesn't run past the hub (a 240 V table saw, say). It starts the collector and
  opens that gate just like a machine wired to the hub.
- Fails safe: gates close if the hub goes quiet, and every node closes its
  valve and starts the relay OFF on boot.

## Architecture

```
                     ESP-NOW broadcast (XXTEA-encrypted, rolling code)
  esp32-dust-hub  ──────────────────────────────────────────────►  esp32-dust-gate1..4
  (Waveshare ESP32-C5-MINI-KIT)                                    (Seeed XIAO ESP32-C5)
   • 4x ACS724-20AB current sensors (ADC GPIO1/3/4/5)               • MG996R servo ball valve
   • dust collector relay (GPIO10)                                  • cover entity (damper)
   • latching external switch (GPIO23): collector + one gate        • open/closed LEDs
   • collector-on LED (GPIO9)                                       • manual open push-button
   • latching manual switch (GPIO24)                                • optional current sensor (GPIO1)
```

- **Transport** — native ESPHome `espnow` + `packet_transport` in broadcast mode.
  The hub is the provider; each gate registers the hub's MAC as a peer and consumes
  only its own line channel (`gateN` ↔ `lineN_current`). Chosen over UDP/TCP so the
  link does not depend on Wi-Fi infrastructure, and for lowest latency.
- **Security** — XXTEA encryption with a shared PSK plus `rolling_code_enable` for
  replay protection.
- **Gate to hub** — every gate also broadcasts its manual-button state, its
  current-sensor state and a heartbeat. The hub reads the button of
  `esp32-dust-gate1`..`4`, and the current sensor only of the gate named by
  `ct_gate_num`. `auto_add_peer` lets it accept the gates without their MACs; the PSK
  still decides whose data counts.
- **Traffic** — state changes transmit immediately; a full-state reconciliation
  broadcast and a more frequent heartbeat (uptime sensor) go out periodically.

### Hub control logic

Per line: `adc` (multi-sample average) → `ct_clamp` (AC RMS, cancels the ACS724 DC
offset) → `calibrate_linear` (volts → amps) → `analog_threshold` (`lineN_detect`:
on/off hysteresis plus a short `delayed_off`). What the gates receive is a template
wrapper `lineN_current` = detection OR the external switch on its configured gate,
so the external switch opens its gate through the normal ESP-NOW path. The wrapper
also latches through the run-on: once ON it holds while the collector relay is
still energized and no other demand source is active, so the last machine's gate
closes only after the relay turns off (the ducts purge through the open gate and
the collector is never dead-headed). If another machine / manual / external /
remote demand keeps the relay running, the hold releases immediately so a stale
gate doesn't bleed suction from the active one.

If `ct_gate_num` names a gate with its own current sensor, that gate's reading is ORed
into `lineN_detect` for its line, so everything downstream (gate, start delay, run-on,
lockout) treats it like a machine wired to the hub. If that gate goes silent for
`ct_link_timeout_ms`, its machine counts as stopped, so a dead gate can't keep the
collector running.

Each gate's manual open button is ORed into `lineN_detect` the same way (gate N on line
N), with the same timeout, so "Machine N Running" also shows ON while it is pressed.

Collector demand = **any machine running** (or a gate's manual button held) OR **latching manual switch** OR
**latching external switch** OR **"Remote Collection"**. Every path except Remote
Collection has a short start delay (`collector_start_delay`): the machine path
via `delayed_on` on `any_machine_on`, the manual switch via `delayed_on` on its GPIO
sensor, and the external switch via the internal `external_demand` template — its
raw state opens the gate immediately, while all demand checks read the delayed view,
so the periodic reconciliation cannot bypass the delay. `external_demand` also
carries the machine path's run-on `delayed_off`, and the configured gate's wrapper
ORs `external_demand` in directly — so on release the collector runs on with the
gate held open, and the gate closes on the same signal edge that stops the relay
(no reliance on the relay latch, which phantom current blips can release early
on an uncalibrated bench).

The relay itself is `internal:` — every path goes through
the `collector_start_req` / `collector_stop` scripts, so the minimum-off lockout can never
be bypassed. A start requested during the lockout is *queued*: it waits out the
remainder and then re-checks that demand is live at that moment (a machine
currently running, a gate button held, manual/external switch on, or Remote Collection on — not the
run-on tail of a machine that already stopped). Relay and LED use
`restore_mode: ALWAYS_OFF`, and a fresh boot implies a full lockout. A periodic
reconciliation makes the relay level-driven, so it converges on demand even
if a boot-time edge was missed. Actual relay state is published as
"Dust Collector Running".

### Gate control logic

`on_press` / `on_release` of the received line state run the calibrated servo sweep
scripts. The gate also reconciles periodically against the hub's state, which is
authoritative. If no hub packet arrives within `failsafe_timeout_ms`, the gate closes (one-shot,
re-arms when the link returns) — and since the relay lives on the hub, a dead hub
also means the collector is off.

**HA override:** opening a gate's "Ball Valve" cover from Home Assistant holds it
open — hub-driven closes (machine-off edge and the periodic reconciliation) are skipped
until the cover is closed from HA, which hands the gate back to the hub. The
fail-safe close and a reboot also clear the override. The override only moves the
gate; use "Remote Collection" on the hub to run the collector.

**Manual open button:** the gate is open while the button is held, and hub-driven
closes are skipped meanwhile. The hub treats the press as a machine running on that
line, so it starts the collector and runs on after the release, with the gate held open
until the relay drops. During the minimum-off lockout the start waits, and happens only
if the button is still held when the lockout ends. If another machine is running,
the gate closes soon after release instead. It also stays open if its machine is running
or the HA override is set. The hub-loss fail-safe still closes a held gate; press again
to reopen it. Without a hub link the button moves only the gate.

Boot waits `boot_close_delay` (staggered between gates that share a PSU), then
drives the valve straight to closed and holds it briefly. `open_valve` therefore does
`script.stop: boot_close` first, otherwise `boot_close`'s delays could resume
*after* an early ESP-NOW open and clobber the position; `close_valve` does
`script.wait: boot_close` instead, since the boot close already is a close and
the position is unknown until it finishes. The servo detaches at the
closed seat (the seat holds it) but **stays attached at open** — detaching there
caused a few-degree fall-back.

## Repository layout

| Path | Role |
|---|---|
| `esphome/esp32-dust-hub.yaml` | Complete hub config (standalone) |
| `esphome/esp32-dust-gate.yaml` | Complete gate config (standalone); copy it once per gate |
| `esphome/secrets.yaml-sample.txt` | Template for `esphome/secrets.yaml` (git-ignored) |
| `.github/workflows/validate.yml` | CI: `esphome config` over all device configs (Docker) |
| `KiCAD/` | Hub and gate schematics + PCBs, shared library in `KiCAD/lib` |
| `media/` | Schematic drawings exported from `KiCAD/` |
| `ver-1/` | Previous hand-wired build: firmware, pinouts, schematics (reference) |
| `CLAUDE.md` | Working notes / design rationale |

There is one gate config, shipped as gate 1. For each gate, copy it and set the
"Per gate" substitutions at the top: `device_name`, `friendly_name`,
`line_channel`, `boot_close_delay` and the servo trim. Everything below them is the
same on every gate.

## Hardware

### Bill of materials

Hub board (`KiCAD/dust-hub`):

- 1× Waveshare ESP32-C5-MINI-KIT-U or -UM (external antenna — see below; the -UM comes with headers)
- 1× Mean Well IRM-10-5 mains supply (5 V / 2 A) + T1A 250 V 5×20 mm fuse and two PCB fuse clips (Bel FC-203-22)
- 4× Allegro ACS724LLCTR-20AB current sensor, SOIC-8 (not the -20AU, which clips half the AC wave)
- 6× 950-type screw terminal, 2 pole, 9.5 mm pitch, 300 V / 30 A (AC input, neutral and the four machines)
- Bare 14 AWG copper wire for the hot bus, thinner wire for the four GND links
- 4× 5.1 kΩ + 4× 10 kΩ divider resistors (1 % if possible) + 4× 100 nF capacitors
- 4× 100 nF (sensor bypass) + 4× 1 nF (sensor filter) capacitors, 5 mm lead spacing
- 1× 470 µF (10 V or more, low ESR) + 1× 100 nF capacitor on the 5 V output
- 1× 1N5819 diode (USB protection, optional — see below)
- 1× relay module rated for the collector motor
- 2× latching switches (manual + external), 1× LED + 330 Ω resistor

Each gate board (`KiCAD/dust-gate`), ×4:

- 1× Seeed XIAO ESP32-C5
- 1× MG996R servo driving a ball-valve blast gate
- 1× 1000 µF / 10 V + 1× 100 nF capacitor, 1× 1N5819 diode
- 2× LEDs + 330 Ω resistors, 1× momentary push-button (normally open)
- Optional current sensor: 1× SCT-013-030 split-core clamp (30 A / 1 V, built-in burden),
  1× 5.1 kΩ + 2× 10 kΩ resistors, 1× 100 nF + 1× 10 µF ceramic capacitor (5 mm lead
  spacing; a small electrolytic also works, + to the R203 side)
- 5 V supply, 3 A; one can feed a pair of gates (stagger `boot_close_delay`)

### Board choice — C5, C6, or any other ESP32

The PCBs have sockets for the two C5 boards above. If you wire your own, any ESP32
variant works as long as it supports ESP-NOW (they all do) and has the required
number and type of GPIOs:

- **Hub** — 4× ADC-capable inputs, 2× digital inputs (with internal pull-ups),
  2× digital outputs.
- **Gate** — 1× PWM/LEDC-capable output (servo), 2× digital outputs (LEDs),
  1× digital input with internal pull-up (button), plus 1× ADC-capable input if it
  has a current sensor.

The provided YAML configs are **suggestions**: set `board:` and the pin
substitutions to match your particular board, and avoid its strapping pins. Two
board-specific caveats: dual-band variants (the C5) must be hard-restricted to
2.4 GHz with `band_mode: 2.4GHZ` or ESP-NOW can go deaf (see the Wi-Fi section) —
remove that line for single-band chips, where the option does not exist —
and on the classic ESP32/S-series pick **ADC1** pins for the current sensors —
ADC2 conflicts with Wi-Fi.

### Hub pinout (Waveshare ESP32-C5-MINI-KIT, ADC1 = GPIO1..GPIO6)

| Pin | Connector | Function |
|---|---|---|
| GPIO1, GPIO3, GPIO4, GPIO5 | U103..U106 | ACS724 line 1..4, via 5.1k/10k dividers |
| GPIO9 | J109 | "Collector on" indicator LED (330 Ω on board) |
| GPIO10 | J106 | Dust collector relay module (1 = IN, 2 = +5 V, 3 = GND) |
| GPIO23 | J107 | Latching external switch (to GND, `INPUT_PULLUP`, inverted): collector + gate `external_gate_num` |
| GPIO24 | J108 | Latching manual switch (to GND, `INPUT_PULLUP`, inverted) |

GPIO2/3/7/25/26 are strapping pins; GPIO3 only selects the SDIO sampling edge, so
line 2 can use it. The kit itself uses GPIO6 (battery sense), GPIO13/14 (USB),
GPIO27 (RGB LED) and GPIO28 (BOOT button).

![Hub schematic](media/hub-schematic.svg)

One 120 V AC line comes in on J101 (1 = hot, 2 = neutral). It powers the board, which
makes its own 5 V for the ESP32, the sensors and the relay module, and it supplies the
machines. The hot goes unfused to pin 1 of J110..J113, through each line's sensor, and
out on pin 2 to that machine. The machines' neutrals return on J102, where both pins
are neutral; join the earths off-board. F101
protects only the 5 V supply. The relay module's COM/NO contacts switch the
collector's hot wire off-board; neutral and earth go straight to the motor.

> **All machines on J110..J113 share this one line.** Feed it from a breaker of 15 A or
> less, whatever number of machines you connect. The sensors clip at about 15.6 A RMS.
> 240 V machines can't use these terminals; use a gate's own current sensor instead.

Building the hub board:

- Solder a bare 14 AWG copper wire along the hot bus on the copper side, from J101 to
  J110. The milled copper alone is estimated to reach about 95 °C at 15 A.
- Build up solder on the copper between each sensor and its terminal.
- Mill off all copper around the mains tracks, up to the floating barrier strips. An
  isolation cut alone leaves loose copper within a fraction of a millimetre of mains.
- Mill the four slots under U103..U106 (2 mm wide).
- The front copper layer holds only four GND links: fit them as wires, don't mill it.
- Use nylon screws and standoffs in the two right-hand mounting holes.
- The sensors give basic isolation only. Don't leave low-voltage wiring where it can be
  touched.

> **Disconnect mains before plugging USB into the hub.** The board carries live mains,
> and the kit ties its 5 V pin straight to USB VBUS. After the first flash, use OTA.
>
> **D101 (1N5819) is a safety measure in case both do get connected.** It lets the
> on-board supply power the kit but keeps USB power out of the 5 V rail, so a USB port
> never has to feed the sensors, relay module and C105. It does not stop the supply
> from feeding a USB port that is switched off. The striped end (cathode) goes to the
> ESP32 side.
>
> You can leave D101 out if you take extra care never to connect USB and mains
> together. Fit a **wire link** in its place, or the ESP32 gets no power from the
> board. With a link, USB also powers the whole 5 V rail, and some ports may cut out.

C105 (470 µF) and C106 (100 nF) sit at the supply's output. The IRM-10 datasheet does
not require them, but it specifies ripple with a capacitor across the output, and they
carry the ESP32's Wi-Fi bursts. It gives no maximum capacitive load, so don't go far
above 470 µF.

> **Use an external antenna on the hub.** The board's ground copper runs right under
> the end of the ESP32 kit where the onboard antenna sits, which can weaken ESP-NOW and
> Wi-Fi. Waveshare sells the external-antenna version of the kit as -U or -UM; the
> standard and -M versions list only the onboard antenna. If you use one of those,
> pull the GND pour back from under that end of the kit before making the board.

### Gate pinout (Seeed XIAO ESP32-C5)

| Pin | Connector | Function |
|---|---|---|
| GPIO10 (D10) | J202 | Servo PWM (LEDC, 50 Hz) — 1 = GND, 2 = +5 V, 3 = PWM |
| GPIO9 (D9) | J203-1 | "Opened" LED (330 Ω on board) |
| GPIO8 (D8) | J203-2 | "Closed" LED (330 Ω on board) |
| GPIO23 (D4) | J204 | Manual open push-button (momentary, to GND, `INPUT_PULLUP`, inverted) |
| GPIO1 (D0) | J206 | Optional SCT-013-030 current sensor (either way round) |

![Gate schematic](media/gate-schematic.svg)

The servo plugs into J202 (pin header). It runs directly from the 5 V input, and D201 keeps USB power off it.

### Gate current sensor (optional)

The SCT-013-030 puts out 1 V AC at 30 A (33.3 mV/A). R203/R204 and C203 bias it to
1.65 V so the ADC sees the whole wave; R205 limits the pin current when a motor's inrush
drives the clamp past 30 A, and C204 filters. Use the **-030** (voltage output) part:
the SCT-013-000 has a current output and needs a burden resistor this board doesn't have.

> **Clamp it around one hot conductor only.** Around a whole cable the currents cancel
> and it reads nothing. On a 240 V circuit either hot leg works. Turn the circuit off at
> the breaker before opening the box to reach the conductor.

To use it:

1. On that gate, set `ct_fitted: "true"`.
2. On the hub, set `ct_gate_num` to the gate's number, then flash both.
3. Watch the gate's "Machine Current" and set its `on_threshold` / `off_threshold`.

Leave `ct_fitted` at `"false"` on gates without a clamp: their ADC pin floats.

#### Adding another gate with a sensor

The hub config takes one sensor gate; each further one needs its own copy of the hub
blocks below, so that one gate going silent doesn't affect the others. Gates without a
sensor need nothing here.

The example adds gate 4. For another gate, change every `4` in the names and in `== 4`,
and don't reuse the gate already set in `ct_gate_num`.

1. On gate 4, set `ct_fitted: "true"`. Its `device_name` must match the `provider` name
   used below.
2. In `esp32-dust-hub.yaml`, add these entries to the lists that are already there (don't
   repeat the top-level keys):

   ```yaml
   globals:
     - id: last_ct4_rx_ms
       type: uint32_t
       restore_value: no
       initial_value: '0'

   sensor:
     - platform: packet_transport
       transport_id: valve_link
       provider: esp32-dust-gate4
       remote_id: heartbeat
       id: ct4_heartbeat_rx
       internal: true
       on_value:
         - lambda: 'id(last_ct4_rx_ms) = millis();'

   binary_sensor:
     - platform: packet_transport
       transport_id: valve_link
       provider: esp32-dust-gate4
       remote_id: ct_running
       id: ct4_running_rx
       internal: true
     - platform: template
       id: ct4_demand
       internal: true
       lambda: |-
         return id(ct4_running_rx).state &&
                (millis() - id(last_ct4_rx_ms)) < ${ct_link_timeout_ms};
   ```

3. In the hub's `line4_detect`, add the new gate to the lambda:

   ```yaml
   lambda: |-
     return id(line4_sensed).state || id(ct4_demand).state ||
            id(gate4_manual_open).get_state_default(false) ||
            (id(ct_demand).state && ${ct_gate_num} == 4);
   ```

4. Flash the hub and gate 4, then set that gate's thresholds as above.

### ACS724 input chain (per line)

See the hub schematic above. For line 1: VIOUT → R101 (5.1 kΩ) → node A → R102 (10 kΩ) →
GND; node A feeds the ESP32 ADC pin, with C101 (100 nF) from node A to GND. Lines 2..4
repeat it with R103..R108 and C102..C104. Sensor and ESP32 grounds must be common.

The divider **ratio** (0.66) is what matters: it fits the sensor's 5 V output into the
ADC's 3.3 V range. Don't leave it out — at high current the bare sensor output exceeds
what the ESP32 pin can take. The capacitor sits close to the ESP32 pin; it quiets ADC
sampling noise.

The ACS724-20AB puts out 100 mV/A around a 2.5 V idle midpoint at 5 V. After the divider
that is **66.2 mV/A around ~1.66 V**, and ±20 A spans about 0.3–3.0 V.
`calibrate_linear: 0.0662 -> 1.0` assumes this chip and divider.

> **Earlier hub boards** have plug-in ACS712 modules instead. With ACS712-30A modules set
> `0.0437 -> 1.0` on all four lines, or `0.033 -> 1.0` if the divider is 10 kΩ / 10 kΩ.
> ACS712-20A modules use the same `0.0662 -> 1.0` as this board.

> **Floating ADC pins read phantom amps.** That is noise RMS and is expected on
> the bench with no sensors attached; it disappears once the low-impedance ACS724
> outputs are connected. Do not wire the real collector to the relay until the
> sensors are in — phantom demand will run it.

### Moving from the hand-wired build

- The new hub is a different ESP32, so it has a **new MAC**. Update `dust_hub_mac`
  and reflash every gate that should follow it. The ESP-NOW protocol is unchanged, so
  a version 1 gate works with the new hub once it has the new MAC (and vice versa).
- Device names are the same in both versions, so new boards take over the existing
  Home Assistant entities. Don't keep an old and a new board with the same name on
  the network: OTA could reach the wrong one.
- Carry each gate's servo trim over from [`ver-1/`](ver-1/README.md).

## Setup

### 1. Secrets

Copy the sample and fill it in. ESPHome looks for `secrets.yaml` next to the config
files, so it belongs in `esphome/` (already git-ignored):

```bash
cp esphome/secrets.yaml-sample.txt esphome/secrets.yaml
```

| Key | Purpose |
|---|---|
| `wifi_ssid`, `wifi_password`, `wifi_domain` | Wi-Fi (monitoring/OTA only) |
| `wifi_fallback_password` | Fallback AP password |
| `api_key` | Shared HA API key across the fleet |
| `ota_password` | OTA password |
| `espnow_psk` | ESP-NOW XXTEA pre-shared key (same on all 5 nodes) |
| `dust_hub_mac` | Hub MAC, registered as an ESP-NOW peer by the gates — **uppercase hex** |
| `web_username`, `web_password` | Login for each node's web page |
| `wifi_bssid_2g` | Optional — pin nodes to one AP's 2.4 GHz radio |

The sample's dummy values are deliberately **format-valid** (password lengths,
32-byte base64 `api_key`, uppercase MACs) because CI validates against them —
keep the formats intact if you edit the sample.

### 2. Flash the hub first

```bash
esphome run esphome/esp32-dust-hub.yaml
```

Read the hub's MAC address out of its boot log and put it in `dust_hub_mac` before
flashing any gate — a gate with the wrong peer MAC will hear nothing.

> **Write the MAC in uppercase hex** — `AA:BB:CC:11:22:33`, not `aa:bb:cc:11:22:33`.
> Lowercase letters are not accepted for the ESP-NOW peer address, and the failure is
> silent at runtime: the gate boots and joins Wi-Fi normally but never receives a
> packet ("Hub Link OK" off, "Machine Running (remote)" unknown), which looks exactly
> like the 5 GHz band problem below. Digits and the `:` separators are unaffected.

### 3. Flash each gate

Copy the gate config once per gate and set the "Per gate" substitutions, for example
for gate 2 `device_name: esp32-dust-gate2`, `line_channel: line2_current`, and
`boot_close_delay: "1.5s"` if it shares a 5 V supply with gate 1. Keep the
`esp32-dust-gateN` names: the hub listens for them, and gate N must follow line N.

```bash
cp esphome/esp32-dust-gate.yaml esphome/esp32-dust-gate2.yaml
```

```bash
esphome run esphome/esp32-dust-gate2.yaml
```

### 4. Calibrate the servo endpoints (per rig)

Endpoints are mechanical and differ per valve. Uncomment the **Test Min Endpoint** /
**Test Max Endpoint** buttons in the gate's config (they write the raw
endpoints, ignoring `servo_direction`), then:

1. Raise `level_min` until the valve just seats closed without the servo buzzing.
2. Lower `level_max` until Test Max lands exactly on seated-open.
3. Set `servo_direction` to `-1.0` if the valve travels the wrong way.
4. Re-comment the buttons.

At 50 Hz: 5 % = 1000 µs, 7.5 % = 1500 µs, 10 % = 2000 µs. The four rigs calibrated so
far landed between `5.1%`..`5.4%` closed and `10.0%`..`10.7%` open. The defaults
(`5.4%` / `10.0%`) are the tightest of those, so an untrimmed gate stops short of its
seats rather than stalling against them.

### 5. Calibrate the current thresholds

Watch the throttled "Line N Current" sensors with the shop idle, then with the
smallest machine running, and set `on_threshold` / `off_threshold` between the two.
The 30 A parts have the highest noise floor in the family, so the idle reading will
not be zero.

## CI validation

Every push or PR touching `esphome/**` or `ver-1/esphome/**` runs `esphome config`
on all device configs (`.github/workflows/validate.yml`) inside the latest ESPHome
Docker image (unpinned) — full schema validation without the slow ESP-IDF compile.
The git-ignored `secrets.yaml` is stood in for by the sample file.

## Tuning

These are ranges to start from, not the exact shipped values; the YAML
`substitutions:` are the source of truth. Adjust them to your machines and collector.

Hub, in `esp32-dust-hub.yaml`:

| Substitution | Start with | Meaning |
|---|---|---|
| `sample_duration` | 100–250 ms | RMS window; must cover several AC cycles |
| `sense_interval` | 150–500 ms | How often each line is measured; must be longer than `sample_duration` |
| `on_threshold` / `off_threshold` | 1–2 A / 0.5–1 A | Machine ON/OFF hysteresis; calibrate per shop (setup step 5) |
| `current_off_delay` | 2–5 s | Rides through brief current dips |
| `collector_start_delay` | 50 ms–1 s | Short if the collector spins up slower than the gate opens; otherwise at least the gate travel time |
| `collector_runon` | 10–30 s | Run-on after the last machine stops (gate stays open until the relay drops); longer for long ducts |
| `collector_min_off` | 30–60 s | Minimum-off lockout, written as a plain number of seconds; follow the motor's starts-per-hour rating |
| `reconcile_interval` | 5–10 s | Full-state broadcast |
| `heartbeat_interval` | 1–3 s | Heartbeat publish |
| `ct_gate_num` | `0`–`4` | Gate with its own current sensor; `0` = none. For more than one, see [Adding another gate with a sensor](#adding-another-gate-with-a-sensor) |
| `ct_link_timeout_ms` | 10–30 s, in ms | Silence before a gate's machine counts as stopped and its manual button as released; allow several `ct_broadcast_interval`s |

Gate, in `esp32-dust-gate.yaml`:

| Substitution | Start with | Meaning |
|---|---|---|
| `line_channel` | `lineN_current` | Which hub line this gate follows |
| `failsafe_timeout_ms` | 10–30 s, in ms | Silence before the fail-safe close; allow several missed heartbeats |
| `boot_close_delay` | 0 s, or 1.5–3 s | Wait before the boot close; use the longer range on the second gate of a pair sharing a 5 V supply |
| `sweep_step` | 0.02–0.05 | Position change per servo tick; higher is faster (roughly 2 s down to under 1 s) |
| `servo_direction` | `1.0` | `-1.0` reverses travel |
| `ct_fitted` | `"false"` | `"true"` on a gate with a current sensor; the sensing settings mean the same as on the hub |
| `ct_broadcast_interval` | 1–5 s | How often the gate repeats its button and sensor states and heartbeat to the hub |
| `level_min` / `level_max` | 5–5.5 % / 10–11 % | Closed / open endpoints; trim per rig (setup step 4) |

## Home Assistant entities

**Hub** — Machine 1..4 Running · Manual Collection · External Collection ·
Dust Collector Running ·
Remote Collection (switch) · Line 1..4 Current (throttled) · WiFi Signal ·
Device Info · Reset Reason · Restart

**Each gate** — Ball Valve (cover, `damper`) · Machine Running (remote) ·
Manual Open · Machine Current and Machine Running (local sensor), with `ct_fitted` ·
Hub Link OK (diagnostic) · Uptime · WiFi Signal · Device Info · Reset Reason ·
Restart device

"Remote Collection" is a *request*, not the relay: switching it on during the lockout
queues the start and the switch shows ON immediately, while "Dust Collector Running"
reflects the actual relay.

## Wi-Fi, mesh and dual-band — the main operational hazard

ESP-NOW requires all five radios on the **same 2.4 GHz channel**. Every node is a
dual-band ESP32-C5, and a C5 node has gone deaf by associating to 5 GHz. The symptom
is total silence: "Machine Running (remote)" unknown, "Hub Link OK" disconnected, and
hub reboots do not help. If the hub itself lands on 5 GHz, all gates go silent at once.

Mitigations already in the configs:

- `band_mode: 2.4GHZ` on every node — a hard radio restriction. The option exists
  **only on the C5**; remove it if you build for another chip.
- `enable_rrm: false` / `enable_btm: false` — roaming assist invites AP and band hops
  on stationary nodes. Set explicitly on the gates; off by default on the hub.
- `power_save_mode: none` — modem sleep drops ESP-NOW packets.
- Optional `bssid:` pin, valid **only inside a `networks:` entry**, never at the
  `wifi:` top level. Take the BSSID from the 2.4 GHz radio listing; each band has its own.

Also pin the mesh's 2.4 GHz channel if the controller allows it. Note the
`reboot_timeout` side effect: during a long AP outage, gates reboot (and boot-close)
each time it expires, even though ESP-NOW itself would have kept working.

## Diagnostics

- **"Hub Link OK"** — ON means the heartbeat is flowing and the fail-safe is armed.
  OFF while "Machine Running (remote)" still has a state means the heartbeat is
  missing and reconciliation is disabled. Both dead means the radio path is broken:
  check band and channel first.
- **Logs tell the story.** Gates log open/close/reconcile/fail-safe decisions; the hub
  logs every collector decision, including
  `Collector start deferred: ... minimum-off lockout active`,
  `Starting dust collector`, and `Lockout expired but demand gone`.
  Add `logs: { packet_transport: VERBOSE }` to see every received item.
- **`[S]` lines in the log viewer are not firmware logs** — the dashboard/HA viewer
  interleaves API *state updates* with logs and no `logger:` setting removes them.
  This is why the fast `ct_clamp` sensors are `internal:` (full rate for detection)
  and HA sees throttled `copy` sensors instead.
- The `debug` component plus Reset Reason / Device Info text sensors are on every
  node — watch for brownout boot loops on the bench.

## ESPHome 2026.9.0 gotchas hit while building this

1. On a **consumer** `packet_transport`, `encryption` belongs under the provider
   entry. Top-level `encryption:` is for outgoing broadcasts and fails validation on
   a receive-only node ("No sensors or binary sensors to encrypt").
2. A `packet_transport` binary sensor with `name:` requires an explicit `internal:`.
3. `analog_threshold` takes `sensor_id:`, not `sensor:`.
4. `bssid` is only valid inside a `wifi: networks:` entry.
5. `band_mode` exists only on ESP32-C5 targets.
6. `publish_initial_state` was renamed `trigger_on_initial_state` (same codegen).
7. Fallback AP SSIDs are capped at 32 characters — `${device_name} Fallback` fits.
8. GPIO binary sensors do **not** fire automations for their boot state unless
   `trigger_on_initial_state: true` — required for the latching manual switch.
9. ESP-NOW peer MACs must be **uppercase hex**; a lowercase `dust_hub_mac` gives a
   node that runs normally but never receives anything.

## Deployment checklist

- [ ] Wire the machines through J110..J113; calibrate per-line thresholds against real draw.
- [ ] Put the new hub's MAC in `dust_hub_mac` and reflash the gates.
- [ ] Set each gate's servo trim.
- [ ] Set `wifi_bssid_2g` and uncomment the bssid pin if the mesh mis-channels.
- [ ] Pin the mesh 2.4 GHz channel; delete stale HA entities left by renames.
- [ ] Check that the gate is open before the collector reaches full speed; if not,
      raise `collector_start_delay`.
- [ ] Only then wire the physical collector to the relay.

## Safety

The hub board carries mains (AC input, fuse, power supply), the ACS724 sensors sit on
mains-voltage machine supply lines, and the relay switches a large induction motor. Do that wiring de-energized, to local code, and have it
inspected if you are not qualified. The minimum-off lockout exists to protect the
collector motor — do not shorten it without knowing what your motor tolerates.

## Credits

The resistor, capacitor, diode, SOIC-8 and screw-terminal 3D models in
`KiCAD/lib/dust-collection.3dshapes` are unmodified copies from the
[KiCad 3D model library](https://gitlab.com/kicad/libraries/kicad-packages3D), by the
KiCad community. The library is licensed under
[CC-BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode) with an
[exception for designs that use it](https://gitlab.com/kicad/libraries/kicad-packages3D/-/blob/master/LICENSE.md).
The two capacitor files carry their own notice instead: GPL v3 or later, with a similar
exception.

The ACS712 sensor model (`ACS712_Module.step`) is
[ACS 712](https://grabcad.com/library/acs-712-1) by Walter Wieden, from GrabCAD. The
licences above do not cover it.

The 950 terminals use Degson's DG950-9.5-02P model, which is not in this repository
because its redistribution terms are unclear. To see them in 3D, download the STEP file
from [Degson's product page](https://www.degson.com/content/details_552_878725.html) and
save it as `KiCAD/lib/dust-collection.3dshapes/Degson_DG950-9.5-02P.step`.
