# Table 2 replication: proposed approach on the Hosseinpour & Jans log [15]

Replication of the proposed approach of Grohs, van der Aa and Rehse
(BPM 2024) on the event log and model of Hosseinpour & Jans, using
the authors' original notebook `DevPatterns.ipynb` (the notebook
their README names as the code of the paper).

## Result

The discovered process-level deviation patterns match the authors'
published output (`Original Repository/Evaluation/Results/hosseinpour_jans_final.xlsx`,
sheet `export`):

- 18,000 traces, of which 18 variants are deviating, with 1,000
  traces each — the same variants as in the authors' file.
- The patterns and counts in all 18 variants are identical to the
  authors' `export` sheet (31 filled pattern slots in both files;
  see the note on counting below).

Precision and recall, taken from the authors' `Summary` sheet. They
apply to this run because our output is identical to the authors'
output; we did not recompute them independently (see Notes).

| Pattern type (authors' `Summary` term) | Ground-truth count | Precision | Recall |
|---|---:|---:|---:|
| inserted | 6 | 1 | 1 |
| skip (output prefix `missing_`) | 5 | 1 | 1 |
| repeat | 12 | 1 | 1 |
| replace | 3 | 1 | 1 |
| swap | 4 | 1 | 1 |

Runtime recorded in the output file (`Time` sheet): 23.7 s on our
machine, compared with 11.8 s in the authors' file (11.795 s). The
runs were on different machines.

Our output: `DevPatterns/Evaluation/hosseinpour_jans_ours.xlsx`

## Notes

- **The log has no label attribute.** Checking the whole `log.xes`
  (18,000 traces, 161,000 events) shows only three attribute keys:
  `origin` (once, at log level), `concept:name` and
  `time:timestamp`. There is no `label` or other ground-truth
  attribute anywhere in the file, which is why the `label` column
  of the notebook output is empty — as it is in the authors' file.
  The ground truth for this log is the authors' manual annotation
  in the `Evaluation` sheet of their results file (the `GT`
  columns). (The BINet logs are different: they do carry labels,
  `case:label` in the CSVs and `label` in the XES files.)
- **Notation differences.** The annotation notation differs from
  the output notation in a few places, for example
  `2*repeated_Sign PO` in the annotation versus `repeated_Sign PO`
  with count 2 in the `export` sheet, and three swap annotations
  that use the choice notation `x([Service Receipt, Goods Receipt])`
  where the discovered pattern names concrete activities. The
  authors therefore compare at the level of pattern type
  (inserted / skip / repeat / replace / swap), as in their
  `Summary` sheet. For the same reason we compared our output file
  with the authors' output file instead of recomputing precision
  and recall from the annotation strings.
- **Counting patterns.** The ground-truth counts above add up to
  30 pattern instances (one variant contributes two repeats). The
  `export` sheet has 31 filled pattern slots because one variant's
  single swap is written there as three swap entries, whereas the
  authors' `Evaluation` and `Patterns` sheets count it as one
  swap. The 31 is a property of the `export` representation, not
  an additional deviation.

## Files

- `DevPatterns/DevPatterns_original.ipynb`: the authors' original
  notebook with the same three edits as in the BPIC 2012 run (see
  below). The outputs of our run are saved in the notebook.
- `DevPatterns/log.xes`, `DevPatterns/model.bpmn`: copies of
  `Original Repository/Evaluation/Data/Hosseinpour_Jans/`, placed
  next to the notebook because the edited notebook lists the files
  in its own folder.
- `DevPatterns/Evaluation/hosseinpour_jans_ours.xlsx`: output of
  the run (sheets `Time` and `export`), renamed from
  `2new_model.bpmn.xlsx` — the notebook names the file after the
  last selected input file, which is the model.
- The notebook also generates `aligned_traces_adjusted_large.pkl`
  next to itself. It is a cache file and is not committed.

## How to reproduce

1. Create the environment (Windows, Anaconda Prompt):
   ```
   conda create -n bi2_old python=3.9 notebook ipykernel
   conda activate bi2_old
   python -m ipykernel install --user --name bi2_old --display-name "Python (bi2_old)"
   python -m pip install pm4py==2.7.11.10 "numpy<2" scikit-learn pandas docplex cplex XlsxWriter
   ```
   The full package list of the environment used here is recorded
   in `Replication/Business Process Intelligence Challenge 2012/DevPatterns/requirements_working.txt`.
2. Install Graphviz separately, because the Petri net drawing needs
   it: `winget install -e --id Graphviz.Graphviz`, then restart the
   terminal and check that `dot -V` works. Do not install Graphviz
   from conda-forge into this environment; that build crashed with
   a missing DLL on our machine.
3. Put `DevPatterns_original.ipynb`, `log.xes` and `model.bpmn` in
   one folder and create an empty folder `Evaluation` next to the
   notebook. The notebook writes its result file into `Evaluation`
   and fails at the saving step ("Cannot save file into a
   non-existent directory") if the folder is missing.
4. Edits to the original notebook (the same as in the BPIC 2012
   run; they are already in the committed notebook):
   - `REL_INPUT_PATH = "/Evaluation/Data/BINet/"` becomes
     `REL_INPUT_PATH = "/"`, because the input files lie next to
     the notebook.
   - The two `ask_for_path(REL_INPUT_PATH, ...)` calls use index
     `-1`, so the notebook asks for a file number instead of using
     the fixed BINet indexes 20 and 13.
   - A cell `import warnings; warnings.filterwarnings("ignore")`
     is added at the top, because the original notebook floods the
     output with pandas warnings (without it, the browser tab ran
     out of memory in the BPIC 2012 run).
   - If a cell fails with
     `AttributeError: module 'time' has no attribute 'clock'`
     (the original code uses `time.clock()`, removed in
     Python 3.8), replace `time.clock()` with
     `time.perf_counter()`. This only affects the runtime
     measurement, not the discovered patterns.
5. Start Jupyter in that folder (`jupyter notebook` with `bi2_old`
   activated), open the notebook with the `Python (bi2_old)`
   kernel, and clear all outputs so no results from an earlier run
   are carried over.
6. Run the cells from top to bottom, up to and including the cell
   that calls `discover_patterns`. When asked, enter the number
   shown next to `log.xes` for the log and the number shown next
   to `model.bpmn` for the model. Do not run the
   `discover_patterns_wo_cf` section after it; that is the variant
   without the adjusted cost function and would overwrite the
   result variables.
7. The notebook stores the results in variables and writes the
   Excel file described above. To display the tables, run in new
   cells:
   ```
   manager_patterns[manager_patterns["deviating"] == 1]
   variants_deviating[variants_deviating["deviating"] == 1]
   solution_patterns
   ```

## System information

- OS: Windows
- Python 3.9.25 (conda environment `bi2_old`), pm4py 2.7.11.10,
  numpy 1.26.4, pandas 2.3.3
- Solver: free CPLEX 22.1.2.1 (pip `cplex` community edition)
  through docplex 2.32.264; no solver errors on this log
- Graphviz: standalone installation (see step 2 above)
- Java 21 is installed on the same machine; it is not needed for
  this run, but for the benchmark below

## Still open for this data source

- Benchmark [12] (García-Bañuelos et al.) on this log.
