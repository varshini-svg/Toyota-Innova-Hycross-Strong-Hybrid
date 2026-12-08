# Toyota Innova Hycross ZX(O) Strong Hybrid: Powertrain Analysis (Team T15)

Course 23EEE361, Electric Vehicle Technology. Authors: Varshini G S and Harini S.

One car, modelled in three linked stages, with a sourced presentation and a live digital twin built on top.

## What is in this package

| File | What it is |
|---|---|
| `23EEE361_Unit1_Team_Workbook_T15.xlsx` | Unit 1: vehicle, requirements, dynamics, MIDC energy, component sizing |
| `23EEE361_T15_Innova_Hycross_U2.xlsx` | Unit 2: cell, pack, BMS, 1-RC fit, heat, safety, trip plan |
| `23EEE361_Unit3_Team_Workbook_T15.xlsx` | Unit 3: inverter, PWM, losses, d-q motor model, torque-speed envelope, whole-vehicle MIDC |
| `Hycross_Powertrain_Analysis_T15_sourced.pptx` | 65-slide presentation (59 content slides plus 6 source slides), with source links and speaker notes |
| `Hycross_Digital_Twin.html` | Interactive digital twin dashboard (single file, runs in any browser) |
| `Hycross_deck_sources.md` | Plain-text list of all 57 source links used in the deck |
| `README.md` | This file |

## How the pieces connect

```
Unit 1 workbook  ->  Unit 2 workbook  ->  Unit 3 workbook  ->  Digital twin
(vehicle, MIDC)      (battery, BMS)       (inverter, motor)     (all three, live)
        \_______________________  all summarised in the PPT  _______________/
```

Unit 1 numbers feed Unit 2 (sheet `0_From_Unit1`) and Unit 3 (sheet `0_From_U1_U2`). Each later workbook ends with a check that it reproduces the earlier result.

## 1. Unit 1 workbook: the vehicle

- 46-value specification sheet (43 sources), hybrid vs petrol comparison (27 subsystems), requirements with PASS/CHECK verdicts, dynamics model, MIDC simulation, component sizing.
- Key inputs: 201.6 V Ni-MH pack, 83 kW / 206 N·m motor, 139 kW system power, test mass 2,015 kg, Cd 0.28, gear ratio 8.49.
- Key result: **166.3 Wh/km** over the 10.67 km MIDC.
- Four CHECK results are explained in the sheets, not errors: the top-speed result comes from the back-calculated gear ratio, and the other three come from comparing battery energy with fuel-based figures or test mass with a GVW that is probably a kerb weight.

## 2. Unit 2 workbook: the battery

- Cell datasheet and chemistry (Ni-MH), pack rebuild (1P168S, 6.5 Ah, 201.6 V nominal), BMS design (14 monitoring ICs, 29 temperature sensors, 9.2 h passive balancing), 1-RC pulse fit (12.7 mV RMS), heat (224 Wh over one MIDC with the datasheet pack resistance of 0.3192 Ω), safety case, trip plan.
- Unit 1's MIDC energy is carried over and reproduced (check cell reads OK).
- Because the Hycross has no plug, the charging sheets are marked not applicable, and the trip plan covers refuelling.

## 3. Unit 3 workbook: inverter, motor and whole vehicle

- Filled sheets: `0_From_U1_U2`, `11_Inverter`, `12_PWM`, `13_Losses`, `14_dq_Model`, `15_Envelope`, `16_MIDC`.
- Check cell reads "OK – matches Unit 1" (inverter model off reproduces 166.3 Wh/km).
- Results: inverter sized at 750 V class, 410 A rating; SVPWM gives 15.5 % more linear voltage than SPWM; efficiency 98.4 % at peak power and 97.9 % at 80 km/h; **170.6 Wh/km** with the inverter loss model (+2.6 % vs Unit 1); 100 % of MIDC seconds inside the envelope.
- **Added by us:** a boost-converter switch in `0_From_U1_U2` rows 39–44 (cell `B40`, default 1 = on, bus 600 V). Toyota hybrids run the inverter behind a boost converter. Set `B40 = 0` to return to the plain pack-voltage template.

## 4. Presentation (PPT)

- Structure: Introduction, Unit 1 (slides 4–24), Unit 2 (25–40), Unit 3 (41–57), summary and thank-you, then a six-slide source appendix.
- Every slide with external data has a clickable `Sources: [n] ...` line in the footer. Numbers match the appendix tables, and the full URLs are also in each slide's speaker notes.
- All slides have speaker notes. Charts have alt text.

## 5. Digital twin (HTML)

- Open `Hycross_Digital_Twin.html` in a browser, or use the hosted copy: https://claude.ai/artifact/XPv74kTC5A7hLKaCU95bm4
- It replays the real 1,180-second MIDC through the whole chain: road load, motor torque and speed against the envelope, inverter loss, battery current, SoC, pack temperature, fuel estimate.
- Controls: scenario (MIDC, cruise, or upload your own speed CSV), grade, payload, DC-link voltage, switching frequency, regen share, auxiliary load, start SoC, ambient temperature, pack cooling.
- With default settings it reproduces the Unit 3 result of 170.6 Wh/km. Dragging the DC-link voltage down shows why the boost converter is needed.
- CSV format: one speed value in km/h per line.

## Assumptions and limits to state honestly

- **Boost converter and 600 V bus:** our assumption. Sources: the Prius P610 motor paper and the Yaris Hybrid inverter report. Toyota does not publish the Hycross value.
- **Motor model:** the Hycross motor parameters are not published, so Unit 3 uses the 4th-generation Prius traction machine (Gierczynski et al., Energies 2024).
- **Inverter loss data:** from the Infineon FS820R08A6P2 datasheet, a representative module (Toyota's own is not published). Switching frequency is assumed at 10 kHz.
- **139 kW is system power** (engine plus motor), and 6,600 rpm is the system power-peak rpm, not a published motor limit. This is why the Unit 3 model peaks at 327 N·m against the published 206 N·m, and why the 170 km/h top-speed check cannot pass.
- **Digital twin extras not from the workbooks:** Ni-MH open-circuit voltage curve, the 25 kW engine on/off strategy, the pack cooling coefficient and engine efficiency. Its fuel figure is a series-hybrid estimate, not the real power-split.
- **Range:** the battery-only range in Units 1 and 3 is not meaningful for a non-plug-in hybrid. Compare Wh/km instead.

## Rebuilding or editing

- The workbooks are formula-driven. Change the yellow input cells and everything downstream recalculates.
- The deck was built from the workbooks. If a workbook number changes, update the matching slide by hand.
- The digital twin is one self-contained HTML file with the MIDC trace and envelope data embedded.
