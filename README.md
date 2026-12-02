# Trilinos: A Detailed Overview

Trilinos is an open-source collection of C++ software packages for building high-performance scientific applications. It is developed primarily at Sandia National Laboratories and released under the permissive BSD license. Its central idea is that a large simulation code should not have to reinvent linear algebra, solvers, preconditioners, nonlinear iteration, automatic differentiation, or parallel data distribution. Instead, it composes these capabilities from a shared set of interoperable libraries that scale from a laptop to the largest supercomputers.

The name is a play on "trillions" (the scale of problems it targets) and "linear" (its linear algebra roots). Trilinos is not a single monolithic library. It is a framework of more than fifty packages, each with a focused responsibility, that can be used individually or together.

## Purpose and Design Philosophy

Scientific codes that model fluid flow, structural mechanics, circuits, plasma physics, or materials typically reduce a physical problem to a large sparse system of equations, often nonlinear and time-dependent. Solving those systems efficiently on distributed-memory machines is difficult and tedious to get right. Trilinos addresses this by providing:

- **Reusable numerical kernels** for vectors, matrices, and graphs distributed across processes.
- **Solvers and preconditioners** that are algorithmically strong and tuned for parallel execution.
- **Abstract interfaces** that let an application swap solvers, preconditioners, or linear algebra backends without rewriting its physics code.
- **Support tooling** for parameter management, testing, timing, and build configuration.

Several design principles run through the whole framework:

**Generic programming through templates.** Many Trilinos classes are templated on the scalar type, local and global index types, and the execution node. This allows the same algorithm to run in single precision, double precision, or with automatic differentiation types, and to target different hardware without duplicating code.

**Separation of interface and implementation.** Packages communicate through abstract interfaces rather than concrete types wherever possible. The Thyra and Xpetra layers are examples: they let a solver written once operate on different underlying linear algebra implementations.

**Runtime configuration.** Solver and preconditioner choices are typically expressed as parameter lists (XML or YAML) rather than hard-coded in C++. This makes it possible to experiment with numerical strategies without recompiling, which is valuable in research and in production tuning.

**Performance portability.** Modern Trilinos is built on Kokkos, which abstracts parallel execution and memory spaces so that the same code can run on multicore CPUs, NVIDIA, AMD, or Intel GPUs.

## Major Packages

The following is a guided tour of the packages most users encounter.

### Linear Algebra Foundation

**Tpetra** is the current core distributed linear algebra package. It provides distributed maps, vectors, multivectors, sparse graphs, and sparse matrices. Its templated design and Kokkos-based storage make it the preferred choice for new development, especially on GPU-based systems.

**Epetra** is the earlier generation of the distributed linear algebra library. It is restricted to double precision and CPU execution, and it remains widely used in legacy applications. New development is generally directed toward Tpetra.

**Xpetra** provides a common interface over both Epetra and Tpetra. It allows packages such as MueLu to support both backends with a single codebase, easing migration.

**Kokkos** and **KokkosKernels** supply the performance-portable parallel primitives (parallel_for, parallel_reduce, views for multidimensional arrays with memory-space awareness) and optimized sparse and dense kernels such as SpMV, SpGEMM, and dense BLAS-like operations.

### Iterative Solvers

**Belos** implements a broad family of Krylov subspace methods, including GMRES, block GMRES, conjugate gradients, BiCGStab, and recycling variants. For a linear system $A x = b$, a Krylov method like GMRES builds an approximation $x_k$ from the Krylov subspace $\mathcal{K}_k(A, r_0)$ by minimizing the residual norm

$$
\| b - A x_k \|_2 = \min_{x \in x_0 + \mathcal{K}_k(A, r_0)} \| b - A x \|_2 .
$$

Belos is designed around a linear problem abstraction that separates the operator, the preconditioner, and the solver manager, so each can be changed independently.

### Preconditioners and Multigrid

**Ifpack2** provides algebraic preconditioners such as incomplete factorizations (ILU variants), relaxation methods (Jacobi, Gauss-Seidel, symmetric Gauss-Seidel), polynomial preconditioners (Chebyshev), and additive Schwarz domain decomposition.

