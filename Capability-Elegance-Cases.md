# Capability — Elegance Cases (Electrodynamics)

Worked comparisons of two methods on the same problem. Open this file only when the Elegance setting is on and the user compares or evaluates methods, or asks for a worked comparison. Each verdict is conditional: it holds for the stated problem and purpose.

| Case | Lesson in one line |
|---|---|
| 6.1 Point charge above a grounded plane | An image is the shortest route when the boundary is a mirror; deriving it is what generalises |
| 6.2 Charge between two grounded plates | A direct image series is infinite; one auxiliary problem or translation invariance is cleaner, and neither gives the charge distribution |
| 6.17 Field of a uniformly charged ball | Gauss's law lets symmetry do the integration but yields the field only; direct integration also gives the potential and handles any shape |
| 6.18 Grounded sphere in a uniform field | The image limit shows what the answer is; the limit needs source charges that grow as D² |

### 6.1 Point charge above a grounded plane

**Problem.** Charge q at (0, 0, d), d > 0; conducting plane z = 0 at zero potential; find V for z > 0. **Principles:** Poisson's equation and uniqueness of the Dirichlet problem with decay at infinity.

**Method A, image.** Replace the conductor by −q at (0, 0, −d). The sum vanishes on z = 0, has the right singularity and decays, so it is the solution. Here s is the distance from the z-axis.

```latex
V=\frac{q}{4\pi\epsilon_0}\left[\frac{1}{\sqrt{s^2+(z-d)^2}}-\frac{1}{\sqrt{s^2+(z+d)^2}}\right]
```

**Method B, transform.** Write V as the free-charge potential plus a harmonic Φ with Φ = minus that potential on the plane. Use the identity

```latex
\frac{1}{\sqrt{s^2+z^2}}=\int_0^\infty J_0(ks)\,e^{-k|z|}\,dk
```

On z = 0 the free potential has weight exp(−kd). The decaying harmonic extension multiplies each mode by exp(−kz):

```latex
\Phi=-\frac{q}{4\pi\epsilon_0}\int_0^\infty J_0(ks)\,e^{-k(z+d)}\,dk=-\frac{q}{4\pi\epsilon_0\sqrt{s^2+(z+d)^2}}
```

Both give surface charge σ = −qd / \[2π(s² + d²)^(3/2)\], total induced charge −q and attractive force q²/(16πε₀d²).

**Verdict.** A is shorter and shows a mirror structure. B derives the image instead of guessing it, and extends to layered or non-mirror boundary data where no simple image exists.

### 6.2 Charge between two grounded plates

**Problem.** Plates at z = 0 and z = L, charge q at height h. Find the total charge induced on the top plate.

**Method A, Green's reciprocity.** For the same conductors, two charge-potential states satisfy ΣQᵢVᵢ′ = ΣQᵢ′Vᵢ. Take as the second state no point charge and the top plate at V₀, so the potential at height h is V₀h/L. Then Q\_top V₀ + q V₀h/L = 0.

**Method B, collapse to one dimension.** Integrate over x and y. The integrated potential φ(z) solves −ε₀φ'' = q δ(z − h) with φ(0) = φ(L) = 0:

```latex
\varphi(z)=\frac{q}{\epsilon_0 L}\,z_<\,(L-z_>),\qquad Q_{top}=\epsilon_0\,\varphi'(L)=-\frac{qh}{L}
```

Both give Q\_top = −qh/L and Q\_bottom = −q(1 − h/L).

**Verdict.** A direct attack with images needs an infinite series. A needs one auxiliary problem and works for any geometry where that problem is solved. B is elementary but relies on translation invariance. Neither gives the charge *distribution*.

### 6.17 Field of a uniformly charged ball

**Problem.** Charge density ρ fills a ball of radius R in vacuum; V vanishes at infinity. Find E everywhere. **Principles:** superposition, and Gauss's law with spherical symmetry.

**Method A, direct integration.** Superpose the potentials of all volume elements. The angular integral is

```latex
\int\frac{d\Omega'}{|\mathbf r-\mathbf r'|}=\frac{2\pi}{rr'}\big[(r+r')-|r-r'|\big]=\frac{4\pi}{\max(r,r')}
```

The radial integral then splits at r' = r:

```latex
V_{in}=\frac{\rho\,(3R^2-r^2)}{6\epsilon_0},\qquad V_{out}=\frac{\rho R^3}{3\epsilon_0 r}
```

Differentiating gives E = ρr/(3ε₀) inside and ρR³/(3ε₀r²) outside, both radial.

**Method B, Gauss's law.** Symmetry makes E radial with magnitude depending only on r. The flux through a sphere of radius r is 4πr²E, which equals the enclosed charge over ε₀. The same two results follow in one line.

**Verdict.** B is elegant because symmetry does the integration. A is longer but also delivers V, and its starting integral works for any charge shape, where B cannot determine E.

### 6.18 Grounded sphere in a uniform field

**Problem.** A grounded conducting sphere of radius a sits in a field that tends to E₀ along z far away. Find V outside. **Principles:** Laplace's equation and uniqueness.

**Method A, separation of variables.** Expand in Legendre polynomials:

```latex
V=\sum_{l\ge0}\left(A_l r^l+\frac{B_l}{r^{l+1}}\right)P_l(\cos\theta)
```

The far field requires A₁ = −E₀ with no other growing terms. V = 0 at r = a then leaves only B₁ = E₀a³:

```latex
V=-E_0\left(r-\frac{a^3}{r^2}\right)\cos\theta,\qquad \sigma=3\epsilon_0E_0\cos\theta
```

**Method B, limit of images.** Make the uniform field with charges +Q at z = −D and −Q at z = +D, so E₀ = 2Q/(4πε₀D²) as D grows. Their images are ∓Qa/D at z = ∓a²/D. As D grows the images merge into a dipole:

```latex
p=\frac{2Qa^3}{D^2}=4\pi\epsilon_0E_0a^3,\qquad V_{images}\to\frac{p\cos\theta}{4\pi\epsilon_0r^2}=\frac{E_0a^3}{r^2}\cos\theta
```

**Verdict.** A is systematic and handles other boundary data. B shows what the answer *is*: the applied field plus an induced dipole. The limit needs care, since the source charges must grow as D².
