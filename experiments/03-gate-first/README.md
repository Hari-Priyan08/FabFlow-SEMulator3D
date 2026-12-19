# Gate first

Trace the gate pattern through the later implant operations.

![Mask layout](../../layouts/gate_first.svg)

The preview plots all 14 rectangle records from [gate_first.cat](gate_first.cat) in layout coordinates. Colors distinguish mask layers. Overlapping records may coincide.

## Process tree

Open [gate_first.zam](gate_first.zam) with [Gate_first.vproc](Gate_first.vproc). The saved model specifies 1 nm resolution. The output folder contains 28 VWAF files.

The table lists process items in file order. Sequence containers and variables are omitted. Execution can depend on step settings.

| # | Saved item | Operation |
|---:|---|---|
| 1 | Wafer Setup1 | WaferSetup |
| 2 | Deposit6 | Deposit |
| 3 | Deposit61 | Deposit |
| 4 | Deposit62 | Deposit |
| 5 | Expose Material1 | ExposeMaterial |
| 6 | Etch4 | Etch |
| 7 | Etch41 | Etch |
| 8 | Etch42 | Etch |
| 9 | Remove Materials11 | RemoveMaterials |
| 10 | Interface Growth2 | InterfaceGrowth |
| 11 | Deposit62 | Deposit |
| 12 | Polish1 | Polish |
| 13 | Etch4 | Etch |
| 14 | Multi Etch2 | MultiEtch |
| 15 | Deposit63 | Deposit |
| 16 | Deposit64 | Deposit |
| 17 | Deposit65 | Deposit |
| 18 | Deposit62 | Deposit |
| 19 | Expose Material1 | ExposeMaterial |
| 20 | Etch4 | Etch |
| 21 | Remove Materials12 | RemoveMaterials |
| 22 | Deposit62 | Deposit |
| 23 | Expose Material1 | ExposeMaterial |
| 24 | Implant2 | Implant |
| 25 | Remove Materials12 | RemoveMaterials |
| 26 | Deposit62 | Deposit |
| 27 | Expose Material1 | ExposeMaterial |
| 28 | Implant2 | Implant |
| 29 | Replace Materials1 | ReplaceMaterials |
| 30 | Diffusion1 | Diffusion |
