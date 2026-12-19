# FinFET spacers

Follow the fin pattern through deposition and directional etch steps.

![Mask layout](../../layouts/Spacer.svg)

The preview plots all 9 rectangle records from [Spacer.cat](Spacer.cat) in layout coordinates. Colors distinguish mask layers. Overlapping records may coincide.

## Process tree

Open [spacer_finfet.zam](spacer_finfet.zam) with [Spacer.vproc](Spacer.vproc). The saved model specifies 1 nm resolution. The output folder contains 30 VWAF files.

The table lists process items in file order. Sequence containers and variables are omitted. Execution can depend on step settings.

| # | Saved item | Operation |
|---:|---|---|
| 1 | Wafer Setup1 | WaferSetup |
| 2 | Deposit6 | Deposit |
| 3 | Deposit62 | Deposit |
| 4 | Expose Material1 | ExposeMaterial |
| 5 | Etch4 | Etch |
| 6 | Remove Materials11 | RemoveMaterials |
| 7 | Etch42 | Etch |
| 8 | Remove Materials111 | RemoveMaterials |
| 9 | Deposit621 | Deposit |
| 10 | Etch4 | Etch |
| 11 | Deposit62 | Deposit |
| 12 | Expose Material1 | ExposeMaterial |
| 13 | Implant2 | Implant |
| 14 | Remove Materials11 | RemoveMaterials |
| 15 | Diffusion2 | Diffusion |
| 16 | Deposit6 | Deposit |
| 17 | Deposit62 | Deposit |
| 18 | Expose Material1 | ExposeMaterial |
| 19 | Etch4 | Etch |
| 20 | Remove Materials11 | RemoveMaterials |
| 21 | Deposit6 | Deposit |
| 22 | Deposit62 | Deposit |
| 23 | Expose Material1 | ExposeMaterial |
| 24 | Etch41 | Etch |
| 25 | Remove Materials11 | RemoveMaterials |
| 26 | Deposit6 | Deposit |
| 27 | Deposit62 | Deposit |
| 28 | Expose Material1 | ExposeMaterial |
| 29 | Etch4 | Etch |
| 30 | Remove Materials11 | RemoveMaterials |
| 31 | Etch41 | Etch |
