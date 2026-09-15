# Port notes

Per-branch notes on porting the Lei et al. (2026, EPSL 120073) plugins and parameter
files to current ASPECT: which software versions each branch was tested with, what was
adapted, and why. The commit messages carry the same reasoning in more detail.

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
