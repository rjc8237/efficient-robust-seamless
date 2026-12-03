# Efficient and Robust Seamless Parmaterization

<strong>Ryan Capouellez<sup>1</sup>, Alisher Aikyn<sup>1</sup>, Denis Zorin<sup>1</sup></strong>

<small><sup>1</sup>New York University</small>

An implementation of [Efficient and Robust Seamless Parametrization](https://dl.acm.org/doi/10.1145/3842536).

![Challenging parametrizations](media/2026-scalable-teaser.jpg)

### Overview

This method generates an approximately isometric seamless parameterization of an input triangle mesh. This high quality parametrization is suitable for key tasks in geometry processing, such as, e.g., high quality quad mesh extraction.

This approach builds on the robust Penner-coordinate pipeline to enable scaling to large meshes with millions of faces, such as the highly detailed meshes produced by a 3D scanner, using a multiscale framework. Using a robust fine-to-coarse mapping, we (1) fit a cross-field on a mid-scale mesh and (2) solve for an initial feasible seamless parametrization on a coarse-scale mesh. The initial parametrization is then improved with a scalable optimization, while maintaining seamless constraints.

Retriangulation is often necessary to satisfy seamless constraints, so the initial mesh is intrinsically refined to produce an output mesh with a compatible parameterization.

## Installation

To install this project on a Unix-based system, use the following standard CMake build procedure:

```bash
git clone --recurse-submodules https://github.com/rjc8237/efficient-robust-seamless.git
cd efficient-robust-seamless
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j 4
```

## Usage

The core parameterization method is `bin/parametrize_scalable`. This executable takes the following arguments:

|flag | description| default|
| --- | --- | --- |
|`--mesh` | mesh to parametrize (supports `.obj` and PennerLib generated `.h5` mesh) | `none`|
|`--use_field` | use field from file (supports `.ffield` and PennerLib generated `.h5` mesh with same base name as the mesh) | `false`|
|`--output` | output directory for parameterized mesh | `./`|
|`--symdir_json` | json specification for the optimization | `symdir.json` |
|`--show_parameterization` | open viewer to see parameterization | `false`|

The input mesh must be a manifold surface with a single connected component.

### Library

Penner coordinates are global coordinates on the space of metrics on intrinsic meshes with a fixed vertex set and topology, but varying connectivity. These coordinates are a natural fit for many constrained parametrization problems, and they underly the recent advances in robust parametrization with cone angle, seamless, and feature-alignment constraints. 

To encourage future work in this direction, we provide an independent library containing the data structures and methods for Penner coordinates at [geometryprocessing/penner-optimization](https://github.com/geometryprocessing/penner-optimization).

## Citation

```
@article{capouellez2026efficient,
author = {Capouellez, Ryan and Aikyn, Alisher and Zorin, Denis},
title = {Efficient and Robust Seamless Parametrization},
year = {2026},
issue_date = {December 2026},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
volume = {45},
number = {6},
issn = {0730-0301},
url = {https://doi.org/10.1145/3842536},
doi = {10.1145/3842536},
journal = {ACM Trans. Graph.},
month = nov,
articleno = {251},
numpages = {21},
keywords = {parametrization, seamless, cross-field, multiscale, hierarchical, discrete metrics, intrinsic triangulation, penner coordinates, quadrangulation}
}
```
