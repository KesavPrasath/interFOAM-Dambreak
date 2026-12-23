# Dam break with an obstacle: mesh study in OpenFOAM

Two-phase (water/air) dam-break simulation with `interFoam`, run for three initial water levels and six mesh resolutions to see how far the result depends on the mesh.

Three-person course project, *Numerical Simulation in Explosion Protection*, Otto von Guericke University Magdeburg, January 2024.

## Setup
| | |
|---|---|
| Domain | 4 m × 4 m, one cell deep, open top |
| Obstacle | 0.2 m wide, 0.5 m high, starting at x = 2 m |
| Water column | 1 m wide; 1, 1.5 or 2 m high |
| Solver | `interFoam` (finite volume, PISO), OpenFOAM 8 |
| Interface | Volume of Fluid |
| Turbulence | RANS, k-ε |
| Simulated time | 5 s, adjustable time step, max. Courant number 1 |

## Results
Speed at the sampling point (1, 0.1, 0) m, in m/s:

| Cells | 1 m level | 1.5 m level | 2 m level | Run time |
|---:|---:|---:|---:|---:|
| 472 | 0.127 | 0.903 | 0.885 | 21 s |
| 2,268 | 1.201 | 1.037 | 0.984 | 80 s |
| 9,072 | 1.185 | 0.990 | 0.915 | 340 s |
| 20,412 | 1.206 | 1.012 | 0.933 | 711 s |
| 36,288 | 1.200 | 0.996 | 0.917 | 2,191 s |
| 56,700 | 1.190 | 0.987 | 0.911 | 3,817 s |

- The coarsest mesh is unusable at the 1 m level: its speed is about a tenth of the value on every finer mesh.
- From 36,288 to 56,700 cells the speed changes by less than 1% at all three levels, for about 1.7 times the run time.
- That is not proof of mesh independence. One extra run at the 2 m level with 226,800 cells gave 0.944 m/s, 3.7% above the 56,700-cell value.
- The results were not compared with experiments.

All sampled values are in [`results/mesh_study.csv`](results/mesh_study.csv).

## Files
| Path | Contents |
|---|---|
| `system/blockMeshDict` | Geometry and the coarsest mesh (472 cells) |
| `system/controlDict` | Time control and output |
| `system/setFieldsDict.1m`, `.1.5m`, `.2m` | Initial water column for each level |
| `results/` | Sampled values and run times |

## Running it
This repository holds only the files changed for the study. The other case files (`0/`, `constant/`, `fvSchemes`, `fvSolution`) are not included, so start from a RANS `damBreak` tutorial case shipped with OpenFOAM and copy these over it.

```bash
cp system/setFieldsDict.2m system/setFieldsDict   # choose the water level
blockMesh
setFields
interFoam
```

For a finer mesh, raise the cell counts in the `blocks` section of `blockMeshDict`.

**Known issue:** in `blockMeshDict`, vertex 7 is `(4 0.3 0)` while its partner on the back face, vertex 19, is `(4 0.5 0.1)`, so the cells at the right wall are slightly skewed. The file is kept as it was used; set vertex 7 to `(4 0.5 0)` for a straight mesh.

## Author
Kesav Prasath Ramasamy Subramanian · [LinkedIn](https://linkedin.com/in/kesavrs) · [Portfolio](https://kesavprasath.github.io)
