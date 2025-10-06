# RadauTruth.jl

RadauTruth.jl is an **experimental high-precision ordinary differential equation (ODE) solver** designed to approach what can be considered a *numerical truth* — a reference solution computed with extremely high precision and minimal numerical error.  
It serves as a benchmarking and validation tool for testing ODE solvers, numerical stiffness handling, and error growth at the limits of floating-point precision.

---

## Project Status

RadauTruth.jl is currently **under active development**.  
Core solver modules, documentation, and benchmark suites are being finalized and will be released progressively.  
The repository is public for transparency and to track development milestones.

---

## Overview

While most solvers emphasize efficiency and adaptive step control, **RadauTruth.jl** prioritizes *accuracy and reproducibility*.  
By combining fixed-step implicit integration with arbitrary-precision arithmetic, it aims to compute ODE solutions that serve as near-analytical references for comparison.

The library is intended for researchers, developers, and students who need:

- Reference solutions for benchmarking solvers  
- Numerical validation of stiff and nonstiff systems  
- Controlled experiments in convergence and precision behavior  

---

## Core Methodology

RadauTruth.jl uses a **hybrid predictor–corrector scheme** at extremely high floating-point precision:

1. **Predictor: Feagin 14-Stage Explicit Runge–Kutta**  
   Provides a high-order initial estimate of the solution at each step.  

2. **Corrector: Custom 8-Stage Implicit Radau IIA Scheme**  
   Derived directly from Gaussian quadrature nodes and weights.  
   This Radau variant is **A-stable, L-stable, and stiff-accurate**, making it suitable for both stiff and nonstiff ODE systems.  

3. **Arbitrary Precision Arithmetic**  
   All computations are performed using `BigFloat` and `ArbNumerics.jl` with configurable precision (typically 64–256 bits, extendable to 100+ decimal digits).  

4. **Fixed-Step Integration**  
   By avoiding adaptive timestepping, RadauTruth.jl isolates pure truncation behavior and enables exact convergence studies.  

---

## Example (planned)

```julia
using RadauTruth

f(t, y) = -y^3 + sin(t)
y0 = 1.0
tspan = (0.0, 10.0)

solver = RadauTruthSolver(order = 8, precision = 128, dt = 1e-3)
t, y = solve(solver, f, y0, tspan)
````

Output will include:

* Time array `t`
* Solution array `y`
* Optional error diagnostics and convergence reports

---

## Planned Features

* High-precision Feagin14 + Radau8 integration core
* Adjustable arbitrary precision (`BigFloat` or Arb)
* Benchmark utilities for comparison against other solvers (OrdinaryDiffEq.jl, SciPy, MATLAB, etc.)
* Built-in test problems (Van der Pol, Lorenz, Robertson, Logistic, etc.)
* CSV and JSON export of reference trajectories
* Integration into the *ODEForge* ecosystem as a reference standard

---

## Numerical Philosophy

RadauTruth.jl is not designed for speed — it is designed for **truth**.
Its purpose is to approach the mathematical reality of an ODE with such precision that the computed trajectory can serve as a practical stand-in for the analytic solution.

Each step represents an iterative convergence toward the limit of numerical stability and precision.
In this sense, the library is less about simulation and more about *numerical introspection*: exploring when, how, and why a method truly converges.

---

## Development Roadmap

| Phase | Description                                        | Target        |
| ----- | -------------------------------------------------- | ------------- |
| 1     | Core RK–Radau solver structure                     | October 2025  |
| 2     | Benchmark problems and validation suite            | November 2025 |
| 3     | Documentation and tutorial notebooks               | December 2025 |
| 4     | Integration with ODEForge and MethodForge backends | Early 2026    |

---

## Example Applications (planned)

* Generating “true” solutions for solver comparison in DifferentialEquations.jl
* Investigating stiffness and convergence rates under arbitrary precision
* Testing floating-point stability of implicit integration
* Studying limit behavior of solvers as truncation error → 0

---

## Dependencies (planned)

* Julia ≥ 1.10
* ArbNumerics.jl or DecFP.jl for arbitrary precision
* LinearSolve.jl for implicit system solving
* QuadGK.jl for internal Gaussian quadrature validation

---

## License

MIT License — free for academic, research, and educational use.

---

## Citation

Sreeram Shankar (2025). *RadauTruth.jl: High-Precision Hybrid Radau–Runge–Kutta Solver for Numerical Truth Benchmarking.* GitHub repository.

---

## Summary

RadauTruth.jl is a work-in-progress experimental solver exploring the boundary between numerical approximation and mathematical exactness.
It seeks to quantify what it means for a computed trajectory to be “true” in the numerical sense — and to make that truth reproducible, measurable, and open.

