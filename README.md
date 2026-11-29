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

- Safe start: runs only when the **E-Stop is healthy** and the **safety door is closed**. Both are monitored every scan
- **Sequential step control** (M10–M18) for the full injection cycle, with timers for inject (3 s) and cooling (5 s)
- **Watchdog timers on every step**. If the mould doesn't close, open, release or reach inspection in time, the machine raises a specific alarm and stops
- **Quality sorting**: bad bottles are pushed off by a reject actuator (Y10), and the reject is confirmed by a sensor
- **Lot control**: a lamp turns on after 10 good bottles, the lot is logged, and the next lot starts automatically
- **Production statistics**: total good, total NG, number of lots, number of alarms, and NG % = NG × 100 ÷ (good + NG), with overflow protection
- **Simulated heater**: D10 ramps up 1 unit every 0.1 s while running (max 80); the cycle starts at ≥ 60
- STOP, Reset and Clear-Data rules (data can only be cleared while stopped and not mid-injection)

## ⚙️ Process Flow

```mermaid
flowchart TD
    A([Stopped]) --> B[Start]
    B --> C{E-Stop OK<br/>and door closed?}
    C -- no --> AL
    C -- yes --> D[Run: heater Y0 + conveyor Y7<br/>wait temperature ≥ 60]
    D --> M10[M10 Close mould · Y1]
    M10 -->|mould closed X4| M11[M11 Inject · Y2 · 3 s]
    M11 --> M12[M12 Cool · Y3 · 5 s]
    M12 --> M13[M13 Open mould · Y4]
    M13 -->|fully open X5| M14[M14 Eject · Y5]
    M14 -->|bottle released X6| M15[M15 To inspection]
    M15 -->|at inspection X7| Q{Good bottle?<br/>X10}
    Q -- good --> G[Good +1 · C0, D200]
    Q -- bad --> R[M16 Reject pusher Y10 0.5 s<br/>NG +1 · C1, D201]
    G --> E{10 good<br/>in lot?}
    R --> E
    E -- no --> M10
    E -- yes --> L[Lot lamp Y11 · lot +1 · log row<br/>wait 3 s, reset lot counters]
    L --> M10
    D -. any step too slow /<br/>E-Stop / door open .-> AL[ALARM M1 · lamp Y6<br/>machine stops]
    AL --> RS[Fix cause → Reset] --> A
```

Detailed flowchart (Thai, v6):

![Flowchart](assets/flowchart_v6.png)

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

<!-- TODO: add screenshots of HMI page 1 and 2 to assets/ and show them here -->

## 📁 Repository

| Path | Content |
|---|---|
| `plc/BottleMachine.gx3` | GX Works3 project (FX5U) |
| `hmi/BottleMachine_HMI_machine.GTX` | GT Designer3 HMI project |
| `ladder/BottleMachine_ladder_v7.txt` | Ladder as instruction list (249 instructions) — readable without GX Works3 |
| `ladder/BottleMachine_ladder_v7_import.csv` | Same program in GX Works3 import format |
| `docs/*.xlsx` | Device list, process steps + special conditions, ladder explanation |
| `docs/flowchart_v6.mermaid` | Flowchart source |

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
| Start with door open | Machine does not start, alarm | _TODO_ |
| Normal cycle, all good | 10 good → lot lamp → new lot | _TODO_ |
| Bad bottle | Reject pusher 0.5 s, NG +1, NG % updates | _TODO_ |
| Mould does not close in 10 s | Alarm M63, machine stops | _TODO_ |
| E-Stop during injection | Immediate stop, alarm M60 | _TODO_ |
| Clear data while running | No effect | _TODO_ |

## ⚠️ Limitations

- Simulation only, not yet run on a physical machine or real sensors
- Temperature is simulated with a counter (D10), not a real thermocouple / analog input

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
