# Capability — Elegance (Electrodynamics)

Used only when the General Skill's Elegance setting is on. It adds field-specific rules to `elegance/method.md` and `elegance/presentation.md` of the General Skill and takes the place of a general field file for electromagnetism. Correctness, the active reference and its conventions, and the mode's structure always come first.

## Structural Levers

Each lever is worth using only when its stated feature is present in the problem.

| Approach | Example | Why it can be elegant | Where it stops working |
| --- | --- | --- | --- |
| Gauss's and Ampère's laws with symmetry | Field of a sphere, long wire, solenoid | An integral equation becomes one line of algebra | Without enough symmetry the law stays true but does not determine the field |
| Potentials | Solve for V or A, then differentiate | One scalar replaces three components in electrostatics | Gauge choice and boundary conditions on A can be awkward |
| Uniqueness theorem and images | Point charge near a grounded plane or sphere | A guess that meets the boundary conditions is the answer | Only special geometries |
| Separation of variables | Conducting sphere in a uniform field | Coordinates fit the boundary; only one or two modes survive | Needs a separable coordinate system |
| Green's functions and reciprocity | Charge induced on plates by a point charge | One solved problem answers another | Finding the Green's function may be the whole difficulty |
| Multipole expansion | Far field of a charge cluster | Organises the answer by rate of decay | Poor or divergent near the sources |
| Maxwell in tensor or differential-form language | dF = 0 and d⋆F = ⋆J, up to units and signs | Exhibits Lorentz covariance and charge conservation | Costs prerequisites; boundary problems are often easier in vector form |
| Vector calculus theorems | Wave equation from the curl equations | Light appears as a consequence of the field equations | Assumes suitable smoothness and material model |
| Conformal mapping | Two-dimensional Laplace problems near edges | A hard boundary becomes an easy one | Essentially two-dimensional |

- **Method of images.** With uniqueness it turns a boundary problem into a few point sources. Its strength is the uniqueness theorem that licenses the guess, so state that theorem's role.
- **Variational bounds.** Any admissible trial potential gives a capacitance no smaller than the true one, so a rough guess yields a controlled bound.
- **Reciprocity.** When only a total charge or potential is wanted, one auxiliary problem on the same conductors can answer it without solving the real field.
- **Choosing the law.** Gauss's law when symmetry fixes the field's direction and magnitude; superposition integrals when it does not; potentials when the boundary data are on potentials.

## Technique Preconditions

For each shortcut: the condition, and what goes wrong without it. Verify the condition in the text of the answer (a clause is enough).

- **Gauss's law shortcut for $\mathbf E$.** The law itself is always true; the shortcut (pull $E$ out of the integral) needs a symmetry of the *charge distribution* (spherical, cylindrical, planar) that makes the direction and magnitude of $\mathbf E$ constant on the surface. A charged disc or a finite cylinder near its ends does not qualify. Same for Ampère's law and the Amperian loop.
- **Image charges.** Rest on the uniqueness theorem: the images must sit *outside* the region where the potential is wanted, and the combined potential must satisfy the original boundary conditions on the boundary and the right behaviour at infinity. The image charge is not the induced charge on the surface, and the energy of a real charge near a grounded conductor is **half** the energy of the charge–image pair: for a charge $q$ at distance $d$ from a grounded plane, $W=-\frac{q^2}{16\pi\varepsilon_0 d}$, not $-\frac{q^2}{8\pi\varepsilon_0 d}$.
- **Superposition of fields or potentials.** Needs linearity (vacuum, linear media). Fields, potentials and forces add; quantities quadratic in the field do not: the stored energy $W=\tfrac12\int\varepsilon_0E^2\,d\tau$ of two sources is not the sum of their separate energies, because of the cross term.
- **Multipole expansion.** Converges only outside the smallest sphere that encloses all the charge.
- **Potentials with sources extending to infinity.** The zero of potential cannot be placed at infinity (infinite line charge, infinite plane); choose and state a reference.
- **Divergence theorem with a singular field.** $\nabla\cdot(\hat r/r^2)=0$ for $r\ne0$ but $4\pi\delta^3(\mathbf r)$ in the distributional sense; surfaces enclosing the origin must include it.
- **Interface conditions.** $E_\parallel$ continuous, $D_\perp$ jumps by the free surface charge, $B_\perp$ continuous, $H_\parallel$ jumps by the free surface current. Use them rather than a remembered shortcut.
- **Uniqueness.** The solution is fixed by the source distribution together with complete boundary data (potential on every boundary, or normal derivative, or total charge on each conductor) and the behaviour at infinity. A candidate that satisfies only part of the data is not the solution.
- **Separation of variables.** The boundary surfaces must coincide with coordinate surfaces of a separable system. Keep every allowed mode, including the constant and zero-eigenvalue modes, until the conditions remove them.
- **Method of images for dielectrics and multiple boundaries.** A dielectric interface needs different image strengths for each region, and parallel or intersecting planes can need an infinite or finite series; do not copy the grounded-conductor result.
- **Time-harmonic fields.** A product of two real fields is not the real part of the product of their phasors: use the time average (one half of the real part of one phasor times the conjugate of the other, with peak amplitudes).

## Known Traps

- Applying Gauss's or Ampère's law to a charge or current distribution without the needed symmetry, then treating the field as constant on the surface or loop.
- Putting an image charge inside the region where the potential is wanted, or reading the image as the real induced charge.
- Taking the energy of a charge near a grounded conductor to be that of the charge-image pair (it is half of it).
- Adding the stored energies of two sources and dropping the cross term.
- Using a multipole expansion inside the sphere that encloses the sources.
- Setting the potential to zero at infinity for a source distribution that extends to infinity.
- Losing the delta function at the origin when using the divergence theorem on a point-source field.
- Using Ampère's law without the displacement-current term when the fields change in time.
- Using a flux rule where the circuit or the surface it bounds is not well defined (changing contact points, extended conductors); compute the force on the charges instead.
- Using a near-zone (quasi-static) result in the radiation zone, or the reverse.

## Presentation Conventions

Declare the convention before writing a formula that depends on it, and keep one convention through the derivation. When the user's reference fixes a convention, follow it.

| Choice | What changes | Rule |
|---|---|---|
| SI versus Gaussian (or Heaviside–Lorentz) units | Factors of 4π, ε₀, μ₀ and the place of c | SI unless the reference is Gaussian; never mix in one derivation |
| Phasor sign: exp(−iωt) (physics) or exp(+jωt) (engineering) | Signs of reactance, phase and the imaginary part of permittivity | Say which; use i for the physics sign and j for the engineering sign |
| Peak or RMS phasor amplitude | Factor one half in average power | State it when quoting power |
| Green's function equation (∇²G = −δ or +δ) | Overall sign | State the equation G satisfies |
| Fourier transform placement of 2π and sign | Constants in transform pairs | State the pair |
| Metric signature and natural units | Signs of invariants, hidden constants | Declare; restore units in a final numerical answer |

Field norms for exposition:

- Keep vector quantities, unit vectors, and the direction of normals and line elements visible; give magnitude and direction.
- Separate source coordinates from field coordinates and say which is integrated.
- Support a result with the check that fits it: a far-field or limiting case, a symmetry, continuity or jump conditions at an interface, dimensions, or energy balance.
