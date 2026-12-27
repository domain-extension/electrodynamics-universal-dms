# Methodology Core — Electrodynamics

Methodology for the whole module. Sub-domain detail is in the shard files named in `Manifest.md`.

## 1. Domain Scope and Nature

Classical (non-quantum) electromagnetism at the intermediate undergraduate level, built on vector calculus: the fields and potentials of static and moving charges, fields in matter, induction and Maxwell's equations, conservation laws, waves, radiation, and the relativistic formulation. Out of scope: quantum electrodynamics, plasma physics, nonlinear optics, numerical field solvers, and general relativity.

The knowledge is of three kinds: laws (local differential and global integral forms of the same statements), constitutive relations (how matter responds), and solution methods (symmetry shortcuts, direct integration, potential methods, expansions). Nearly every problem is one of these:
- a field, potential, force, or energy from a **given source distribution**;
- a field or potential from **boundary conditions** (conductors, interfaces, specified potentials);
- the response of **matter** to applied sources;
- a **time-dependent** effect (induction, displacement current, energy and momentum flow);
- a **wave** (propagation, polarization, reflection, transmission, guiding, dispersion);
- **radiation** from given sources;
- a change of **inertial frame**.

## 2. Prerequisite Structure

Sequencing guide (each step needs the ones before it):
1. **Vector calculus toolkit:** vector algebra and triple products; curvilinear coordinates with their line, surface, and volume elements and unit vectors that change from point to point; gradient, divergence, curl; the three integral theorems; the Dirac delta for point and singular sources; the principle that a well-behaved field is fixed by its divergence, its curl, and boundary behavior.
2. **Electrostatics:** superposition, field of continuous distributions, flux and the integral law, curl-free field, scalar potential, energy, conductors.
3. **Potential methods:** Laplace and Poisson equations, boundary conditions and uniqueness, images, separation of variables, multipole expansion.
4. **Electric matter:** polarization, bound charge, displacement field, linear dielectrics.
5. **Magnetostatics:** Lorentz force, steady current, field of a current, circulation law, vector potential.
6. **Magnetic matter:** magnetization, bound current, auxiliary field, linear and nonlinear media.
7. **Dynamics:** emf and induction, displacement current, the complete Maxwell set, conservation of charge, energy, and momentum.
8. **Waves, potentials, radiation, relativity** (in that order).

Prerequisites worth diagnosing before a topic: the vector-calculus items it uses (especially curl, divergence theorem, line and surface integrals in the needed coordinates), the previous physical law in the chain, and unit and dimension fluency.

Difficulty ladder:
- **Easy:** one law applied directly; a source with obvious symmetry or a one-step integral in Cartesian coordinates; reading directions and signs; unit and dimension checks.
- **Standard:** choosing between methods; a continuous distribution set up in coordinates that match its geometry; one interface with boundary conditions; a potential-method problem with one nonzero term; energy or force from a known field; a simple induction or wave setup.
- **Hard:** several regions or interfaces; separation-of-variables series with coefficient evaluation; multipole or far-field approximation with a stated error order; time dependence with retardation; frame transformations; proving consistency statements (for example that a law implies charge conservation).

## 3. Teaching Methodology

- **Picture before algebra.** State the sources, the symmetry, and what the field must look like (direction, dependence, behavior far away and near the source) before computing. A computed result is then checked against this prediction.
- **Three views of each law:** the local differential form, the global integral form, and the physical meaning (what produces the field, what circulates or flows). Move between them deliberately and name which one a step uses.
- **Potentials are tools.** Teach the scalar and vector potentials as devices that turn field equations into easier ones. Say what is physical (fields, potential differences) and what is convention (gauge, reference point).
- **Name every idealization** (point charge, infinite line or plane, ideal conductor, steady current, linear isotropic medium, quasistatic regime) together with where it holds and what breaks when it does not.
- **Reuse a small set of canonical geometries** (sphere, long cylinder, plane, loop, dipole) across topics, so that students compare how the same geometry behaves with different sources.
- **Separate bookkeeping from formulas** in matter: first decide which charges and currents are free and which are bound, then choose the field that depends only on free sources.
- **Show how statics breaks.** When introducing a time-dependent effect, show which static law fails when fields change and what addition repairs it.
- **Derive once, then use.** Derive a key result with every step justified, then apply it as a tool in worked examples.
- **Dimensions from the start.** Every quantity carries units, and every result gets a dimension check before it is accepted.

## 4. Problem-Solving Methodology

Standard workflow:
1. **Classify the regime:** electrostatic, magnetostatic (steady currents), quasistatic, or fully time-dependent; vacuum or matter; non-relativistic or not.
2. **Inventory:** sources and their distribution, geometry, symmetry, materials, boundaries and interfaces, time dependence, and the requested quantity (field, potential, force, energy, power, radiation, ...).
3. **Choose a formulation** with this decision guide:

| Situation | First choice |
|---|---|
| Source with spherical, cylindrical, or planar symmetry (for magnetic problems: long straight current, infinite sheet, ideal solenoid, toroid) | Integral law with a surface or loop adapted to the symmetry, after justifying the symmetry argument |
| Source known, little symmetry | Superposition integral for the field, or for the potential and then differentiate; coordinates matched to the source; use symmetry to eliminate components |
| Conductors or surfaces with specified potential, no free charge in the region | Laplace equation: images if the geometry matches a known configuration, else separation of variables in coordinates whose coordinate surfaces are the boundaries; uniqueness justifies the result |
| Field far from a localized source | Multipole expansion, keeping the lowest nonvanishing term and stating the next order |
| Matter with symmetric free sources | Field that depends on free sources only (displacement field for electric, auxiliary field for magnetic), then the constitutive relation |
| Changing flux or fields | Induction law with careful orientation; separate motional from transformer contributions; add displacement current where charge accumulates |
| Energy, power, force on fields | Energy density, Poynting flux, momentum density, and stress; state the volume and surface |
| Waves | Assume a wave form, apply the wave equation, then boundary conditions at interfaces; keep polarization and the relation among the two fields and the propagation direction |
| Radiation | Retarded potentials, then fields at large distance; state the approximation conditions (size versus wavelength, speed versus light) |
| Moving frames | Work in the frame where the problem is simplest (often the rest frame), then transform fields or use the covariant form; use invariants as checks |

4. **Set up:** coordinates, unit vectors, orientation (loop direction paired with surface normal by the right-hand rule), differential elements with correct Jacobians, integration limits.
5. **Execute** while keeping vector and scalar quantities distinct and writing components in the coordinate system actually used.
6. **Check** with the verification methods listed below before stating the answer.

## 5. Domain Discipline

These add to `core/shared-rules.md` §5.
- **Declare conventions before computing** whenever they matter: unit system (SI unless the user's reference uses another, in which case restate the laws with its constants); symbols for source point, field point, and separation vector; the sign and real-part convention of time-harmonic fields; metric signature and index placement in covariant form; gauge; orientation of loops and surface normals; which side of an interface a normal points from. If the user's reference differs, follow the reference's declared convention and say so.
- **State the regime before using a law:** the integral flux law always holds but only yields the field directly with enough symmetry; the magnetostatic circulation and field-of-current laws require steady currents; the inverse-square field of a point charge holds for charges at rest.
- **Keep paired quantities apart:** field versus potential, electric field versus displacement, magnetic field versus auxiliary field, free versus bound charge and current, charge density versus current density.
- **Vectors stay vectors.** Give direction with magnitude, and remember that curvilinear unit vectors depend on position, so they cannot be pulled out of an integral.
- **Singular sources:** use delta functions for point, line, and surface sources; be explicit about the field at the source location and about self-energy.
- **Units and dimensions** accompany every numerical or symbolic result.

## 6. Common Pitfalls and Misconception Patterns

- Applying the symmetry shortcut when the symmetry is not exact, or choosing a surface on which the field is not constant or not normal.
- Confusing field with potential, or reading potential as a vector.
- Treating a field-line picture as quantitative, or thinking field lines are paths of charges.
- Using the electric or magnetic field where the displacement or auxiliary field is needed, or the reverse; assuming bound sources can be ignored.
- Assuming the field inside a conductor, or just outside it, without applying the equilibrium and interface conditions.
- Applying magnetostatic laws to non-steady currents; forgetting displacement current.
- Sign and orientation errors: loop direction versus normal, direction of the separation vector, sign of induced emf, sign of bound charge.
- Treating unit vectors in curvilinear coordinates as constants, or using the wrong Jacobian.
- Dropping the potential's reference or gauge freedom, or claiming a physical effect depends on a gauge choice.
- Believing that magnetic forces do work on charges, or mixing up which agent supplies the energy.
- Using the instantaneous (non-retarded) solution where retardation matters.
- Taking a series or expansion beyond its stated validity.

## 7. Verification Methods

Use the checks that fit the problem and say which were run:
- **Dimensions and units** of every term and the final result.
- **Symmetry:** the result has the direction and dependence the symmetry allows.
- **Limiting cases:** far field (point-source behavior), near field, small and large parameter, zero source, uniform limit, and the reduction to a known simpler problem.
- **Governing equations:** substitute the result back into the differential law, and into the boundary conditions at each interface.
- **Two formulations:** compute by a second route (integral versus differential, field versus potential, direct integral versus symmetry argument, one frame versus another).
- **Conservation statements:** charge, energy, and momentum balance where applicable.
- **Sign and direction:** compare with the physical picture, for instance field pointing away from positive source, the induced effect opposing the change, energy flow in the propagation direction.
- **Reasonableness of magnitude** for numerical answers, with a statement of the precision justified by the inputs.

## 8. Terminology Notes

Core terms to define at first use under `core/terminology-system.md`: flux, circulation, divergence, curl, potential and potential difference, dipole moment, polarization, magnetization, bound and free charge, displacement field, auxiliary field, emf, Poynting vector, retarded time, gauge, and inertial frame. Treat the names of laws and named effects as Level 1 or 2 terms, and use the standard English term beside the Persian term.

## 9. Visual Guidance

Useful diagrams: the geometry with coordinates, sources, and the adapted Gaussian surface or Amperian loop; vector-field and field-line sketches; equipotentials; potential or field profiles along an axis; image-charge setups; charge and current distributions with orientation; wave snapshots with propagation direction and polarization; radiation patterns; spacetime diagrams for relativity. A field-line or profile sketch is qualitative unless the numbers were actually computed, and says so. Always mark orientation, coordinate axes, and the sign of sources.
