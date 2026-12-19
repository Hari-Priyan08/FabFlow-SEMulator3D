# Gate last

Compare the sequence of depositions, etches and polishing with gate first.

![Mask layout](../../layouts/gatelast.svg)

The preview plots all 11 rectangle records from [gatelast.cat](gatelast.cat) in layout coordinates. Colors distinguish mask layers. Overlapping records may coincide.

## Process tree

Open [gatelast.zam](gatelast.zam) with [gatelast.vproc](gatelast.vproc). The saved model specifies 1 nm resolution. The output folder contains 68 VWAF files.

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
| 12 | Polish111 | Polish |
| 13 | Etch4 | Etch |
| 14 | Multi Etch2 | MultiEtch |
| 15 | Deposit6 | Deposit |
| 16 | Deposit63 | Deposit |
| 17 | Deposit62 | Deposit |
| 18 | Expose Material1 | ExposeMaterial |
| 19 | Etch41 | Etch |
| 20 | Etch411 | Etch |
| 21 | Remove Materials11 | RemoveMaterials |
| 22 | Deposit61 | Deposit |
| 23 | Deposit631 | Deposit |
| 24 | Deposit621 | Deposit |
| 25 | Expose Material11 | ExposeMaterial |
| 26 | Etch412 | Etch |
| 27 | Etch413 | Etch |
| 28 | Remove Materials111 | RemoveMaterials |
| 29 | Deposit62 | Deposit |
| 30 | Expose Material1 | ExposeMaterial |
| 31 | Implant2 | Implant |
| 32 | Remove Materials11 | RemoveMaterials |
| 33 | Deposit621 | Deposit |
| 34 | Expose Material11 | ExposeMaterial |
| 35 | Implant21 | Implant |
| 36 | Remove Materials111 | RemoveMaterials |
| 37 | Deposit63 | Deposit |
| 38 | Deposit62 | Deposit |
| 39 | Expose Material1 | ExposeMaterial |
| 40 | Expose Material11 | ExposeMaterial |
| 41 | Etch41 | Etch |
| 42 | Remove Materials11 | RemoveMaterials |
| 43 | Polish111 | Polish |
| 44 | Deposit621 | Deposit |
| 45 | Expose Material1 | ExposeMaterial |
| 46 | Etch41 | Etch |
| 47 | Remove Materials11 | RemoveMaterials |
| 48 | Deposit62 | Deposit |
| 49 | Expose Material11 | ExposeMaterial |
| 50 | Deposit6 | Deposit |
| 51 | Deposit622 | Deposit |
| 52 | Remove Materials111 | RemoveMaterials |
| 53 | Deposit623 | Deposit |
| 54 | Expose Material12 | ExposeMaterial |
| 55 | Etch4 | Etch |
| 56 | Remove Materials112 | RemoveMaterials |
| 57 | Deposit62 | Deposit |
| 58 | Expose Material1 | ExposeMaterial |
| 59 | Etch41 | Etch |
| 60 | Remove Materials11 | RemoveMaterials |
| 61 | Deposit6 | Deposit |
| 62 | Expose Material11 | ExposeMaterial |
| 63 | Deposit61 | Deposit |
| 64 | Deposit621 | Deposit |
| 65 | Remove Materials111 | RemoveMaterials |
| 66 | Deposit622 | Deposit |
| 67 | Expose Material12 | ExposeMaterial |
| 68 | Etch4 | Etch |
| 69 | Remove Materials112 | RemoveMaterials |
| 70 | Diffusion2 | Diffusion |
