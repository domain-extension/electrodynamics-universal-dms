# Module Manifest — Electrodynamics

- **Module:** Electrodynamics
- **Contract:** learning-module/1
- **Domain:** Classical electromagnetism at the intermediate undergraduate level, based on vector calculus: electrostatics and magnetostatics, potential methods, fields in matter, induction and Maxwell's equations, conservation laws, waves, radiation, and the relativistic formulation; it does not cover quantum electrodynamics, plasma physics, nonlinear optics, or numerical field solvers.

## Shards

| Shard | Covers |
|---|---|
| Statics | Static charge and steady current: fields and potentials of sources, energy, conductors, Laplace and Poisson problems, images, separation of variables, multipoles, and electric and magnetic matter |
| Dynamics | Induction, displacement current, the complete Maxwell set, charge, energy, and momentum conservation, and electromagnetic waves in vacuum, matter, and guides |
| RadiationRelativity | Potential formulation with retardation, radiation from sources, and relativistic and covariant electrodynamics |

## Files

| File | Kind | Shard | Purpose | Load When |
|---|---|---|---|---|
| `Methodology-Core.md` | Methodology | — | Domain scope, sequencing and difficulty ladder, teaching and problem-solving methodology, discipline, pitfalls, verification | Any educational work in this module |
| `Methodology-Statics.md` | Methodology | Statics | Methodology for static fields, boundary-value problems, and matter | The topic falls under Statics |
| `Methodology-Dynamics.md` | Methodology | Dynamics | Methodology for induction, Maxwell's equations, conservation laws, and waves | The topic falls under Dynamics |
| `Methodology-RadiationRelativity.md` | Methodology | RadiationRelativity | Methodology for retardation, radiation, and relativity | The topic falls under RadiationRelativity |
| `Extension-Tutor.md` | Extension | — | Diagnostic tasks, notation, pitfalls, error classes, checks, and reminders for Tutor | `/mode:tutor` is active |
| `Extension-Quiz.md` | Extension | — | Question types, difficulty calibration, and checks for Quiz | `/mode:quiz` is active |
| `Extension-Problem.md` | Extension | — | Problem inspection, theory focus, misconceptions, and checks for Problem | `/mode:problem` is active |
| `Extension-ProblemSolve.md` | Extension | — | Problem inspection, method selection, and checks for direct solving | `/mode:problem:solve` is active |
| `Extension-Review.md` | Extension | — | Grouping and preserved details for Review | `/mode:review` is active |
| `Capability-VisualSchema.json` | Capability | — | Electrodynamics diagram vocabulary that narrows the General fallback-visual schema | A Tier C fallback visual is authored |
| `Capability-Elegance.md` | Capability | — | Structural levers, shortcut preconditions, traps, and conventions of electromagnetism | Elegance is on and the reply solves, derives, checks, proves, or explains |
| `Capability-Elegance-Cases.md` | Capability | — | Worked comparisons of methods on electromagnetism problems | Elegance is on and methods are compared or a worked comparison is asked for |
