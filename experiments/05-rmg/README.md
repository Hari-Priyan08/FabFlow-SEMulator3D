# Replacement metal gate

Follow the cavity opening and the fill and polish sequence.

![Mask layout](../../layouts/RMG.svg)

The preview plots all 7 rectangle records from [RMG.cat](RMG.cat) in layout coordinates. Colors distinguish mask layers. Overlapping records may coincide.

## Process tree

Open [RMG.zam](RMG.zam) with [RMG.vproc](RMG.vproc). The saved model specifies 1 nm resolution. The output folder contains 21 VWAF files.

The table lists process items in file order. Sequence containers and variables are omitted. Execution can depend on step settings.

| # | Saved item | Operation |
|---:|---|---|
| 1 | Wafer Setup1 | WaferSetup |
| 2 | Deposit6 | Deposit |
| 3 | Deposit61 | Deposit |
| 4 | Deposit62 | Deposit |
| 5 | Deposit621 | Deposit |
| 6 | Expose Material1 | ExposeMaterial |
| 7 | Multi Etch2 | MultiEtch |
| 8 | Remove Materials1 | RemoveMaterials |
| 9 | Deposit62 | Deposit |
| 10 | Polish1 | Polish |
| 11 | Deposit621 | Deposit |
| 12 | Expose Material1 | ExposeMaterial |
| 13 | Etch4 | Etch |
| 14 | Implant1 | Implant |
| 15 | Remove Materials1 | RemoveMaterials |
| 16 | Deposit622 | Deposit |
| 17 | Polish11 | Polish |
| 18 | Etch4 | Etch |
| 19 | Deposit6 | Deposit |
| 20 | Deposit62 | Deposit |
| 21 | Polish1 | Polish |
| 22 | Diffusion1 | Diffusion |