**MueLu** is an algebraic multigrid (AMG) framework. It builds a hierarchy of coarse operators from the fine-level matrix alone, which makes it applicable to many problems without geometric information. MueLu supports smoothed aggregation, classical AMG, and a large set of configurable transfer operators, smoothers, and coarse solvers. It is one of the most heavily used components for elliptic problems at scale.

**ShyLU** and related packages provide hybrid direct-iterative approaches for problems where pure iterative methods struggle.

### Direct Solvers

**Amesos2** offers a unified interface to third-party sparse direct solvers, including SuperLU, KLU2, Basker, Cholmod, MUMPS, and others. Application code can switch between direct solvers through a parameter list.

### Nonlinear and Continuation Methods

**NOX** is the nonlinear solver package. It implements Newton's method with line search, trust region, and Anderson acceleration strategies, and it works with Jacobians supplied by the user or computed by finite differences or automatic differentiation.

**LOCA** extends NOX to bifurcation analysis, parameter continuation, and stability tracking, which are needed for problems such as buckling, pattern formation, or multiple steady states.

**Rythmos** provides time integration for ordinary differential and differential-algebraic equations, including implicit backward differentiation formulas and related methods.

### Eigenvalue Problems

**Anasazi** provides eigensolvers for large sparse problems, including Block Krylov-Schur, Locally Optimal Block Preconditioned Conjugate Gradient (LOBPCG), and Jacobi-Davidson variants. These are used in stability analysis, vibration modes, and electronic structure.

### Automatic Differentiation and Uncertainty Quantification

**Sacado** supplies automatic differentiation through forward mode (Fad types), reverse mode, and Taylor-series arithmetic. Because it is templated, the same physics code can compute residuals, Jacobians, and sensitivities by changing the scalar type. This is one of Trilinos' most distinctive capabilities.

**Stokhos** implements polynomial chaos and stochastic Galerkin methods for uncertainty quantification, and it leverages Sacado's differentiation machinery.

### Finite Element and Assembly Infrastructure

**Intrepid2** provides finite element basis functions, cubature rules, and cell-level operations on Kokkos, suitable for assembly on heterogeneous hardware.

**Panzer** is a finite element assembly framework built on Phalanx, which manages field evaluation as a directed acyclic graph. Panzer connects physics models to the linear and nonlinear solvers.

**Phalanx** is the dependency-graph engine underlying field evaluation in Panzer and related codes.

### Abstraction and Strategy Layers

**Thyra** defines abstract interfaces for vector spaces, linear operators, and linear solvers. It allows solvers to be written against abstractions rather than specific backends.

**Stratimikos** provides a single entry point for selecting linear solver and preconditioner strategies from a parameter list, using Thyra underneath.

### Utilities and Infrastructure

**Teuchos** is the foundational utility package. It supplies parameter lists, reference-counted smart pointers (RCP), BLAS and LAPACK wrappers, timers and TimeMonitor for performance profiling, and XML and YAML I/O for configuration. Nearly every other package depends on it.

**Shards** provides cell topology definitions used by finite element tools.

**Zoltan2** offers graph and geometric partitioning and dynamic load balancing, essential for keeping distributed workloads even as meshes adapt.

**Isorropia** provides related partitioning and redistribution utilities for Epetra-based codes.

## Build System and Software Engineering Practices

Trilinos uses **CMake** as its build system, extended by **TriBITS**, a framework developed for the project that manages package dependencies, enables or disables individual packages, handles testing through CTest and CDash, and supports release management. A typical configuration selects which packages to enable:

```bash
cmake -DTrilinos_ENABLE_Tpetra=ON \
      -DTrilinos_ENABLE_Belos=ON \
      -DTrilinos_ENABLE_MueLu=ON \
      -DTrilinos_ENABLE_Kokkos=ON \
      -DKokkos_ENABLE_OPENMP=ON \
      -DCMAKE_INSTALL_PREFIX=/opt/trilinos \
      /path/to/Trilinos
make -j install
```

