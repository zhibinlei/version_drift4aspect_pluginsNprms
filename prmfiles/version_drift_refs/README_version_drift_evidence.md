# Version-drift evidence for `M1.wide-nosp1Myr.prm` (ASPECT 2.3.0-pre → 3.1.0-pre, FastScape 2.9.0)

Each change made to `M1.wide-nosp.prm` (original, 2.x) to produce `M1.wide-nosp1Myr.prm` (fixed, 3.x)
is justified below against **(A)** the authoritative ASPECT source that declares the parameter, and
**(B)** a real working 3.x reference `.prm` shipped with this ASPECT (copied into this folder).

Source paths are relative to `aspect/`. Reference prms in this folder are verbatim copies of files
under `aspect/tests/` and `aspect/cookbooks/` on this machine (ASPECT 3.1.0-pre, main @ 2269666ef).

| # | Old (2.x)                          | New (3.x)                                                | Source declaration (A)                                  | Reference prm (B)                          |
|---|------------------------------------|----------------------------------------------------------|---------------------------------------------------------|--------------------------------------------|
| 1 | `Maximum timestep`                 | `Maximum timestep length`                                | `source/mesh_deformation/fastscape.cc:1727`             | `ref_fastscape_1.prm:80`                   |
| 2 | `Number of steps`                  | `Number of fastscape timesteps per aspect timestep`      | `source/mesh_deformation/fastscape.cc:1723`             | `ref_fastscape_1.prm:72`                   |
| 3 | `Surface resolution`               | `Maximum surface refinement level`                       | `source/mesh_deformation/fastscape.cc:1744`             | `ref_fastscape_1.prm:61`                   |
| 4 | `Resolution difference`            | `Surface refinement difference`                          | `source/mesh_deformation/fastscape.cc:1747`             | `ref_fastscape_1.prm` (Erosional subsec)   |
| 5 | `Sediment rain`                    | `Sediment rain rates`                                    | `source/mesh_deformation/fastscape.cc:1766`             | —                                          |
| 6 | `Sediment rain intervals`          | `Sediment rain time intervals`                           | `source/mesh_deformation/fastscape.cc:1771`             | —                                          |
| 7 | `Use velocities = true`            | REMOVED (now internal: `Uplift and advect with fastscape`)| `source/mesh_deformation/fastscape.cc:1760` (no `Use velocities` anywhere) | `ref_fastscape_1.prm`     |
| 8 | `Bottom` / `Top` (boundary cond.)  | `Front` / `Back`                                         | `source/mesh_deformation/fastscape.cc:1785,1791`        | `ref_fastscape_1.prm:91-95`                |
| 9 | `Shale *` (porosity/e-folding/transport) | `Silt *`                                           | `source/mesh_deformation/fastscape.cc:1949,1955,1967`   | `ref_fastscape_silt_sand.prm:22-29`        |
|10 | `Sand-shale ratio = 1`             | `Silt fraction = 0.5`  (= silt/(sand+silt) = 1/(1+1))    | `source/mesh_deformation/fastscape.cc:1958`             | `ref_fastscape_silt_sand.prm:5` (comment)  |
|11 | `Surface stabilization theta` (bare)| nested `subsection Free surface / Free surface stabilization theta` | `source/mesh_deformation/interface.cc:397` | `ref_free_surface_nesting.prm:41-43`       |
|12 | (no field types)                   | `set Types of fields = generic, strain, ..., chemical composition` | `source/simulator/parameters.cc:1354`       | `ref_field_types_and_particles.prm:115`    |
|13 | Visco Plastic `Reference temperature` + `Reference viscosity` | REMOVED              | NOT declared in `source/material_model/visco_plastic.cc` (grep empty) | —                |
|14 | Particles all under `Postprocess/Particles` | generator/properties → top-level `subsection Particles`; `Number of particles` → Generator/Uniform box; only output keys stay under Postprocess | `source/particle/...` | `ref_field_types_and_particles.prm:322` |
|15 | Visualization `viscosity`, `density` as standalone vars | emitted via `material properties` plugin (`set List of material properties = viscosity, density`) | `source/postprocess/visualization/material_properties.cc` | `tests/prescribed_field.prm` |
|16 | `Boundary composition model` / `set Model name = initial composition` | `set List of model names = initial composition` | removed on `main` (`422471492`, 2026-07-26; changelog `20260807_glerum`) | — |
|17 | Minimum refinement function `if(y>199.9e3, 4, 0)` (surface cells) | `if(y>199e3, 4, 0)` | behaviour change, not a rename: evaluated at the cell center since ASPECT 2.4 (`68b2cde41`), at the vertices before | — |

## Notes
- **#16, #17** were found when the full-resolution M1 first ran past timestep 0 on current
  `main` (`efe7fc017`), after the plugin fix in branch v1.1; see `PORT_NOTES.md` (v1.2). #17
  matters for all 13 prm files: with the old condition the surface coarsens and FastScape
  aborts at timestep 1 ("The FastScape mesh is missing data").
- **#10 (Silt fraction):** the original `Sand-shale ratio = 1` means a 1:1 sand:shale mix. The 3.x
  parameter `Silt fraction` is defined as silt / (sand + silt), so 1:1 → 0.5. Physically equivalent.
- **#12 (`sediment_age` → `generic`):** FastScape asserts the `sediment_age` field is NOT a
  "chemical composition" (it must not feed the material model). Typing it `generic` satisfies that
  assert; the remaining fields keep ASPECT's default deduction (strain fields → `strain`, the rest →
  `chemical composition`), so material behaviour is unchanged.
- **Caveat:** FastScape 2.9.0 here vs commit `18f2588` in the paper — parameter *names* map cleanly
  and values are preserved, but marine/erosional physics may not be bit-identical. Sanity-check
  against the published figures for strict reproduction.
