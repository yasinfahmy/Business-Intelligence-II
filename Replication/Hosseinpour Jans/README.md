# Table 2 replication: proposed approach and benchmark [12] on the Hosseinpour & Jans log [15]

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
  the proposed-approach run. The benchmark needs Java 8
  (Temurin 8.0.514.1, see the benchmark section)

## Benchmark [12] (García-Bañuelos et al.) on this log

The benchmark tool (`ProConformance.jar`) does not output pattern
types. It outputs English sentences per deviating variant (for
example: `In the log, "Modify PO" occurs after "Goods Receipt"
and before "Pay"`), which the authors translated into
inserted / missing / repeated / replace / swap by hand to compute
precision and recall. We therefore replicated it in three steps:
run the jar once per variant (t1–t18) and compare the sentences,
translate our sentences with the authors' own translation rules,
and compute precision/recall.

### Statement comparison

Our run produced **117 statements**, the authors' committed
`BehavioralStatements.txt` files contain **126**. 8 of 18 variants
are identical in content and order; 11 of 18 contain the same set
of statements once the order of items inside `marking "[...]"`
(which varies between runs) is ignored. The differences are in
t4 (ours 3, authors 2), t7 (4 vs 6), t10 (34 vs 39, all of ours
also in the authors' file), t12 (18 vs 19, 15 shared), t16
(10 vs 11), t17 (4 vs 5) and t18 (6 vs 6, one sentence differs:
"Goods Receipt" in ours, "Service Receipt" in theirs). This is
consistent with the tool's output depending on iteration order,
which differs between platforms (the authors' material appears to
come from a Mac; our run is Windows with Temurin Java 8). The
notebook run in this folder reproduced our earlier statement
files exactly (same 117 statements; t8, t9 and t10 differ only in
marking-item order).

### Precision and recall

Computed from our 117 statements with the authors' translation
rules from `garcia_hosseinpour.xlsx`. Ground truth: inserted 6,
missing 5, repeated 12, replace 3, swap 4.

| Pattern type | Ours P / R | Authors' statement files, same method P / R | Authors' published `summary_all_logs.xlsx` P / R |
|---|---|---|---|
| inserted | 0.079 / 0.833 | 0.070 / 0.833 | 0.057 / 0.833 |
| missing | 0.278 / 1.000 | 0.250 / 1.000 | 0.227 / 1.000 |
| repeated | 0.500 / 0.583 | 0.500 / 0.583 | 0.273 / 0.545 |
| replace | 0.273 / 1.000 | 0.300 / 1.000 | 0.273 / 1.000 |
| swap | 0.273 / 0.750 | 0.273 / 0.750 | 0.267 / 1.000 |

Our recall is identical to the authors' statement files for all
five pattern types, and precision is close, so the benchmark
replication also holds at the precision/recall level. The
published numbers differ mainly because they were computed from
the authors' spreadsheet, which contains 154 statements, not the
126 in their committed statement files (t18 has 39 statements in
the spreadsheet but 6 in the file; t7 has 1 in the spreadsheet
but 6 in the file). More predicted statements means lower
precision, and the published swap recall of 1.000 relies on the
extra t18 spreadsheet statements; from the statement files,
theirs and ours both give 0.750. The authors' two summary files
also disagree slightly with each other on precision. For
repeated, the authors' ground truth writes t4 as `repeat`
instead of `repeated`, so their spreadsheet counting drops that
instance (support 11 instead of 12, recall 0.545).

Runtime recorded by the notebook (`Time` sheet of
`Benchmark/hosseinpour/garcia.xlsx`): 110.8 s. This includes the
notebook's Python loops over all 18,000 traces and is therefore
not directly comparable with the authors' 2.203 s.

### Notes on the authors' benchmark material

- **Java 8 is required.** On Java 21 the jar fails immediately
  (`NoClassDefFoundError` for
  `org/processmining/framework/connections/ConnectionCannotBeObtained`):
  its old jar-in-jar loader cannot load the nested jars. Unpacking
  it gets further but then fails on `javax/xml/bind/DatatypeConverter`
  (JAXB, built into Java 8, removed from Java 11 onwards). With a
  Temurin Java 8 JRE the original jar runs unchanged.
- **The authors' notebook never calls its own functions**, its
  settings cell still points at the BINet logs with fixed file
  indexes, and it uses `time.clock()` (removed in Python 3.8).
  Its sentence-collection loop writes every variant's sentences
  into the last row (`for trace in traces:` but indexing with a
  leftover `i`); the fix is `for i, trace in enumerate(traces):`.
  All of this is fixed in our committed copy; see below.
- **Variant order.** The variants occur in `log.xes` in a
  different order than the authors' t1–t18 folders (which are
  grouped by pattern type). Rows must be mapped by variant text,
  never by position; our notebook reorders the rows to the
  authors' t1–t18 order.
