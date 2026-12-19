# FabFlow · Semiconductor fabrication lab

**SEMulator3D 13.1** · 7 mask layouts · 5 saved process models · 158 wafer files in the main runs

I used SEMulator3D to explore how mask geometry and process order shape a device. Start with the CMOS inverter to see how the layers overlap, then compare the two gate flows to see how the recipe changes.

| CMOS inverter | FinFET |
|:---:|:---:|
| [![CMOS mask geometry](layouts/CMOS.svg)](experiments/01-cmos/) | [![FinFET mask geometry](layouts/Fin_Fet.svg)](experiments/06-finfet/) |

The plots use the rectangle coordinates in the saved CAT cells. They show a top view of the masks. To inspect a simulated wafer cross-section, open the corresponding run in SEMulator3D.

## Experiment index

| Experiment | Preview | Rectangles | Main run VWAF files |
|---|---|---:|---:|
| [CMOS inverter](experiments/01-cmos/) | [View masks](layouts/CMOS.svg) | 23 | Layout only |
| [Local oxidation](experiments/02-locos/) | [View masks](layouts/LOCOS.svg) | 3 | 11 |
| [Gate first](experiments/03-gate-first/) | [View masks](layouts/gate_first.svg) | 14 | 28 |
| [Gate last](experiments/04-gate-last/) | [View masks](layouts/gatelast.svg) | 11 | 68 |
| [Replacement metal gate](experiments/05-rmg/) | [View masks](layouts/RMG.svg) | 7 | 21 |
| [FinFET](experiments/06-finfet/) | [View masks](layouts/Fin_Fet.svg) | 24 | Layout only |
| [FinFET spacers](experiments/07-spacer/) | [View masks](layouts/Spacer.svg) | 9 | 30 |

## Gate first and gate last

The gate-last recipe includes 24 deposition items and 13 etches. The gate-first recipe has 10 depositions and 5 etches. The additional operations are easiest to find by comparing the process trees alongside the exposure and removal steps.

| Gate first | Gate last |
|:---:|:---:|
| ![Gate first layout](layouts/gate_first.svg) | ![Gate last layout](layouts/gatelast.svg) |
| [Read the gate-first sequence](experiments/03-gate-first/) | [Read the gate-last sequence](experiments/04-gate-last/) |

The counts describe the saved recipes. The masks also differ, so these runs alone cannot isolate the effect of process order on device performance.

## Open a project

1. Download [lab-runs.zip](lab-runs.zip) and extract it into a working folder. Keep the Input and Output folders alongside the ZAM models.
2. In SEMulator3D 13.1, open a ZAM file such as `RMG.zam`. If prompted, select the matching CAT layout and VPROC process file. The five main models specify a 1 nm grid.
3. Point material references to your installed SEMulator3D 13 materials database. The generated Python files contain paths from the lab computer. Review those paths before using them.
4. Use the viewer to inspect wafer stages. For CMOS and FinFET, open the CAT files directly in the layout editor.

## What is included

The experiment folders contain the native source files and illustrated notes. The archive preserves the lab folder structure, including intermediate GDS exports, layer maps, generated scripts and nested run snapshots. It includes 190 VWAF files across all snapshots. The table above counts only the five main output folders.

The separate STI tutorial references missing Example_Layout.cat and STI_1.vproc files and is marked incomplete. Vendor databases, software libraries, backups, logs and the course manual are excluded.

## Credits

**Hari Priyan R** · Semiconductor Device Fabrication Lab · Chennai Institute of Technology

I assembled these lab runs using a mix of personal and shared layout cells. The CAT metadata credits Hari Priyan R for CMOS, FinFET and LOCOS, lukes for gate first and RMG, Sharon for gate last and ALONE ASWIN for Spacer. The native files retain those credits.
