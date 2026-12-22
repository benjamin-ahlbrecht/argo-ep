# Phase 0 — Environment & Data Exploration

- **Status:** In progress — environment installed and smoke-checked; waiting for raw data
- **Branch:** `phase-0-exploration`
- **Started:** 2026-12-21
- **Owner:** Benjamin
- **Draft author:** DeepSeek (AI); owner review recorded below

## Goal

Establish a reproducible environment and an inventory of the ARGO dataset
before any pipeline code is written.

## Environment

| Item | Current value |
|---|---|
| OS | Arch Linux |
| Python | 3.14.7 (`/usr/bin/python3`), system interpreter |
| Package manager | uv 0.12.7 (installed) |
| Project environment | `.venv` created by `uv sync --extra dev` (Python 3.14.7) |
| Raw data | `data/` directory created, **not yet populated** |

### Dependency setup

Direct dependencies are declared in `pyproject.toml`. Versions were checked
against PyPI on 2026-12-21.

| Package | Constraint | Resolved in `uv.lock` | Role |
|---|---|---|---|
| `wfdb` | `>=6.3,<7` | 6.3.0 | WFDB signal and annotation I/O |
| `pyvista` | `>=0.49,<1` | 0.49.3 | 3D electroanatomical map rendering |
| `numpy` | `>=2.5,<3` | 2.5.5 | Numeric arrays |
| `scipy` | `>=1.18,<2` | 1.18.1 | Filtering, peak detection, signal processing |
| `matplotlib` | `>=3.11,<4` | 3.11.2 | Linked electrogram plots |
| `scikit-learn` | `>=1.10,<2` | 1.10.0 | Interpretable baseline classifier |
| `pytest` | `>=9.2,<10` | 9.2.0 | Unit tests (`dev` extra) |
| `jupyterlab` | `>=4.7,<5` | 4.7.0 | Notebooks (`dev` extra) |

`uv lock` resolved 143 packages in total (including transitive dependencies).
`uv sync --extra dev` then created `.venv` and installed 137 packages.

`.python-version` pins the project to Python 3.14. `uv sync` creates and
manages `.venv`; the `dev` extra installs the test and notebook tooling.

Setup command:

```bash
uv sync --extra dev
```

### Environment verification

- `uv sync --extra dev` completed with exit code 0.
- An import smoke check on Python 3.14.7 succeeded for `numpy` 2.5.5,
  `scipy` 1.18.1, `matplotlib` 3.11.2, `scikit-learn` 1.10.0, `wfdb` 6.3.0,
  `pyvista` 0.49.3, `pytest` 9.2.0, and `jupyterlab` 4.7.0.
- `argo_ep` imports from the repository (editable install).
- No project code or automated tests exist yet; none were run.

## Repository skeleton

```text
argo-ep/
├── README.md
├── .python-version
├── pyproject.toml
├── uv.lock
├── PHASE_NOTES/
│   └── 00_exploration.md
├── argo_ep/
│   ├── io/
│   ├── viz/
│   ├── signal/
│   ├── ml/
│   └── validation/
├── notebooks/
├── tests/
└── data/                  # gitignored; raw ARGO data, not yet populated
```

Only package markers (`__init__.py`) exist so far. No Phase 1+ code has been
written.

## Decisions

| ID | Decision | Status |
|---|---|---|
| D0-01 | Use the flat package layout (`argo_ep/` at repository root) from the blueprint. | Accepted |
| D0-02 | Gitignore `/data/`; no raw ARGO patient data is committed. | Accepted |
| D0-03 | Manage the environment with `uv` and commit the generated `uv.lock`. | Accepted |
| D0-04 | Declare `requires-python = ">=3.14"`; `.python-version` pins the development environment to 3.14. | Accepted |
| D0-05 | Keep test and notebook tooling in a single `dev` extra. | Accepted |
| D0-06 | Leave license, author metadata, and README content for the owner to decide. | Open |
| D0-07 | Name the Phase 0 inventory notebook `notebooks/00_exploration.ipynb`. | Accepted |

## Owner review — 2026-12-21

- Owner approved the repository skeleton.
- Owner chose `uv` with a committed `uv.lock`.
- Owner set the Python floor to `>=3.14`.
- Owner approved `notebooks/00_exploration.ipynb` as the Phase 0 notebook.
- Owner delegated dependency bounds and extras placement to the AI; the
  `>=,<` constraints and single `dev` extra were retained.
- License, author metadata, and README content remain undecided.

## Assumptions to verify against the raw data

- 9 patients, 1,962 mapping points.
- 15 channels per point: 1 bipolar EGM, 2 unipolar EGMs, 12-lead surface ECG.
- Sampling frequency 1 kHz; window length 2,500 samples; gain 0.003 mV/a.u.
- Consensus class counts approximately P 776, A 940, U 246.
- Only the last beat in each 2.5 s window is reliable.
- Annotation files use P/A/U labels with onset/end markers, and non-AVP
  records may use sample index 9999 as a sentinel. **Inspect before coding.**
- `ConnectivityList.txt` may be a triangle list or an edge list. **Inspect
  before coding.**

## File-type reference (to be verified)

This table is drawn from the dataset documentation. Nothing here is confirmed
until the raw files have been inspected.

| File | Expected content | Verification |
|---|---|---|
| `XYZmesh.txt` | Mesh vertex coordinates | Not inspected |
| `ConnectivityList.txt` | Mesh connectivity (triangles or edges) | Not inspected |
| `MESHcoloring.txt` | Voltage and LAT per vertex, `NaN` where unmapped | Not inspected |
| `POS_POINTS.txt` | Mapping-point coordinates, aligned with `Pxxxx` records | Not inspected |
| `AblationPoints.txt` | Ablation lesion coordinates | Not inspected |
| `Pxxxx.dat` | 2500 × 15 integer signal matrix | Not inspected |
| `Pxxxx.hea` | WFDB header: fs, channel names, units, gain/baseline | Not inspected |
| `Pxxxx.annotation_ann1` | Annotator 1 annotation | Not inspected |
| `Pxxxx.annotation_ann2` | Annotator 2 annotation | Not inspected |
| `Pxxxx.annotation_ann3` | Annotator 3 annotation | Not inspected |
| `Pxxxx.annotation_consensus` | Consensus annotation | Not inspected |

## Inventory

Data directory is not populated yet. To be filled after inspection:

- Per-patient record counts and mesh file presence.
- Inspection of one `.hea`, one `.dat`, one annotation file, and one mesh file.
- Verification of the dataset facts listed under assumptions.

## Acceptance criteria (from the Phase 0 blueprint)

- [ ] All 9 patient folders are present.
- [ ] Per-patient file counts are printed.
- [ ] This file explains each file type.

## Risks / notes

- No data has been downloaded or placed yet; Phase 0 cannot complete without it.
- Annotation encoding and mesh connectivity must be inspected, not assumed.
- The environment imports cleanly, but PyVista rendering has not been tested
  on this machine yet (relevant from Phase 3 onward).

## Next steps

1. Commit the reviewed skeleton on `phase-0-exploration` (owner's call).
2. Populate `data/` with the raw ARGO patient folders.
3. Write and run `notebooks/00_exploration.ipynb`; fill in the inventory
   sections and complete the acceptance checklist.
