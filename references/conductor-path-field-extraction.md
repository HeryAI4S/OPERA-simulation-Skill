# Magnetic-field export along a conductor path

Use this workflow to evaluate the magnetic field at ordered points on a conductor centreline, coil trajectory, or other user-supplied 3D path. It covers OPERA Post extraction, vector magnitude, transient time selection, and comparison with a manual export. This does not mean integrating the field along the trajectory; if a path integral is needed, define its projection and quadrature separately.

## Input and output contract

Preserve the supplied point list as the source of truth. Before extraction, record:

- Source point-table filename, units, coordinate frame, column meanings, point count, and ordering convention.
- Whether points are conductor centreline, surface, or another physical locus; do not silently offset or project points onto the mesh.
- Source OP3 identity, solver release, requested saved time/case pairs, field association, and symmetry settings.
- Whether the exported components are global `BX`, `BY`, `BZ`; state any local-frame transform explicitly.

Use a machine-readable output with at least:

```text
case,time_s,point_index,path_coordinate,x_mm,y_mm,z_mm,BX_T,BY_T,BZ_T,Bmod_T,status
```

Retain all original coordinates and point indices. Do not sort by coordinates, deduplicate repeated points, or infer a path parameter from row number if the input supplies arclength or another parameter. If the input has no path coordinate, preserve its original order and label the coordinate as unavailable.

## Native OPERA extraction

1. Load the exact saved OP3 result and enumerate solved transient cases. Build and review an explicit case-to-time map from the result/log evidence; case numbering is not intrinsically time.
2. For each requested case, select the field association and search scope appropriate to the point locus. A common nodal-field setup is `FIELDS=NODAL COIL=NODAL` with a resident full search and unrestricted `LOOK`, but confirm these settings for the active model and release. A point lying on a material boundary can have interpolation/association sensitivity; report the chosen convention.
3. Evaluate all supplied 3D points with the installed-release-supported point-table or coordinate-evaluation workflow. Validate the exact `TABLE`/Post syntax against the matching manual/examples before emitting an executable COMI. An irregular 3D trajectory is not generally represented by one straight `LINE`; do not replace the supplied path with a visually similar line.
4. Write the active case/time, original point index and coordinates together with all three signed global field components. Compute `Bmod=sqrt(BX^2+BY^2+BZ^2)` from those same component values and units. If OPERA also exports magnitude, compare it with the independently calculated value.
5. Keep raw native output untouched; derive sorted, interpolated, smoothed, or resampled views into separate files. Do not apply a symmetry multiplier to a local vector or its magnitude. If reconstructing points by symmetry, transform coordinates and vector components with the verified reflection/rotation rules, and keep reconstructed rows marked separately.

## Validate geometry and failed points

Before a full time sweep, run a small probe on points near the beginning, middle and end of the path. Check coordinate scale, orientation, component signs and `Bmod`, then validate one point in the GUI or a trusted manual Post export.

If Post reports `Point outside finite element mesh` or aborts:

1. Preserve the complete error coordinate and identify the corresponding original point index.
2. Check table units, coordinate frame, decimal parsing, axis order, model origin, requested case and active symmetry before changing the point.
3. Confirm whether that location is genuinely outside the FE mesh or whether the Post search/field settings exclude it. Do not silently skip, clamp, or move the point onto the nearest element.
4. Re-run the affected points only after resolving the cause. If the point is physically outside the mesh, report it as invalid for that result and ask whether the intended physical locus or model needs revision.

## Compare with manual export

Compare by `(case,time,point_index)` and verify coordinates first. Then compare signed `BX`, `BY`, `BZ`, and `Bmod`; component agreement is required because equal magnitudes can hide a sign, axis, or frame error. Report maximum absolute and relative differences per component, the row where they occur, the displayed/manual precision, and any unit conversion. Use a tolerance consistent with the precision retained by both exports; do not require equality beyond rounded display digits or loosen tolerance without evidence.

The manual and scripted routes should use the same active saved result, point coordinates, interpolation/field association, symmetry state, units and component frame. If these differ, explain the difference before interpreting numerical deltas. A passing comparison verifies extraction consistency at those points; it does not prove FE mesh or field convergence.

## Transient output and handoff

For multiple times, export a complete point set per saved case and assert the expected row count `N_points × N_cases`. Require successful status and finite values for every included record. Summarize `Bmod` and each signed component against the path coordinate without discarding the pointwise table.

Archive the source coordinate table, source database identity, COMI and helper scripts, Post log, native raw output, derived CSV/XLSX, and comparison report together. State whether the samples are at conductor centreline, surface, or another specified locus; distinguish the local magnetic field in tesla from any longitudinal field integral in tesla-metres.
