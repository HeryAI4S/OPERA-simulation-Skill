# Full-time transient post-processing for segmented magnet models

Use this workflow when a completed OPERA-3d transient model needs material-resolved loss histories, longitudinal integrated-field quality at every stored time, and an Excel deliverable. It consolidates lessons from the NICA-II demo6 and cold-series workflows. Geometry labels, case numbers, symmetry, drive waveform, coordinates and integration interval are always model-specific.

## Define the extraction contract

Before running Post, record:

- Exact `.op3` path and a stable identity for the source database (hash when practical; otherwise size, timestamp and matching solver provenance).
- Solver release, analysis type, requested saved times and the mapping from each time to OPERA `SIMULATION CASE`.
- Every material/volume label to report, including similarly named warm/cold regions as distinct entries.
- Loss definition and units, field association and integration method.
- Field component, coordinate frame, line endpoints, transverse scan positions, `NP`, symmetry settings and the rule for any full-model estimate.
- Expected output row counts, output filenames and status checks.

Do not assume `case number = time`, that saved outputs are evenly spaced, or that a similarly named database is the same source. Read the actual `.res` and Post log and confirm the saved-case inventory before generating a loop.

## Extract material losses over time

1. For each saved case, select each material label independently and perform the native volume power integration supported by the installed release. Retain the native text stream with time, case, label, instantaneous power and activation/status result.
2. Also recover the solver's total meshed-volume ohmic power at each saved time from the corresponding `.res` evidence, where available.
3. Reconcile the named material powers against that solver total at every time. Report the signed and absolute closure error; closure validates bookkeeping, not mesh or timestep convergence.
4. If a requested material cannot be integrated directly, it may be derived as `solver total - sum(other directly integrated materials)` only when the region partition is known to be exhaustive and non-overlapping. Mark the column as derived, preserve its source columns, and directly integrate that material at several representative times, including ramp, peak/hold, falling edge and tail, to check the residual method.
5. Integrate each material's sampled power history separately using a declared quadrature rule (normally trapezoidal). Label the result as energy over the actual saved-time interval. Do not infer unsaved per-material values from a total solver-power log, and do not call sparse saved-time energy exact when solver internal accepted steps or denser native energy data are available.
6. Keep mesh-fraction loss and any symmetry-restored estimate in separately named columns. Establish the finite-element fraction first and verify how the selected native integration command treats reflected/rotated copies. Never multiply every output by the same factor by default.

For every material, retain: native label, material name, power column, energy column, derivation status, and any symmetry factor with its evidence. Avoid silently dropping a listed label because its output is zero or its name differs from the expected spelling.

## Extract integrated field and uniformity

1. Use the requested saved cases, not a guessed case sequence. In each case record the centre-point component and the native integral of the chosen field component along the same reference line at every transverse scan position.
2. Record coordinate and unit conventions explicitly. For a straight magnet example, one usable contract is global `BY`, `y=0`, a declared fixed `z` interval, and symmetric `x` samples. This is only an example; determine the physical reference path and aperture for each model.
3. Preserve the native integral in its native length unit. Convert `T·mm` to `T·m` by dividing by 1000; do not multiply a longitudinal field integral by a cross-sectional symmetry factor. An integral at a point is not the integral over the whole 3D symmetry copies.
4. Build the full transverse profile from the scan. Reflect negative-x samples only when the configured model symmetry and field-component parity establish that reconstruction. Record which samples were native and which were reflected.
5. Compute `BL(x)`, `delta_BL(x)=BL(x)-BL(0)`, and `delta_ppm=1e6*delta_BL/BL(0)` only when the centre integral exceeds a declared small-denominator threshold. At near-zero excitation, report absolute differences and mark relative ppm undefined rather than amplifying noise.
6. Include the maximum absolute deviation, its signed edge/worst-point deviation, worst position and centre integral. Keep the raw line samples so another script can recompute the summary.
7. Check activation status, sample counts, exact requested times and a few overlapping points against an independent/native reference extraction. Sampling density and finite-element mesh convergence are separate checks; successful integration status proves neither.

## Run large result databases robustly

- Run one Post process at a time for a very large OP3 database unless available memory and I/O have been checked. Avoid unrelated concurrent database loads.
- Keep each run's COMI, working directory, log, `.lp`, raw output streams and generated tables together. Use unique output paths; COMI stream `write` can truncate existing files.
- Monitor progress in the Post log and require the normal completion marker plus expected rows/statuses. A process exit, a partially written output, or a nonempty file alone does not establish completion.
- If the process stops or the log ends mid-command, preserve the partial raw output and identify the last completed case/position. Resume with isolated case/time/position chunks and append or merge using explicit keys; do not silently present a partial table as full-time output.
- Existing extraction data may be reused only after confirming it belongs to the exact same database contents and has the required coordinates, cases, units and status. Matching filenames are insufficient.

## Build and verify the workbook

Keep raw OPERA evidence separate from derived CSV/XLSX files. A practical workbook can contain:

- Main full-time sheet: time, each material's mesh power, total, optional conditionally restored whole-model power, each material's accumulated energy, central field and selected integrated-field summary.
- Material/phase summary: peak power and time, interval energy, average power, and explicit interval/model-fraction labels.
- Integrated-field detail: one profile block per time or a long table keyed by time and `x`.
- Uniformity summary: reference definition, centre integral, maximum absolute deviation, signed deviation and position.
- Provenance/method notes: database identity, COMI paths, OPERA release, actual solved times/case mapping, material derivation, symmetry rule and limitations.

Before delivery, programmatically verify that:

1. Every requested saved time appears exactly once in each time-history table.
2. Every required material has a column and its source/derivation is stated.
3. Native integration status is successful for every included row, and no missing/nonfinite values are silently filled.
4. Total-material closure is checked at every saved time, using a stated absolute/relative tolerance.
5. Trapezoidal energy recomputes from the included power/time columns and the declared interval.
6. The integrated-field rows cover all requested time-position pairs and match selected native reference points within an explicit tolerance.
7. Workbook formulas/charts refer to the intended material columns and the saved workbook reopens with the expected sheet names, row counts and charts.

State clearly what the results exclude, such as coil/source internal loss, hysteresis loss, unsaved solver substeps, or the post-pulse tail beyond the last saved result. Do not imply that material-sum closure establishes spatial or temporal convergence.
