# Real-World Demo Video: Technical & Production Shoot Plan

**Target project:** Pedal Science — Real-World Performance & Latency Proof (`vip`, Pi 5 / 1 GB + WM8960 + Pico 2 W + touchscreen + 3 footswitches)  
**Companion docs:** [outline.md](outline.md) · [../docs/claims.md](../docs/claims.md) · [../docs/message.md](../docs/message.md)

---

## 0. Locked Technical Decisions & Engineering Catches

These four hardware/software realities shape every tool and step below:

1. **32-Frame Period Target (`0.667 ms`/block at 48 kHz, 1500 blocks/s):**
   - Scene 5 aims to demonstrate sub-5 ms real-time switching on a **32-frame** buffer configuration (vs `vip`'s 64-frame baseline).
   - **Pre-shoot gate:** A 32-frame build on `vip` must pass a 10-minute RT soak test under full capture/streaming load (Qualification Test 1) before filming.
   - **Claims rule ([../docs/claims.md](../docs/claims.md)):** Before locking the final Scene 5 voiceover and on-screen latency numbers, update `claims.md` with the measured 32-frame `vip` soak and latency evidence.
2. **Permanent Press-on-Down for Rig Footswitches (FS2 & FS3):**
   - In `pedal.project/firmware/src/footswitch.c`, rig-switching footswitches (FS2 & FS3) fire on **press (down)** immediately after debounce rather than waiting for foot release, keeping release-vs-hold only on `BYPASS_SWITCH` (FS1).
   - The Pico timestamps the raw electrical contact edge (`raw_edge_us`) and flashes a discreet **Sync LED** GPIO within `<10 µs` of raw press.
3. **Two-Tier Audio & Telemetry Capture on 1 GB RAM (`vip`):**
   - `vip` runs `lock_memory: true` inside 1 GB RAM alongside Linux, `namchaind` (2 warm rigs locked), `pedald`, and `rigpa`. Buffering a 3-minute multi-block WAV take in RAM (~650 MB) would OOM-kill `namchaind`.
   - **Tier 1 (Continuous Ethernet Stream):** A preallocated ~17 MB lock-free ring in `namchaind` streams `capture.wav` (ADC), `playback.wav` (DAC), **every rendered node's block output**, per-period timings, and microsecond trace events asynchronously from housekeeping **core 0** over **Gigabit Ethernet** to the Mac (~4–5 MB/s at 32 frames, zero SD writes during the take).
   - **Tier 2 (RAM Switch-Window Snapshot):** `namchaind`'s writer thread also maintains a preallocated circular buffer (`±0.5 s`–`1.0 s`) in RAM around each switch (including both outgoing and incoming crossfade buses and fade alpha), writing `switch_NNN/` only *after* `engine.record stop` so no SD write touches a live switch.
4. **Sub-Millisecond Video ↔ Audio Sync Across Oscillators:**
   - At 240 fps (4.17 ms/frame), a warm switch spans 1–2 frames, and three independent clocks (WM8960 24 MHz, Behringer UMC1820, iPhone) drift 5–18 ms over 3 minutes.
   - **Head + Tail Hardware Slate:** Every take begins and ends with a simultaneous `POST /shoot/slate` (Pico Sync LED flash + `namchaind` `slate_mark`) and a sharp 4 kHz acoustic chirp recorded on all mics, cameras, and a wired UMC1820 loopback channel—solving offset and linear clock drift to `<0.2 ms`.

---

## 1. Equipment Breakdown

### A. Pedal & Compute
| Item | Role | Setup Notes |
|---|---|---|
| **Pedal (`vip`)** | Pi 5 (1 GB) + WM8960 + Pico 2 W + screen + 3 footswitches | Connected to Mac via **wired Gigabit Ethernet** (keeps Wi-Fi quiet and carries live stream off core 0). |
| **Mac** | Master Director (`take_director.py`), `stream_receiver.py`, UMC1820 recorder, `ljoss` screen capture, auto-QA (`verify_take.py`), instant preview (`render_preview.py`) | Desk/stand out of camera frame. |
| **Guitar + Amp / Powered Speaker** | Live instrument & acoustic playback | Clean power strip; verify zero ground-loop hum before rolling. |

### B. Audio Capture — Behringer UMC1820 (48 kHz / 24-bit, Single Hardware Clock)
All microphones, hardware loopbacks, and slate references share the UMC1820's single sample clock:

| UMC1820 Channel | Source / Mic | Placement & Role |
|---|---|---|
| **Ch 1** (+48V) | **Rode NT1a #1** | **Fretboard / String & Footswitch Click Mic** — Boom ~35 cm from 12th fret; cardioid rear null aimed directly at the amp speaker. Captures acoustic pick transient, Scene 6 fingerpicking intimacy, and mechanical footswitch click. |
| **Ch 2** | **Behringer B 906 #1** | **Amp Close Mic (Primary)** — Draped over amp grille, ~2–3 cm off cone (test flat vs presence switch in Test 4). Primary mic'd amp tone. |
| **Ch 3** (+48V) | **Rode NT1a #2** | **Room Mic** — On straight stand ~2.0 m back at ear height, aimed toward player + amp. Captures natural room sound, Scene 1 cable clicks, and real-world acoustic scale. |
| **Ch 4** | **Behringer B 906 #2** | **Amp Close Mic (Secondary / Edge)** — Optional second capsule position (cone edge / off-axis) for tonal blend or hot backup. |
| **Ch 5** (Line/Inst) | **Pedal Analogue Output Split** | Direct passive split from the pedal's output jack into UMC1820 Line In. Provides ground-truth electrical DAC output in the *exact* same clock domain as Mics 1–3 for validating air propagation delay vs `playback.wav`. |
| **Ch 6** (Line) | **Slate Reference Loopback** | Wired copy of the Mac's acoustic head/tail slate chirp for sample-accurate cross-correlation. |
| **Ch 7** | **Shure SM58** (or **Rode M1**) | Optional off-camera talkback / spoken take-notes mic between takes (excluded from final mix). |
| **Camera Mics (e, f)** | Built-in mics on **Camera 1** & **Camera 2** | Scratch audio strictly for automated cross-correlation alignment. |

### C. Video & Flicker-Free Lighting
| Item | Role | Critical Specs |
|---|---|---|
| **Camera 1 (iPhone — Hero / High-FPS)** | Scene 2 touchscreen macro; Scene 4–5 foot stomp & pedal close-up | **Blackmagic Camera** iOS app (locks ISO, WB, shutter, FPS; supports HTTP trigger). **1080p @ 240 fps** (`1/480 s` 180° shutter) or **4K @ 120 fps** (`1/240 s`). |
| **Camera 2 (Wide / Medium-Wide)** | Player + guitar + pedal + amp (Scenes 1, 3, 4, 6) | Second iPhone, iPad, or mirrorless at **4K @ 30 or 60 fps** (exact integer divisor of Cam 1's 120/240 fps). Locked exposure & WB. |
| **Screen Captures** | Scene 3 (`ljoss` + `rigpa` + CPU load) | `ljoss` captured natively on Mac/iPad; live CPU/load overlay driven directly from `namchaind`'s `periods.tsv`/`trace.jsonl` telemetry. |
| **Flicker-Free Lighting** | Prevents shutter banding at `1/480 s` | **DC/battery constant-current LEDs** or natural daylight only (no AC-dimmed household bulbs). Verified via Test 2. |
| **Floor Tape & Mounts** | Repeatable framing across takes | Low floor tripod/clamp for Cam 1 (~50–70 cm away); tall tripod for Cam 2; gaffer tape marks around pedal, amp, seat/feet, and tripod legs. |

### D. Hands-Free Control, Cueing & Optical Sync Hardware
| Item | Role | Why |
|---|---|---|
| **Off-Camera 2-Button USB/BT Control Pedal** | Start/Stop Take, Preview, Abort, Mark Hero | Placed under left foot (out of Cam 1 frame). Completely immune to amp volume; hands never leave guitar. |
| **Single IEM (in off-camera ear)** | Spoken countdowns, scene prompts, Pass/Fail QA readout | **Zero cue bleed** into the two Rode NT1a condensers. Routed strictly to private monitor bus—never room speakers. |
| **iPad / Monitor Prompter** (behind Cam 2) | Giant live timer, current scene action, switch counter, and auto-playing slow-mo preview | Instant visual check of framing, overlay timing, and PASS/FAIL without touching the Mac. |
| **Pico Sync LED** (3 mm LED + 330 Ω on 2-pin flying lead) | Sub-millisecond optical ↔ electrical anchor | Taped discreetly beside the footswitch bezel; fires for 20 ms on Head/Tail Slate and within `<10 µs` of raw footswitch press. |

---

## 2. Studio Floorplan & Placement

```text
                      [ Visual Prompter / iPad ]
                      [    (behind Cam 2)      ]
                                  |
                         [ Camera 2: Wide ]
                       (Player + Pedal + Amp)
                         4K 60fps, ~2.5m back

   [ Mic 3: NT1a #2 ]                             [ Flicker-free Key Light ]
   (Room, ~2.0m back)                                (45 deg off-axis, softbox,
                                                      angled off screen glass)

             [ Mic 1: NT1a #1 ]
             (Fretboard, ~35cm off
              12th fret; null -> amp)
                       |
                    ( YOU ) <--- Single IEM in off-camera ear
                 (Guitar in lap / standing)
                   /        \
      [ Off-cam BT   ]    [ PEDAL SCIENCE (vip) ] ----Ethernet----> [ MAC + UMC1820 ]
      [ Control Pedal]      (on floor, angled)                        (out of frame)
       (left foot,             ^         \
        out of Cam 1)          |          \ TRS out (+ Ch 5 passive split)
                               |           v
                      [ Camera 1: iPhone ]   [ Powered Speaker / Guitar Amp ]
                      (low tripod ~60cm,           ^
                       35 deg angle: sees foot     |
                       + footswitch + screen   [ Mic 2: B 906 #1 (+ #2) ]
                       + Pico Sync LED)        (draped 2-3cm off grille)
```

**Placement rules:**
- **Camera 1:** Frame **(1)** the mechanical footswitch plunger, **(2)** the `rigpa` touchscreen, and **(3)** the Pico Sync LED in one sharp macro/medium-close shot. Angle key light to eliminate screen glare and balance screen backlight against room exposure at `1/480 s`.
- **Camera 2:** Keeps guitar hands, stomp foot, pedal, and amp simultaneously visible for Scenes 1 & 4 (*"nothing hidden"*).
- **Cable hygiene:** Keep `vip`'s Gigabit Ethernet cable routed cleanly behind the pedal, away from the guitar input cable and power bricks.

---

## 3. Recording Strategy

1. **Continuous Single-Take Master Performance (Scenes 2, 3, 4, 5, and Scene 6 musical outro):**
   - One unbroken multi-source take: UMC1820 (7 tracks), `namchaind` TCP stream (`capture.wav`, `playback.wav`, every node WAV, `periods.tsv`, `trace.jsonl`), Cam 1 (240 fps), Cam 2 (60 fps), and `ljoss` capture.
   - **Scene 4 (real-time wide stomp) and Scene 5 (slow-mo micro-inspection) come from the exact same physical stomp and unbroken audio recording.**
2. **Focused Scene 4–5 Rapid Stomp Mode (`--scene 4-5`):**
   - Short 25-second takes to iterate rapidly on riff sustain, stomp timing, and Cam 1 foot framing until multiple crisp switches are banked.
3. **Dedicated B-Roll & Insert Pass (separate from playing takes):**
   - **Scene 1 inserts:** Macro shots of enclosure, Neutrik jacks, cable clicks, and raw amp chord.
   - **Scene 6 inserts:** Internal build (Pi 5, screen, DAC/ADC, guitar buffer op-amp, bench waveform/noise test rig) and `pedal.science` end card.

---

## 4. Pre-Shoot Qualification Tests (Run Before Filming Day)

1. **Test 1 — 32-Frame RT Soak Under Full Shoot Load (10 minutes):**
   - Configure `vip` at `period_size: 32` (`0.667 ms` deadline), warm switching active with the exact heavy Scene 3/4/5 rigs, `rigpa` active on screen, `ljoss` connected, and `namchaind` streaming all node taps over Gigabit Ethernet to `stream_receiver.py`.
   - Trigger 20+ warm switches mid-audio.
   - **Pass bar:** `0` ALSA xruns, `0` dropped/inserted periods, `0` recorder ring overflows, `0` guard trips, `0` warm holds, `worst_percent < 90%`, `MemAvailable > 150 MB`.
2. **Test 2 — 240 fps Flicker & Touchscreen Exposure Test (30 seconds):**
   - Record 10 s on Cam 1 at 240 fps (`1/480 s` shutter) with a moving foot over the lit `rigpa` screen.
   - **Pass bar:** Zero rolling banding, crisp plunger/foot edges, fully legible `rigpa` screen without clipping.
3. **Test 3 — Sub-Millisecond Sync Calibration (60 seconds):**
   - Run a dummy take with Head Slate, 3 footswitch stomps, and Tail Slate; run `verify_take.py` and `render_preview.py`.
   - **Pass bar:** All UMC1820 tracks, Cam 1, Cam 2, and `namchaind` align with residual drift `<0.5 ms`; Pico Sync LED edge matches `trigger_pico_raw` within `±1` 240 fps frame (`±2.1 ms`); UMC1820 Ch 5 jack split matches `playback.wav` + DAC/queue latency, and B 906 Ch 2 matches Ch 5 + acoustic air delay (`distance / 343 m/s`) to `<0.5 ms`.
4. **Test 4 — UMC1820 Gain Staging & B 906 Voicing Check:**
   - Play hardest palm-muted high-gain chug and softest fingerpicked notes. Set UMC1820 Ch 1–5 gains so max peaks sit at **−10 to −6 dBFS** (never above −3 dBFS). Lock B 906 tone switch position (flat vs presence) and verify WM8960 ADC headroom in `capture.wav`.
5. **Test 5 — IEM Cue Isolation & Hands-Free Dry Run:**
   - Run full spoken countdown with room silent; inspect NT1a #1 and NT1a #2 at +20 dB monitoring gain for **zero audible cue bleed**. Verify Start/Stop/Preview/Hero footpedal controls end-to-end without touching the Mac.

---

## 5. Required Code Changes (Repo by Repo, Dependency Order)

### Phase A — `namchain` (Per-Node Taps, Microsecond Tracing, Streaming & RAM Windows)
- `rt::Crossfade::progress()`: read-only RT-safe fade progress accessor.
- `graph::RenderPlan::execute(..., TapSink* taps = nullptr)`: zero-alloc caller-owned scratchpad capturing every node's mono output buffer + `CLOCK_MONOTONIC_RAW` start/end timestamps per period.
- `daemon::Recorder`:
  - `RecorderOptions`: `tap_nodes`, `trace`, `switch_window_ram` (pre/post seconds), `stream_host`/`stream_port`, `writer_cpu` (pinned to core 0 on Linux).
  - Binary TCP stream protocol (`NCRS` framed packets: `META_JSON`, `PERIOD`, `TRACE_EVENT`, `END_JSON`) sent from the non-RT writer thread on core 0.
  - Three lock-free SPSC trace rings (`render`, `warm`, `control`) emitting `trace.jsonl` / `TRACE_EVENT`s (`trigger_rx`, `warm_release_req`, `warm_released`, `warm_claimed`, `fade_complete`, `slate_mark`).
  - Writer-thread RAM switch-window capture: keeps a rolling pre-window in RAM and flushes `switch_NNN/` (`capture.wav`, `playback.wav`, `outgoing.wav`, `incoming.wav`, per-node WAVs, `periods.tsv`) only after `stop()`.
- `Daemon` & RPC (`engine.record`, `rig.switch`):
  - `engine.record start` accepts `tap_nodes`, `trace`, `switch_window_ram`, `switch_window_pre_s`, `switch_window_post_s`, `stream_to` (`host:port`).
  - `engine.record mark` logs `slate_mark` at the current `CLOCK_MONOTONIC_RAW` timestamp and block sequence.
  - `rig.switch` accepts optional `trigger_ns` and `trigger_source`.

### Phase B — `pedal.project` (Pico Firmware + `pedald`)
- `firmware/src/footswitch.c` & `protocol.c`:
  - FS2 & FS3 fire `PROTO_EV_CC` (`127`) immediately on **press (down)** after debounce; `BYPASS_SWITCH` (FS1) keeps release-vs-hold.
  - Timestamp `raw_edge_us` prior to debounce; pulse `SYNC_LED_PIN` immediately on raw switch press (40 ms) and on `PROTO_CMD_SLATE_PULSE` (20 ms).
- `pedald` (`daemon.py`, `engine.py`, `httpd.py`):
  - Enable `TCP_NODELAY` on `EngineClient._sock` and capture `CLOCK_MONOTONIC_RAW` `trigger_ns` on UART frame arrival; pass directly in `rig.switch`.
  - Add `POST /shoot/slate` triggering `PROTO_CMD_SLATE_PULSE` on Pico and `engine.record {"action": "mark", ...}` on `namchaind` together.

### Phase C — `comms/video/shoot/` (Automation, QA & Slow-Mo Overlay Renderer)
- `stream_receiver.py`: Receives `NCRS` TCP stream from `vip` and writes `capture.wav`, `playback.wav`, `blocks/*.wav`, `periods.csv`, `trace.jsonl`.
- `take_director.py`: Hands-free state machine driven by the off-camera control footpedal; arms UMC1820 multi-track capture, `namchaind` stream, Blackmagic Camera HTTP triggers, IEM spoken cues, Head/Tail Slates, and iPad web prompter; automatically invokes QA + preview on cut.
- `verify_take.py`: 10-second automated pass/fail verifier (Section 7).
- `render_preview.py`: Renders the 720p slow-mo verification clip (and re-renders at 4K ProRes for the final Scene 5 edit) with Cam 1 slowed 10×–20×, synced 32-frame buffer blocks, multi-stage node waveforms, and live millisecond counter anchored to `pico_raw` → `fade_complete` → `alsa_playback_written` → DAC jack output.

---

## 6. Per-Take Folder Structure & Clock Alignment

```text
~/pedal-shoot/takes/take-004/
├── take.json                     # Commits (namchain, pedald, rigpa, pico), rigs, QA result, sync drift fit
├── pedal/
│   ├── capture.wav               # Exact ADC guitar input (48 kHz, continuous)
│   ├── playback.wav              # Exact DAC output buffer sent to WM8960 (continuous)
│   ├── blocks/                   # Per-chain, per-node continuous F32 WAVs via Ethernet stream
│   ├── switch_windows/           # RAM-preserved switch_NNN/ snapshots (outgoing, incoming, fade)
│   ├── periods.csv               # Per-period timestamps, render_us, queue depth, fade alpha, xruns
│   ├── trace.jsonl               # Microsecond operation log (pico_raw -> uart -> handover -> fade -> dac)
│   ├── rigs/                     # Exact rig JSONs & model/IR credits
│   └── status_before_after.json
├── mics/
│   ├── ch1_fretboard_nt1a.wav    # 48 kHz / 24-bit (single UMC1820 clock)
│   ├── ch2_amp_b906_1.wav
│   ├── ch3_room_nt1a.wav
│   ├── ch4_amp_b906_2.wav
│   ├── ch5_pedal_jack_split.wav  # Direct hardware output loopback
│   ├── ch6_slate_ref.wav
│   └── ch7_talkback.wav
├── video/
│   ├── cam1_240fps.mov
│   ├── cam2_wide_60fps.mov
│   └── ljoss_screen.mp4
└── qa/
    ├── verify_report.json
    ├── switch_01_preview.mp4
    └── contact_sheet.png
```

**Master timeline alignment (`verify_take.py`):**
- Reference clock: `pedal/capture.wav` sample index (WM8960 24 MHz oscillator).
- Cross-correlates Head Slate and Tail Slate 4 kHz chirps across UMC1820 Ch 6 (and Ch 1–3), Cam 1 scratch mic, and Cam 2 scratch mic against `namchaind`'s `slate_mark` timestamps—solving offset + linear sample-rate drift (`ppm`) to `<0.1 ms`.
- Detects the Pico Sync LED flash frames in `cam1_240fps.mov` at Head Slate, every switch stomp, and Tail Slate, cross-checked against acoustic footswitch click in Ch 1 (`NT1a`) + Cam 1 audio.

---

## 7. Hands-Free Take Lifecycle, Cues & Automated Verification

### Control Footpedal Mapping (Off-Camera 2-Button)
- **Left Tap:** `START TAKE` (idle) / `STOP TAKE` (recording)
- **Right Tap:** `REPLAY LAST SWITCH PREVIEW` (idle) / `ABORT & DISCARD TAKE` (recording)
- **Right Hold (2 s):** `MARK LAST TAKE AS HERO` (flags `take.json`)

### Master Take Cue Script (IEM Audio + iPad Visual Prompter)
| Time | IEM Spoken Cue | Prompter Display | Action |
|---|---|---|---|
| `T−5 s` | *"Pre-flight green. Pedal warm, UMC1820 live, cameras rolling."* | **GREEN — ARMED** | Hands on guitar, check tuning. |
| `T−3 s` | *"3… 2… 1… [Head Slate flash + chirp — hold still]"* | **SLATE — HOLD** | Stay still 1 s for clean slate. |
| `T+0:00` | *"Go. Scene 1: clean baseline chord."* | **SCENE 1 — Clean chord** | Strum clean chord, let ring. |
| `T+0:15` | *"Scene 2: touch rig, dynamic riff—soft to hard."* | **SCENE 2 — Dynamic riff** | Pick rig, dynamic edge-of-breakup riff. |
| `T+0:35` | *"Scene 3: heavy stack—ringing chords into lead."* | **SCENE 3 — Heavy DSP** | Heavy stacked NAM + IR playing. |
| `T+1:05` | *"Scenes 4 and 5: stomps. Sustain across each switch. First stomp in 3… 2… 1…"* | **SCENES 4/5 — STOMP 1..4** | Stomp back & forth mid-ringing note, 4+ times (~2–3 s apart). |
| `T+1:35` | *"Scene 6: fingerpicked outro, let final chord fade."* | **SCENE 6 — Outro** | Fingerpick edge-of-breakup outro to silence. |
| `T+2:00` | *"Hold for tail slate… [Tail Slate flash + chirp]… Cut!"* | **VERIFYING TAKE…** | Wait ~10 s for spoken verdict + preview. |

### Automated 10-Second QA Gate (`verify_take.py`)
1. **Completeness:** Every WAV, block track, trace, period log, and video clip exists, is non-empty, and matches expected take duration within `0.5 s`.
2. **Engine Health:** `xruns == 0`, `overflows == 0`, `dropped == 0`, `inserted == 0`, `guard_trips == 0`, `warm_holds == 0`, `worst_percent < 100%`.
3. **Signal & Headroom:** No dead mic/ADC/DAC track (`RMS > −65 dBFS`) and zero clipping (`peak < −0.1 dBFS`) on UMC1820 Ch 1–5, `capture.wav`, and `playback.wav`.
4. **Switch & Trace Integrity:** Every stomp recorded `switched == "warm"`, complete `trigger_rx` → `warm_claimed` → `fade_complete` trace events, matching `switch_windows/` snapshots, and active guitar signal (`RMS > −45 dBFS`) across the switch boundary.
5. **Sync Lock:** Head & tail chirps + Pico Sync LED detected on all devices with residual linear drift `<0.5 ms`.
6. **Visual Check:** Auto-generates `contact_sheet.png` at every stomp frame + `switch_01_preview.mp4` slow-mo overlay on the prompter iPad, and speaks exact PASS or actionable FAIL diagnostics into your IEM.

---

## 8. Implementation Order

1. **Phase A (`namchain`):** Implement `TapSink`, `Recorder` tracing/streaming/RAM switch-window capture, and RPC extensions; run unit tests + RT checks + commit.
2. **Phase B (`pedal.project`):** Update Pico firmware (`footswitch.c`, Sync LED, `raw_edge_us`) and `pedald` (`CLOCK_MONOTONIC_RAW`, `TCP_NODELAY`, `POST /shoot/slate`); qualify 32-frame soak on `vip`.
3. **Phase C (`comms/video/shoot/`):** Build `stream_receiver.py`, `take_director.py`, `verify_take.py`, and `render_preview.py`.
4. **Phase D (Dress Rehearsal):** Run Tests 1–5 in the studio room, lock gaffer tape positions, bank one full PASS take.
5. **Phase E (Shoot Day):** Shoot B-roll inserts + continuous master takes & focused Scene 4–5 stomp takes until 2+ HERO takes are archived.
