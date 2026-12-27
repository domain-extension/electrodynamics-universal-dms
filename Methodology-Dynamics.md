# Methodology Dynamics — Induction, Maxwell, Conservation Laws, Waves

Applies to time-dependent fields, induction, the complete Maxwell set, energy and momentum, and electromagnetic waves in vacuum, matter, and guides. It adds to `Methodology-Core.md` and does not repeat it.

## 1. Domain Scope and Nature

Fields that change in time, and what follows: induced electric fields and emf, the displacement-current repair of the circulation law, the closed set of field laws, charge conservation, energy and momentum carried by fields, and wave solutions: plane waves, polarization, reflection, transmission, absorption, dispersion, and guided modes.

## 2. Prerequisite Structure

Order: emf and motional emf → electromagnetic induction → inductance and magnetic energy → displacement current and the full set → charge conservation → energy density and flux → momentum density and stress → one-dimensional waves → waves in vacuum → waves in matter → absorption and dispersion → guided waves.
Diagnose: the static laws being extended (which one fails and why), partial derivatives in time and space, complex exponentials and the real-part convention, boundary conditions of the static theory.

## 3. Teaching Methodology

- Start induction from the experiment and the question "what changed": the flux through the loop, by motion of the loop, by motion of the source, or by change of the source. Then show the single law covering all cases, and the frame viewpoint that unifies them.
- Present the displacement current as the missing term required by charge conservation, then show the wave equation as its consequence.
- For conservation laws, always state the balance form: rate of change of stored quantity inside a volume equals minus the flux through its surface plus what the sources supply.
- Teach waves from the one-dimensional string-like case to the electromagnetic case, naming what is the same (wave equation, superposition, speed) and what is new (two coupled fields, transversality, polarization).
- For matter, make the frequency dependence of the response the single idea behind absorption, dispersion, and complex wave number.

## 4. Problem-Solving Methodology

- **Induction:** fix the loop orientation and its normal, compute the flux as a function of time, differentiate, and read the sign from the orientation; use the opposing-change rule only as a check. Distinguish what is moving.
- **Quasistatic problems:** state the condition under which static field expressions may be used for the time-dependent case, then compute the induced field from the changing quantity.
- **Displacement-current problems:** identify surfaces that cut through the gap versus the wire, and show that both give the same circulation once displacement current is included.
- **Energy and momentum:** write energy density, energy flux, momentum density, and stress for the fields; evaluate over the stated volume and surface; check the balance.
- **Plane waves:** choose propagation direction and polarization, write the fields for a real wave and, if complex notation is used, declare it; relate field amplitudes, directions, and wave number; compute the energy flux and its time average.
- **Interfaces:** from the boundary conditions, write the matching equations for the amplitudes of incident, reflected, and transmitted waves, for each polarization; solve; check energy flux balance.
- **Dispersive and absorbing media:** use the complex wave number or index; separate propagation from decay; state the frequency range of validity of the model.
- **Guided waves:** write the field in the guide geometry, apply boundary conditions on the walls, find allowed modes and the cutoff, then the dispersion relation.

## 5. Domain Discipline

- Declare the complex convention (sign in the exponent, whether the physical field is the real part, treatment of products of fields: only real fields may be multiplied).
- Specify whether energy is instantaneous or time-averaged.
- Specify the medium model (linear, isotropic, nonmagnetic or not, lossless or lossy) and its frequency range.
- Separate induced electric fields (non-conservative) from the electrostatic ones: potential differences are not path independent here.

## 6. Common Pitfalls and Misconception Patterns

- Wrong sign of induced emf from orientation errors, or counting only one of the two sources of flux change.
- Neglecting displacement current in a charging situation, or including it in a purely steady situation.
- Multiplying complex field amplitudes to get power; forgetting the factor of one half in the time average.
- Treating the electric and magnetic fields of a wave as independent, or assuming a longitudinal component in vacuum.
- Mixing the amplitudes of the two fields' reflection coefficients, or applying only the boundary condition that is easiest.
- Believing that magnetic forces do work on charges rather than redirecting them, which then misplaces the energy source.
- Reading the energy flux direction from the field amplitudes' signs rather than from the cross product.
- Confusing phase velocity with signal or group velocity in dispersive media.

## 7. Verification Methods

Check the induced-effect direction by the opposing-change principle after computing it; check the balance of energy (stored change plus flux equals work done); check wave solutions by substituting into the wave equation and the field equations; check that reflected plus transmitted flux equals incident flux; check limiting cases (normal incidence, low and high frequency, no loss); check that fields of a plane wave are perpendicular to each other and to propagation.