Downstream applications find the installed framework through CMake's `find_package(Trilinos)`, which exposes the enabled packages and their include paths and libraries. Because TriBITS tracks dependencies, enabling one package automatically enables the packages it requires.

The project maintains extensive regression testing across many platforms and compilers, with continuous integration covering serial and MPI builds, threaded and GPU backends, and different precision configurations. Documentation is generated with Doxygen and maintained in the project's developer guides and per-package pages.

## Parallel Computing Model

Trilinos is built for distributed-memory parallelism using MPI. Data is partitioned through **maps** that describe which global indices each process owns. Operations such as matrix-vector products require communication of ghost (overlap) entries, which Tpetra and Epetra manage through import and export objects. Shared-memory parallelism is handled through Kokkos, which can use OpenMP, Pthreads, CUDA, HIP, or SYCL depending on how it is built.

This two-level model (MPI across nodes, Kokkos within a node) is the standard pattern for scaling Trilinos applications. The choice of local and global ordinal types (for example, 32-bit local indices with 64-bit global indices) affects memory footprint and is a common tuning decision for very large problems.

## Typical Usage Pattern

A simulation code built on Trilinos usually follows a recognizable structure:

1. **Define the distribution.** Create a Tpetra map describing how unknowns are split across MPI ranks.
2. **Assemble the system.** Build the Jacobian and residual, often through Panzer or the application's own assembly code, using Sacado for derivatives if needed.
3. **Configure the solver.** Describe the solver stack in a parameter list: for example, GMRES from Belos with an AMG preconditioner from MueLu, or a Newton iteration from NOX wrapping that linear solver.
4. **Solve and monitor.** Run the nonlinear or linear solve, collect timing data with TimeMonitor, and read convergence diagnostics.
5. **Iterate on strategy.** Adjust the parameter list to try different preconditioners or tolerances without touching the physics code.

Because each step is separated, teams can change the numerical method or hardware target while keeping the physics model stable.

## Applications and Ecosystem

Trilinos underpins a substantial portion of Sandia's simulation portfolio and has been adopted by numerous national laboratory codes and external research and industrial projects. Applications span structural and solid mechanics, fluid dynamics, circuit simulation, plasma physics, climate and land-ice modeling, and uncertainty quantification workflows. Several open-source finite element and multiphysics projects integrate Trilinos as a solver or linear algebra backend, which broadens its reach beyond its home institution.

## Strengths

- Mature, well-tested algorithms covering the full path from assembly to solution.
- Strong multigrid and Krylov solver offerings suitable for very large systems.
- Templated design that supports mixed precision and automatic differentiation.
- Clear migration path toward performance portability on GPUs through Kokkos.
- Modular structure: applications can adopt only the packages they need.
- Long-term development with a stable governance and release process.

## Limitations and Challenges

- **Learning curve.** The breadth of packages, the reliance on templates, and the interplay between Teuchos parameter lists and class interfaces make Trilinos demanding for newcomers.
- **Compilation cost.** Heavily templated code produces long compile times, and large builds can take considerable time and memory.
- **Legacy and migration.** Codes built on Epetra face a transition to Tpetra and Xpetra, which involves API changes and some performance tuning.
- **Documentation spread.** Information is distributed across per-package documentation, developer guides, and examples, so finding authoritative guidance can take effort.
- **Dependency management.** Achieving a consistent configuration with external libraries (MPI, BLAS/LAPACK, direct solvers, GPU toolkits) requires care.

## Summary

Trilinos is a comprehensive, modular C++ framework for solving the large sparse linear and nonlinear systems at the heart of scientific simulation. Its strengths lie in scalable distributed linear algebra, powerful Krylov and multigrid solvers, automatic differentiation, and performance portability across modern hardware. Its design, built on templates, abstract interfaces, and runtime configuration, lets application developers focus on physics and numerical strategy while relying on a shared, well-tested numerical foundation. For teams building high-performance scientific software, it remains one of the most complete options available, provided they are prepared for its complexity and the effort of a disciplined build and configuration process.