- **t7 input inconsistency.** `t7/t7.xes` in the authors' material
  contains a trace that does not occur in `log.xes`
  (`Create PR` instead of `Sign PO`:
  `Create PR,Approve PR,Create PO,Create PR,Goods Receipt,Invoice Receipt,Pay`
  instead of the spreadsheet's t7 variant with `Sign PO`). This
  explains the authors' t7 statements about `Create PR`
  substitutions. We report this as found and did not change the
  input.
- Pointing the notebook at the jar in
  `Original Repository/Evaluation/Benchmark/` failed on our
  machine with "Unable to access jarfile"; copying the jar next
  to the notebook (as in the authors' layout) works. The copy is
  83 MB and is not committed.

### Benchmark files

- `Benchmark/garcia_benchmark.ipynb`: the authors' benchmark
  notebook with these edits: warnings-filter cell at the top;
  settings cell with fixed paths (log from `../DevPatterns/log.xes`,
  Java 8 executable, jar next to the notebook) instead of the
  BINet file-number prompts; `jarWrapper` uses the Java 8
  executable; `time.clock()` replaced with `time.perf_counter()`;
  the collection-loop fix above; rows reordered to the authors'
  t1–t18; and a final cell that actually calls
  `garcia_perTrace_hosseinpour(log)`. The BINet function is left
  in the notebook for the later BINet replication.
- `Benchmark/hosseinpour/garcia.xlsx`: output of our notebook run
  (sheets `Patterns` and `Time`, 18 rows in t1–t18 order,
  117 statements).
- Not committed: the copied `ProConformance.jar`, the copied
  t1–t18 input folders (`t<i>.xes` and `hosseinpour.pnml` per
  folder, copied from
  `Original Repository/Evaluation/Benchmark/output_approach/hosseinpour/`
  — inputs only, never the authors' output files, so a failed run
  cannot look successful), and the jar's output files inside the
  t-folders.

### How to reproduce the benchmark run

1. Install a Java 8 runtime alongside any newer Java, e.g.
   `winget install -e --id EclipseAdoptium.Temurin.8.JRE`, and note
   the full path of its `java.exe` (ours:
   `C:\Program Files\Eclipse Adoptium\jre-8.0.514.1-hotspot\bin\java.exe`;
   adjust the `JAVA8` line in the notebook settings cell if yours
   differs).
2. In `Benchmark/`, place `garcia_benchmark.ipynb` and a copy of
   `ProConformance.jar` from
   `Original Repository/Evaluation/Benchmark/`.
3. Create `Benchmark/hosseinpour/t1` … `t18` and copy into each
   only `t<i>.xes` and `hosseinpour.pnml` from the corresponding
   folder in
   `Original Repository/Evaluation/Benchmark/output_approach/hosseinpour/`.
4. Open the notebook with the `bi2_old` kernel and Run All. The
   settings cell must print `exists: True` three times and
   `traces: 18000`; the last cell ends with
   `done: hosseinpour/garcia.xlsx written`.

## Still open for this data source

- Nothing for Table 2 on this log: proposed approach and
  benchmark [12] are both replicated above.
