# Local oxidation

Compare the exposed window with the protected silicon after interface growth.

![Mask layout](../../layouts/LOCOS.svg)

The preview plots all 3 rectangle records from [LOCOS.cat](LOCOS.cat) in layout coordinates. Colors distinguish mask layers. Overlapping records may coincide.

## Process tree

Open [locos 2nd step.zam](locos%202nd%20step.zam) with [locos step 2.vproc](locos%20step%202.vproc). The saved model specifies 1 nm resolution. The output folder contains 11 VWAF files.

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
| 8 | Remove Materials11 | RemoveMaterials |
| 9 | Interface Growth2 | InterfaceGrowth |
| 10 | Etch4 | Etch |
| 11 | Multi Etch2 | MultiEtch |
