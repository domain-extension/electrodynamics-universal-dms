# Methodology RadiationRelativity — Potentials, Radiation, Relativistic Electrodynamics

Applies to the potential formulation with retardation, radiation from sources, and the relativistic and covariant description of electromagnetism. It adds to `Methodology-Core.md` and does not repeat it.

## 1. Domain Scope and Nature

The most advanced part of the module. Potentials of time-dependent sources with the finite speed of propagation, point charges in arbitrary motion, radiation from oscillating dipoles and accelerated charges, and the structure of the theory under change of inertial frame: kinematics, relativistic mechanics, the field tensor, and the covariant form of the field equations and Lorentz force.

## 2. Prerequisite Structure

Order: gauge freedom and the potential formulation → common gauge choices → retarded potentials of continuous sources → point charges in motion → fields of moving charges → electric and magnetic dipole radiation → radiation from point charges → postulates and kinematics of relativity → four-vectors and relativistic mechanics → field transformation → covariant form.
Diagnose: the wave equation and its source, the static potentials being generalized, partial derivatives in time and space, matrix and index notation (for the covariant part), and trigonometric and hyperbolic functions.

## 3. Teaching Methodology

- Keep the physical idea in front: information about a source travels at a finite speed, so the field at a point depends on the source at an earlier time. Contrast with the static formulas to show what changed.
- Distinguish a near-field part (falls quickly, tied to the source) from a radiation part (falls slowly, carries energy away), and tie the second to acceleration.
- Teach dipole radiation through the sequence: source form, approximation conditions, fields at large distance, energy flux, total power.
- For relativity, start from invariance of the speed of light, derive the consequences geometrically (spacetime intervals, Lorentz transformation), then show that the field laws take the same form in every frame.
- Teach the covariant notation as bookkeeping: every index and sign has a role, and results are checked for being invariant, not only for being manifestly covariant.

## 4. Problem-Solving Methodology

- **Retarded potentials:** identify the retarded time for the field point, write the source at that time, integrate over the source with the retarded-time dependence kept; for point charges, include the velocity-dependent factor.
- **Radiation fields:** state the approximations first (source size small compared to the wavelength, observation distance large compared to both, nonrelativistic motion), then reduce the potentials, differentiate, and keep only the lowest-order surviving terms.
- **Power and pattern:** compute the energy flux at large distance, integrate over a sphere, and give both the angular pattern and the total power.
- **Frame problems:** choose the frame with the simplest source, transform either coordinates and then fields, or use the covariant tensors; keep a table of the quantities in each frame.
- **Moving charges:** compute fields in the rest frame, then boost; or use the retarded formulation; check against the other route in a limiting case.
- **Covariant checks:** verify that a combination is invariant by evaluating it in two frames, and use invariants to detect errors.

## 5. Domain Discipline

- Declare metric signature, index placement, units for the speed of light, and the sign convention of the field tensor before covariant work; follow the user's reference convention if it differs.
- Mark every quantity as evaluated at the retarded or the present time.
- State the order of approximation kept and the order dropped.
- Keep proper time, coordinate time, and the frame in which each quantity is measured explicit.

## 6. Common Pitfalls and Misconception Patterns

- Evaluating a source at the present time instead of the retarded time, or differentiating with respect to the wrong time.
- Keeping terms of the wrong order in the radiation approximation, or mixing near-field and radiation-field terms.
- Assuming that a uniformly moving charge radiates, or that any motion with nonzero velocity radiates.
- Treating a radiation pattern as the field magnitude rather than the power per unit solid angle.
- Sign and index errors in the field tensor and in raising and lowering indices; mixing conventions between sources.
- Applying transformations of the electric field alone, ignoring the magnetic field that mixes with it.
- Forgetting that simultaneity depends on the frame when comparing events.

## 7. Verification Methods

Check radiation results against the known scaling with frequency and distance; check angular patterns for symmetry and zeros; check that total power integrated over a sphere is consistent with the loss by the source; check relativistic results in the low-velocity limit against the non-relativistic formula; check that invariants are the same in two frames; check that field transformations preserve the field equations for a simple example.
