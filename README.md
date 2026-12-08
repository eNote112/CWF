# CWF: Consolidating Weak Features in High-quality Mesh Simplification — Modified Research Version

> **Research modification of the original CWF implementation.** This repository is based on [Xrvitd/CWF](https://github.com/Xrvitd/CWF), specifically commit [`c2d6a7fe35bac171063eb77e66df9dc9eca8a2d8`](https://github.com/Xrvitd/CWF/tree/c2d6a7fe35bac171063eb77e66df9dc9eca8a2d8). It is **not** an official release by the original CWF authors.

## Overview

CWF (*Consolidating Weak Features in High-quality Mesh Simplification*) is a mesh simplification implementation developed by Rui Xu and collaborators. This fork contains modifications made while evaluating CWF on complex 3D models in a research setting, including robotic geometry. The changes primarily address build compatibility, observed failures in restricted Voronoi diagram (RVD) processing, degenerate-triangle handling, parallel accumulation, and diagnostics.

**Important:** Several changes are experimental. Successful execution on selected models does not establish general algorithmic correctness, numerical equivalence with the original implementation, or guaranteed manifold output.

## Changes from the original implementation

### 1. Windows build and dependency compatibility

- Tested a Windows x64 build with MSVC 14.44 and CMake 3.31.11.
- Used CGAL 5.6.1 rather than CGAL 6.2.1 to retain compatibility with the project's C++14 configuration.
- Configured Eigen include paths explicitly during CMake configuration.
- Used MSVC options `/EHsc` and `/FIboost/mpl/if.hpp` to address compilation issues with the tested dependencies.

**Portability note:** The local build configuration included an absolute CGAL include path (`C:/dev/CGAL-5.6.1/include`). If that path remains in `CMakeLists.txt`, replace it with a path appropriate to your machine before configuring. These adjustments are environment-specific and are not a new mesh simplification method.

### 2. RVD symbol processing (`src/Tessellation3D/Tessellation3D.cpp`)

In three locations, the branch handling face-normal indices was restricted to negative symbols:

```cpp
// Original
else
    q = -*tit - 1;

// Modified
else if (*tit < 0)
    q = -*tit - 1;
```

This prevents a zero-valued symbol from overwriting an already determined face index with `-1` in the observed failure cases. Additional bounds and index diagnostics were introduced. **This modification has not been validated for all possible RVD configurations.**

### 3. Degenerate RVD triangles (`src/CVTLike/CVT.cpp`)

A check was added before integral evaluation:

```cpp
double double_area = (b - a).cross_(c - a).length_();
if (double_area == 0.0)
{
    continue;
}
```

Triangles with **exactly zero area** are skipped, avoiding division by zero during normal computation in the observed case. Nearly degenerate triangles are not excluded. The effect on energy accuracy and final geometry has not been systematically quantified.

### 4. Parallel energy accumulation (`src/CVTLike/CVT.cpp`)

- Added OpenMP reduction for the accumulated values `lossCVT`, `loss`, and `bad_integrals`:

```cpp
#pragma omp parallel for reduction(+:lossCVT, loss, bad_integrals)
```

- Changed the configured OpenMP thread count from 30 to 16 for the tested environment.
- Added a counter for invalid integrals and reporting after the parallel loop.

Short single-thread and multithread checks produced matching reported energy and face counts at the displayed precision. **This is not a comprehensive thread-safety assessment.** Adjust the thread count to suit your system.

### 5. Diagnostics and progress reporting

- Added stage messages for model creation and computation in `MAIN/main.cpp`.
- Added exception reporting (`CWF error: ...`).
- Added RVD initialization messages and exported mesh summaries (`MESH: save=... points=... faces=...`).
- Extended selected index error messages with file/line context and relevant index values.

## Requirements

The original CWF project lists the following dependencies:

- CGAL
- Eigen3
- Boost
- libigl

The original implementation targets **C++14** and was tested by its authors on 64-bit Windows with Visual Studio 2022. This modified version was built in the following environment:

| Component | Research build |
| --- | --- |
| Operating system | Windows x64 |
| Compiler | MSVC 14.44 |
| CMake | 3.31.11 |
| C++ standard | C++14 |
| CGAL | 5.6.1 |
| Eigen, Boost, libigl | Required; exact tested versions not yet documented |
| OpenMP threads | 16 in the checked source configuration |

Other platforms and dependency combinations have not been verified for this modified version.

## Building on Windows

1. Install Visual Studio 2022 with the C++ development tools and CMake (or CMake GUI).
2. Install compatible versions of CGAL, Eigen3, Boost, and libigl. The original project recommends using [vcpkg](https://github.com/microsoft/vcpkg) for dependencies; **do not assume that the newest CGAL version is compatible with this C++14 code**.
3. If necessary, update any machine-specific dependency paths in `CMakeLists.txt` and provide Eigen's include directory in CMake configuration.
4. Configure the repository's root directory as the source directory and a separate directory (for example `build-cgal5`) as the build directory.
5. Generate a Visual Studio project using CMake, open it, select **Release**, and build `ALL_BUILD`.
6. If the tested Boost/CGAL combination requires it, configure the MSVC options `/EHsc /FIboost/mpl/if.hpp`.

These are environment-specific instructions rather than a verified clean-machine build recipe. Inspect CMake configuration output and dependency paths if configuration fails.

## Running and test data

As in the original repository, the example entry point is in `MAIN`, input data is located under `data`, and generated outputs are written under `data/LBFGSOUT`. The original repository also includes `data/LBFGSOUT/DemoOutput` for comparison.

Before building and running, inspect the input-related parameters in `MAIN/main.cpp`, including:

```cpp
int Nums = 1556011;
string file = "my_model_poisson50";
```

These are **example values from the checked research source**, not universal defaults. The selected file and point count must match the input files you actually provide. The executable used in each earlier experiment has not been independently verified against every later source edit.

In the checked source configuration, `decay = 0.95` and the maximum of 50 iterations match the original implementation; these are **not** permanent algorithmic changes introduced by this fork. A temporary `decay = 1.0` setting and an eight-iteration limit were used for separate tests, not as the final configuration.

### Input preparation used in some experiments

The following procedures were performed outside CWF and are **not implemented as part of this fork**:

- Removing exactly zero-area faces and separating complex vertices in selected input meshes.
- Inspecting or splitting edges incident to more than two faces.
- Generating initial points either by area-weighted random sampling or with Blender Geometry Nodes → Distribute Points on Faces → Poisson Disk, followed by export to the `.xyz` format expected by CWF.
- Recalculating face orientation in Blender on selected output meshes.

For reproducible comparisons, distinguish the original model, the prepared CWF input, the raw CWF output, and any postprocessed output.

## Known limitations

- Face orientation in `Remesh.obj` can be inconsistent; this fork does not contain a verified correction for final face winding.
- Some output meshes contain non-manifold edges, including edges shared by more than two faces. No validated topology-reconstruction fix is included.
- Nearby components may merge, and some surfaces may show rippling. The causes have not been conclusively identified.
- RVD symbol handling and zero-area triangle skipping are experimental workarounds, not formally validated general fixes.
- A successful short multithread run does not prove complete thread safety.
- Automatic decomposition into separate components and a parallel job queue are **not implemented**.

## Original publication and attribution

This work builds on the original CWF code by Rui Xu and collaborators. If you use this modified version in research, please cite the original CWF publication **and** identify the specific commit or release of this fork used in your experiments.

Original authors' citation (as supplied in the upstream README):

```bibtex
@misc{xu2024cwf,
  title={CWF: Consolidating Weak Features in High-quality Mesh Simplification},
  author={Rui Xu and Longdu Liu and Ningna Wang and Shuangmin Chen and Shiqing Xin and Xiaohu Guo and Zichun Zhong and Taku Komura and Wenping Wang and Changhe Tu},
  year={2024},
  eprint={2404.15661},
  archivePrefix={arXiv},
  primaryClass={cs.GR}
}
```

- Original repository: https://github.com/Xrvitd/CWF
- Upstream base commit: https://github.com/Xrvitd/CWF/tree/c2d6a7fe35bac171063eb77e66df9dc9eca8a2d8
- Modified version: **cite the exact commit or tagged release of this fork after publication**.

## License

The original CWF repository is distributed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. Preserve the upstream `LICENSE` file, existing copyright and attribution notices, and appropriate modification notices when redistributing this version. Any additional files and third-party dependencies may have their own licensing obligations.

## Reproducibility status

This README describes the modifications and environment reported for the research build. It is not a complete audit of all changed files, a validated cross-platform build guide, or a full record of the precise executable and parameters used for every experiment. For a publication-ready release, compare the complete fork against the upstream base commit, remove local build artifacts and backup files, verify the build from a clean checkout, and archive the exact configuration and inputs used for reported results.
