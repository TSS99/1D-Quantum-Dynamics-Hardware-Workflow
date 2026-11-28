# 1D Quantum Dynamics: hardware workflow

Takes the QFT split-operator Trotterisation of 1D quantum dynamics from ideal simulation to a real IBM quantum processor, with readout-error mitigation and publication-ready tables.

Two systems are studied:

- the **harmonic oscillator**, with a fixed-time convergence sweep
- the **infinite potential well**, comparing a repeated-step circuit with a mathematically equivalent collapsed control circuit, to see whether depth alone degrades the hardware result

## Notebooks

Run them in order from `notebooks/`:

| Notebook | What it does |
|---|---|
| `00_environment_setup` | checks packages, records versions, creates output folders, sets the `SUBMIT` safety switch |
| `00_common_qft_split_functions` | shared QFT split-operator functions |
| `01_harmonic_oscillator_qft_split_operator` | harmonic oscillator circuits, exact references, ideal results |
| `02_infinite_well_qft_split_operator` | infinite well circuits, exact references, ideal results |
| `03_circuit_resource_analysis` | transpiles everything for a real backend, adds readout calibration circuits, saves the compiled payload |
| `04_publication_exports` | ideal, raw and readout-mitigated tables and figures |

## Safety switch

Nothing is sent to hardware by accident. `SUBMIT=False` is set in notebook 00 and checked everywhere. Notebook 03 can authenticate and transpile for a real backend, but it only submits a job if you change that value on purpose.

## The hardware run

`hardware_artifacts/submission_plan.json` records the run in this repo:

- backend: `ibm_marrakesh`
- 68 circuits: 60 experiments plus 8 calibration circuits for correlated readout mitigation on 3 measured qubits
- 4,096 shots, transpiler optimisation level 3, fixed seed 7

Notebook 04 reads counts only from completed job IDs. It never substitutes simulator counts for missing hardware data. Raw and mitigated distributions are both compared with the exact target using total-variation distance and Hellinger fidelity.

## Outputs

- `tables/`: compiled resource counts, payload manifest, convergence and trajectory metrics, publication tables
- `figures/`: resource comparison and the two main hardware figures
- `hardware_artifacts/`: compiled payload, logical circuits, readout assignment matrix, software versions

## Run it

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

An IBM Quantum account is only needed for notebook 03 when you target a real backend.
