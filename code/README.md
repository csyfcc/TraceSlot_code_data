# TraceSlot

Code and data for the paper *Making patent-derived design knowledge computable through traceable configuration slots* (submitted to Computer-Aided Design).

The paper turns the output unit of patent knowledge acquisition from a retrieved passage into a **configuration slot**: a component-joint graph in which every joint carries seven fields, namely the endpoint pair, the joint type, the axis, the layer, the driver, the event condition and the quantities the text leaves unstated. Every field is bound to the evidence span that supports it, and the fields without a span stay empty instead of being imputed. Three computations become available on that graph: the event angle of a claimed simultaneity, the idle stroke that enforces an order when phase cannot, and the layer assignment of swept envelopes.

## Repository layout

```
gap_strata.py             four-field evidence strata over the 66 device patents, writes gap_strata.csv
case2_vacuum.py           vacuum-hold quantification of the second case, writes case2_vacuum.csv
stat_tests.py             paired bootstrap intervals and Holm corrections used in Section 5.1
cfgslot/                  extracted configuration slots (JSON)
  FULL/                   16 patents used for method development
  A_F1/ ... A_F7/         seven-field ablation, six patents per suppressed field
patents/                  plain-text claim sets and full texts of the 66 device patents
figures/                  the 13 figures of the paper
simulation/               solver and figure scripts, with the tables and STEP exports they produce
  step/                   the four reconstructed assemblies
```

## Reproducing the numbers

The numbers in Sections 5 and 6 come from two places: the claim-level extractions under `cfgslot/`, and the planar kinematics of the mooring case.

Kinematics and the 42.5 degree gap, from inside `simulation/`:

```
python mooring_kinematics.py     # writes kinematics.csv, scenario.csv, fig_mechanism.svg, fig_timing.svg
python control_arm.py            # the reviewer control arm, writes control_arm.csv
```

Evidence strata and the independent audit, from the repository root:

```
python gap_strata.py             # reads simulation/scan_v3.csv, writes gap_strata.csv
python generate_audit.py         # stratified 30-patent sample, writes audit_sample_30.csv and the checklist
```

The second case, also from the root:

```
python case2_vacuum.py           # writes case2_vacuum.csv
```

Figures, from inside `simulation/`:

```
python make_figs.py              # Fig. 2-9
python make_figs_novelty.py      # Fig. 4, 6 and 11
python make_fig11_cad.py         # Fig. 11 CAD renders
python make_fig_case2.py         # Fig. 13
python make_poses_cad.py         # Fig. 7 CAD renders
```

The CAD scripts (`make_fig11_cad.py`, `make_poses_cad.py`, `assembly_3d.py`, `n1_assembly.py`, `render_vtk.py`) additionally need CadQuery and VTK. The kinematic and figure scripts need only the standard library plus matplotlib, numpy and Pillow. `stat_tests.py` is the one exception: it reads the collection-experiment outputs of the comparison study, which are not part of this archive.

## Data

- `simulation/kinematics.csv` — crank angle against rack stroke, plate angle and guide travel for the case.
- `simulation/scenario.csv` — the release, press and gap values of the reconstruction.
- `simulation/scan_v3.csv` — the 110-patent scan, 66 of which are device patents.
- `simulation/clearance.csv` — minimum distance over 8 configurations and 15 part pairs.
- `simulation/n1_clearance.csv` — the same scan for the redesigned N1 head.
- `simulation/sensitivity.csv` — the 28 single-parameter perturbations and the gap they leave.
- `simulation/ratchet_check.csv` — the four ratchet checks at 50 kN.
- `simulation/n1_v2_design.csv` — sealing stroke, arc-rack radius and lock segment of the N1 head.
- `gap_strata.csv` — per-patent four-field availability and the L1/L2/L3 strata.
- `claim_readthrough_15.csv` — the 15-patent claim read-through, one row per patent.
- `extraction_stability_66.csv` — run-to-run edge-set consistency over the 66 patents.
- `cfgslot/FULL/*.json` — the full seven-field extractions of the 16 method-development patents.
- `cfgslot/A_F*/*.json` — the seven-field ablation, one field suppressed at a time.
- `simulation/step/*.step` — the reconstructed assemblies at the crank angles used in Sections 6.6 and 6.8.
- `patents/claims/*.txt` — claim sets of the 66 device patents, one file per publication number.
- `patents/fulltext/*.txt` — the complete documents of the same 66 patents (bibliographic page, claims, description).
- `patents/index.csv` — publication number, role in the study and claim length of each patent (`development` for the 14 of the method set that are not cases, `case-mooring` and `case-vacuum` for the two worked examples, `corpus` for the remaining 50).

## Language of the data

File names, table headers, table values and this documentation are in English. The patents themselves are Chinese publications, so two things stay in the source language. The claim and full-text files under `patents/` are the published documents, unaltered apart from the removal of page furniture. The `text`, `basis` and `name` fields inside `cfgslot/*.json` quote the sentence or the part name as it appears in the patent, because they are the evidence span a reader has to be able to find again. Nothing in those strings was translated or paraphrased.

## Dependencies

```
matplotlib
numpy
Pillow
cadquery     # CAD scripts only
vtk          # CAD scripts only
```

Python 3.8 or newer. `python-docx` is not needed here, it is only used by the manuscript build script which is kept out of this archive.

## Citation

Citation details will be added once the manuscript is published.

## License

MIT, see LICENSE.
