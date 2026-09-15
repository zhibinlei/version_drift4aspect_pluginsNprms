# Port notes

Per-branch notes on porting the Lei et al. (2026, EPSL 120073) plugins and parameter
files to current ASPECT: which software versions each branch was tested with, what was
adapted, and why. The commit messages carry the same reasoning in more detail.

## v1.2 — `M1.wide-nosp1Myr.prm` on current ASPECT `main`

Branch `v1.2-m1-prm-aspect-main`, stacked on v1.1 (it contains v1.1).

### Tested with

Same stack as v1.1. The prm validates (`aspect --validate`) on both `2269666ef` and
`efe7fc017`; the full-resolution run uses `efe7fc017`.

### What was adapted, and why

| # | Change | Why | Commit |
|---|--------|-----|--------|
| 1 | `Boundary composition model`: `set Model name` → `set List of model names` | ASPECT `main` removed the long-deprecated `Model name` from the boundary composition and boundary temperature subsections (`422471492`, 2026-07-26; changelog `20260807_glerum`), so the prm stopped parsing. A one-entry list selects the same plugin; older 3.1.0-pre accepts it too. | `e2aaf48` |
| 2 | Minimum refinement function (and the unused maximum one): `if(y>199.9e3, 4, 0)` → `if(y>199e3, 4, 0)` | Since ASPECT 2.4 (`68b2cde41`) the minimum refinement function is evaluated at the cell center instead of at the vertices. The published condition (cells touching the surface) never holds for a center, so the surface coarsened and FastScape aborted at timestep 1 ("The FastScape mesh is missing data"). With `y>199e3` the level-3 top row (centers 625 m below the surface) is refined to level 4 and kept there, as in the published runs. It also keeps a second row of level-4 cells (~1% more cells) and tolerates ~690 m of subsidence outside the rift box instead of 100 m. | `1382dcd` |

Round 1 missed both because the model crashed at its first postprocess (fixed in v1.1)
before it reached them. Both are also listed as #16 and #17 in
`prmfiles/version_drift_refs/README_version_drift_evidence.md`.

### Running the full 30 Myr model

Apart from machine-specific paths, the full-resolution run on the BSCC-T6 cluster
(96 MPI ranks) changes only `End time` (1e6 → 30e6, the published run length) and
`Number of cheap Stokes solver steps` (0 → 1000: with 3.x block GMG, 0 sends every
solve to the expensive solver). Timestep 0 takes ~50 min including the initial
refinement; later steps ~40 s at dt = 5 kyr. The comparison with the published
figures is pending until the run finishes.

### Still to do

The other 12 prm files need the round-1 parameter mapping
(`prmfiles/version_drift_refs/`) plus both changes above.

## v1.1 — plugins keep working after timestep 0 (ASPECT ≥ 2.5)

Branch `v1.1-fix-ic-manager-lifetime`, on top of the round-1 port on `main`.

### Tested with

| Component | Version |
|-----------|---------|
| ASPECT | `geodynamics/aspect` 3.1.0-pre: `main` at `efe7fc017` (2026-09-14, Release) and `2269666ef` (2026-06-16, Debug + Release) |
| FastScape | `Djneu/fastscapelib-fortran` branch `coupling_dev` at `887e3ea` (fastscapelib v2.9.0dev) |
| deal.II | 9.7.0 (Trilinos 16.2.0, p4est 2.8.7) |
| Toolchains | GCC 13.3.0 + Open MPI 4.1.6 (Ubuntu 24.04 on WSL2); GCC 12.2.0 + Open MPI 4.1.5 (BSCC-T6 cluster, 96 MPI ranks) |

### What was adapted, and why

ASPECT 2.5 started releasing the Simulator's initial temperature and composition
managers right after timestep 0, and immediately when resuming from a checkpoint
(commit `bd9f1676d`, "Release initial conditions objects when no longer needed").
The published plugins were written for ASPECT ~2.3 and looked up the
`lithosphere with rift` composition plugin through `get_initial_composition_manager()`
on every call, so on 3.x they read a released manager:

- `InitialTopographyModel::LithosphereRift::value()` is reached through
  `GeometryModel::Box::depth()` from any postprocessor that evaluates the material
  model (`heat flux statistics`, `material properties`): segfault at the first
  postprocess.
- `InitialTemperature::LithosphereRift::initial_temperature()` is reached through the
  `initial temperature` boundary temperature model: segfault at the start of timestep 1.

The fix (`rift_plugins`, 5 files):

- The temperature plugin keeps its own `std::shared_ptr` to the manager, taken in
  `initialize()`.
- The topography plugin is initialized before the managers exist, so the composition
  plugin hands it the pointer, and itself, from its own `initialize()`.
- Both happen in the Simulator constructor, which also runs when a model resumes from a
  checkpoint. The plugins compute the same values as before.
- If the matching composition plugin is missing, the plugins now stop with an error
  message instead of reading out of bounds.

### Verification

- The unfixed plugins reproduce both crashes (coarse M1 variant, 180k DoFs).
- With the fix, timestep-0 results are bit-identical to the unfixed run up to its crash;
  the model runs several time steps; checkpoint + resume works on ASPECT `main`.
- The full-resolution M1 (2.8–3.9M DoFs, 96 MPI ranks) passes both former crash points.

### Known issue

Three manager functions the plugins call are deprecated on ASPECT `main`
(`get_active_initial_composition_conditions()`, `get_active_initial_temperature_names()`,
`get_active_heating_model_names()`). They still compile, with warnings; switch to
`Plugins::ManagerBase::get_active_plugins()` / `get_active_plugin_names()` before
upstream removes them.

### Building

Unchanged: build each plugin against the ASPECT build that loads it
(`cmake -DAspect_DIR=<ASPECT build dir> <plugin dir>`), and rebuild whenever that
ASPECT build changes. A Release-only ASPECT produces `libmy_plugin.release.so`; the prm
keeps naming `libmy_plugin.so` and ASPECT loads the matching variant.
