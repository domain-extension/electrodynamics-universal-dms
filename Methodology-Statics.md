# Methodology Statics — Electrostatics, Magnetostatics, Matter

Applies to static charge and steady current, potentials, boundary-value problems, multipoles, and fields in polarized and magnetized matter. It adds to `Methodology-Core.md` and does not repeat it.

## 1. Domain Scope and Nature

Time-independent fields. Electric: fields and potentials of charge distributions, energy, conductors, boundary-value problems, multipoles, dielectrics. Magnetic: forces on moving charges, fields of steady currents, vector potential, magnetized media. The two halves are parallel: a divergence law and a curl law for each field, a potential for each, and matter described by bound sources.

## 2. Prerequisite Structure

Order inside this shard: field of discrete and continuous sources → flux and circulation laws → potential → energy → conductors → Laplace and Poisson, uniqueness → images → separation of variables → multipoles → electric matter → Lorentz force → field of steady current → vector potential → magnetic matter.
Diagnose: line, surface, and volume integrals in the relevant coordinates; the divergence and Stokes theorems; solving simple ordinary differential equations and recognizing orthogonal function sets (for the series methods).

## 3. Teaching Methodology

- Teach the electric and magnetic cases as mirror images, then mark exactly where they differ (no free magnetic charge, the vector nature of the magnetic potential, forces that do no work).
- Build the symmetry shortcut as an argument with two parts: what direction the field must have, and on which surface its magnitude is constant. Show one case where the shortcut fails and the direct integral is needed.
- Introduce each potential method from the question it answers: images answer "what surface charge reproduces these boundary conditions", separation of variables answers "which product solutions fit the boundary shape", multipoles answer "what does a compact source look like far away".
- For matter, begin with a microscopic picture (aligned dipoles, aligned moments), then the bound-source formulas, then the auxiliary field that hides the bound sources, then the constitutive relation. Say clearly which sources each field equation counts.

## 4. Problem-Solving Methodology

- **Symmetry shortcut:** state the symmetry, deduce the field direction and which coordinates it depends on, choose the surface or loop, evaluate the enclosed source, solve for the magnitude. Check each part of the surface for whether the field is parallel, perpendicular, or constant on it.
- **Direct integration:** choose coordinates centered on the source geometry, write the source element and the separation vector in those coordinates, cancel components by symmetry, then integrate. For surface and line sources, reduce the density correctly.
- **Potential first:** for scalar sources and for most scalar-friendly geometries, integrate the potential and differentiate; for currents, the vector potential is often easier only for simple geometries.
- **Boundary-value problems:** write the equation in the region, list conditions on every boundary (potential given, or surface charge given, or condition at infinity, or regularity at the origin), then pick images or separation. In separation, apply the homogeneous conditions first to fix the separation constants, then expand the remaining condition using orthogonality.
- **Conductors:** field inside is zero in equilibrium, the surface is an equipotential, surface charge follows from the normal field jump, force per unit area follows from the average of the fields on the two sides of the surface charge.
- **Interfaces:** use the jumps of the normal and tangential components of each field; for matter, the jumps are expressed through the free surface sources.
- **Energy:** choose between charge-based and field-based expressions; do not mix self-energy of point charges into interaction energy.
- **Multipole:** compute the lowest nonvanishing moment, and note that the monopole term dominates when the net source is nonzero, otherwise the dipole, and so on.

## 5. Domain Discipline

- Conventions to declare: reference point of potential, sign convention of surface charge on conductors, which side of an interface the normal points toward.
- Principle checks: a potential method is valid only if the boundary conditions are of a uniqueness-guaranteeing type; say which type holds.
- Distinguish a conductor at fixed potential from a conductor with fixed total charge, and grounded from isolated.

## 6. Common Pitfalls and Misconception Patterns

- Image charges placed inside the region where the solution is wanted, or the image method applied where the conditions are not matched.
- Taking the energy of a charge in front of a conductor to be the full real-image interaction energy; it is half of it, because the image is not a real charge.
- Dropping a separation constant's sign choice, or expanding in the wrong function set.
- Forgetting that the net source is needed before using the monopole term; reading the dipole term as the full field of a dipole at all distances.
- Taking the field inside a polarized or magnetized object to equal the applied field, or the auxiliary field to be created by bound sources.
- Using the magnetostatic laws for a wire segment instead of a closed steady circuit without justification.
- Treating the vector potential as having physical gauge-independent values at a point.

## 7. Verification Methods

Check the field and potential against the limiting case of a point source; confirm the boundary conditions numerically on each boundary; confirm the divergence and curl of the result, or the Laplace equation inside the region; check charge conservation (the total induced charge equals the expected total); for series, test the first terms and the convergence assumption; compare energy by two expressions when both apply.
