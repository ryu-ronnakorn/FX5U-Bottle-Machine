# FX5U Bottle Injection Machine – PLC + HMI

> Control program for a bottle injection-moulding machine with a quality-sorting conveyor, written in ladder logic for a **Mitsubishi MELSEC iQ-F FX5U** PLC, with a multi-page **GOT HMI** for operation, alarms, production statistics and lot history.

![Status](https://img.shields.io/badge/status-completed%20(simulation)-brightgreen)
![PLC](https://img.shields.io/badge/PLC-Mitsubishi%20FX5U-red)
![Tools](https://img.shields.io/badge/tools-GX%20Works3%20%7C%20GT%20Designer3-blue)

## 📌 Overview

The machine makes one bottle per cycle:

**heat → close mould → inject → cool → open mould → eject → inspect → (reject if bad) → count**

It works in **lots of 10 good bottles**. The program handles safety interlocks, step timeouts, alarms, good/NG counting, NG percentage and lot history. Every sensor and button also exists as an HMI button, so the whole machine can be run and tested from the touch screen in simulation.

## 🎯 What the program does

- **Safe start**: the machine starts only when the E-Stop is healthy, the safety door is closed and no alarm is latched. If Start is pressed when the machine is not ready, it simply does not start (flag M52) and no alarm is raised
- **Run-time guarding**: opening the E-Stop (M60) or the door (M61) while running stops the machine immediately with an alarm
- **Sequential step control** (M10–M18) for the full injection cycle, with timers for inject (3 s) and cooling (5 s). Sensor steps advance on the **rising edge** of the sensor
- **Watchdog timer on every waiting step**: heat-up 20 s, mould close 10 s, mould open 10 s, bottle release 3 s, reach inspection 15 s, reject confirm 3 s. Each one has its own alarm (M62–M67)
- **Quality sorting**: 0.3 s settle at inspection, then good or NG. An NG bottle is pushed off by Y10 (after 1 s, for 0.5 s) and is **counted only after the reject-confirm sensor** (X13) sees it
- **Lot control**: after 10 good bottles the lot lamp turns on, the lot is logged, and after 3 s the next lot starts automatically
- **Graceful STOP**: STOP is latched (M54). If the machine is mid-cycle (inject → cool → open → eject → inspect → reject), it finishes that bottle and stops at the end of the cycle. While heating up or closing the mould it stops at once
- **Production statistics**: total good, total NG, number of lots, number of alarms, and NG % = NG × 100 ÷ (good + NG) (integer). Totals stop counting at 30,000 (flag M56)
- **Simulated heater**: D10 ramps up 1 unit every 0.1 s while running (max 80) and down when stopped. The first cycle starts at ≥ 60 (or X3/M103)
- **Clear data**: hold CLEAR DATA for 2 s while the machine is stopped. This clears D200–D204 and the lot counters

## ⚙️ Process Flow

```mermaid
flowchart TD
    A([Stopped]) --> B[Start]
    B --> C{E-Stop OK, door closed<br/>and no alarm?}
    C -- no --> A
    C -- yes --> D[Run M0: heater Y0 + conveyor Y7<br/>wait temperature ≥ 60 · max 20 s]
    D --> M10[M10 Close mould · Y1]
    M10 -->|mould closed X4 · max 10 s| M11[M11 Inject · Y2 · 3 s]
    M11 --> M12[M12 Cool · Y3 · 5 s]
    M12 --> M13[M13 Open mould · Y4]
    M13 -->|fully open X5 · max 10 s| M14[M14 Eject · Y5]
    M14 -->|bottle released X6 · max 3 s| M15[M15 To inspection]
    M15 -->|at inspection X7 · max 15 s| M18[M18 Settle 0.3 s]
    M18 --> Q{Good bottle?<br/>X10}
    Q -- good --> G[Good +1 · C0, D200]
    Q -- bad --> R[M16 Reject pusher Y10<br/>after 1 s, for 0.5 s]
    R -->|reject confirmed X13 · max 3 s| NG[NG +1 · C1, D201]
    G --> M17[M17 End of cycle]
    NG --> M17
    M17 --> S{STOP<br/>requested?}
    S -- yes --> A
    S -- no --> E{10 good<br/>in lot?}
    E -- no --> M10
    E -- yes --> L[Lot lamp Y11 · lot +1 · log row<br/>wait 3 s, reset lot counters]
    L --> M10
    D -. step timeout /<br/>E-Stop / door open .-> AL[ALARM M1 · lamp Y6<br/>machine stops at once]
    AL --> RS[Fix cause → Reset<br/>only when E-Stop OK and door closed] --> A
```

### Detailed flowchart (Thai, 7 pages, ISO 5807 symbols)

📄 **[Open the full flowchart →](docs/FLOWCHART.md)**

| Page | Content |
|---|---|
| 0 | Symbol legend |
| 1 | Overview and start-up: ready check, heat-up, main loop, lot completion |
| 2 | Injection cycle M10–M15 with step timeouts |
| 3 | Inspection and reject sorting M18 / M16 / M17 |
| 4 | Alarm detection and Reset |
| 5 | Graceful STOP |
| 6 | Clear data |
| 7 | Background tasks: statistics, simulated temperature, event counters |

<a href="docs/FLOWCHART.md"><img src="assets/flowchart/01-main.png" alt="Flowchart page 1" width="320"></a>

## 🔌 I/O List

| Input | Function | | Output | Function |
|---|---|---|---|---|
| X0 | Start | | Y0 | Heater |
| X1 | E-Stop healthy | | Y1 | Mould clamp (close) |
| X2 | Safety door closed | | Y2 | Inject |
| X3 | Temperature reached | | Y3 | Cooling |
| X4 | Mould fully closed | | Y4 | Mould open |
| X5 | Mould fully open | | Y5 | Ejector |
| X6 | Bottle released | | Y6 | Alarm lamp |
| X7 | Bottle at inspection | | Y7 | Conveyor motor |
| X10 | Bottle good | | Y10 | Reject pusher |
| X11 | Reset | | Y11 | Lot-complete lamp |
| X12 | Stop | | | |
| X13 | Reject confirmed | | | |

Each input X is OR-ed with an HMI bit (M100–M112) into a combined signal (M40–M53), so the HMI can stand in for real sensors.

### Alarms

| Alarm bit | Cause |
|---|---|
| M60 | E-Stop opened while running |
| M61 | Safety door opened while running |
| M62 | Bottle not released within 3 s (T10) |
| M63 | Mould not closed within 10 s (T11) |
| M64 | Mould not open within 10 s (T12) |
| M65 | Bottle not at inspection within 15 s (T13) |
| M66 | Temperature not reached within 20 s (T14) |
| M67 | Reject not confirmed within 3 s (T16) |

### Key data registers

| Register | Meaning |
|---|---|
| D0 / D1 | Good / NG in current lot (copies of C0 / C1) |
| D10 | Simulated temperature |
| D200 / D201 | Total good / total NG |
| D202 | Lots completed |
| D203 | Alarm count |
| D204 | NG % |

Full device list, step table and line-by-line ladder explanation: [`docs/`](docs/) (Thai, Excel)

## 🖥️ HMI

GT Designer3 project: [`hmi/BottleMachine_HMI_machine.GTX`](hmi/)
- **Page 1 – Operation:** Start / Stop / Reset, simulated sensor buttons, step lamps, output lamps, inject and cooling timers, good / NG counters, temperature, alarm lamp
- **Page 2 – Production data:** totals, lots, alarm count, NG %, lot history table, CLEAR DATA

Screenshots from the GT Designer3 simulator running with GX Works3:

| | |
|---|---|
| ![HMI idle](assets/hmi/hmi-idle.png) | ![HMI running](assets/hmi/hmi-running.png) |
| *Idle: all outputs off, counters at 0* | *Running: hopper feeding (green), conveyor Y7 on, RUN lamp lit* |
| ![HMI mould open](assets/hmi/hmi-mould-open.png) | ![HMI alarm](assets/hmi/hmi-alarm.png) |
| *Mould open (Y4) and conveyor (Y7) active* | *Alarm state: ALM lamp lit, machine stopped* |

### Ladder monitor

![GX Works3 ladder monitor](assets/hmi/ladder-monitor.png)
*GX Works3 monitor mode during simulation: start/run latch (M0), lot-complete set/reset (M1, C0, C1), and step start (M10, M20).*

## 📁 Repository

| Path | Content |
|---|---|
| `plc/BottleMachine.gx3` | GX Works3 project (FX5U) |
| `hmi/BottleMachine_HMI_machine.GTX` | GT Designer3 HMI project |
| `ladder/BottleMachine_ladder_v7.txt` | Ladder as instruction list (249 instructions) — readable without GX Works3 |
| `ladder/BottleMachine_ladder_v7_import.csv` | Same program in GX Works3 import format |
| `docs/*.xlsx` | Device list, process steps + special conditions, ladder explanation |
| `docs/FLOWCHART.md` | Thai flowchart, 7 pages + legend (sources in `docs/flowchart/`, images in `assets/flowchart/`) |

## 🔄 Development History

The ladder went through 7 versions over 3–6 Oct 2026 (174 instructions in v6 → 249 in v7). I made a backup before each major change:

| Milestone (in order) | Change |
|---|---|
| HMI page 2 | Production data page added |
| Auto lot | Next lot starts automatically after 10 good bottles |
| Clear fix / clear lock | Clear-data fixed and locked to "machine stopped" |
| Log clear | Lot-history table cleared together with data |
| v7 | Step-timeout alarms, reject-confirm sensor, NG %, overflow guards |

<!-- TODO: correct the descriptions if needed -->

## 🧪 Testing

Tested in **GX Works3 simulation together with the GT Designer3 HMI simulator**, using the HMI buttons as sensors.

| Scenario | Expected | Result |
|---|---|---|
| Start with door open | Machine does not start, no alarm | _TODO_ |
| Normal cycle, all good | 10 good → lot lamp → 3 s → new lot | _TODO_ |
| Bad bottle + reject confirmed | Pusher 0.5 s, NG +1, NG % updates | _TODO_ |
| Bad bottle, no reject confirm | Alarm M67 after 3 s | _TODO_ |
| Mould does not close in 10 s | Alarm M63, machine stops | _TODO_ |
| E-Stop during injection | Immediate stop, alarm M60 | _TODO_ |
| STOP during cooling | Bottle cycle finishes, then the machine stops | _TODO_ |
| Reset while door still open | Alarm stays | _TODO_ |
| Clear data: tap / hold 2 s while stopped / while running | No effect / cleared / no effect | _TODO_ |

## ⚠️ Limitations

- Simulation only, not yet run on a physical machine or real sensors
- Temperature is simulated with a counter (D10), not a real thermocouple / analog input
- Sensor steps use rising edges. On a real machine, a sensor that is already ON when its step starts (e.g. mould already closed at Start) would not advance the step and would end in a timeout alarm
- M52 (start while not ready) and M56 (totals at limit) are set but not used anywhere else in the ladder. If the HMI doesn't display them either, they can be removed

## 🔮 Future Improvements

- Real temperature loop: thermocouple module + PID (FX5U `PID` instruction)
- Recipe page (inject / cool times per bottle type)
- Data to SCADA / MES over Ethernet (SLMP / MQTT), which also feeds my [AI Root Cause Advisor](https://github.com/ryu-ronnakorn/AI-Root-Cause-Advisor) concept

## 👨‍💻 My Contribution

<!-- TODO: edit to match exactly what you did, and mention any AI assistance or teammates -->
- Designed the machine sequence, I/O map and alarm strategy
- Wrote the ladder program in GX Works3 and built the 2-page HMI in GT Designer3
- Tested every scenario in simulation and iterated through 7 versions
- Documented the device list, process steps and ladder explanation

## 📄 Project Status

`Completed (simulation)`

## 📜 License

[MIT](LICENSE)
