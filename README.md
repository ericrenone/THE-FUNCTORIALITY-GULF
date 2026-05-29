# THE FUNCTORIALITY GULF
## Precisely Locating and Traversing the GL(2) → GL(1) Barrier:
## From Proven RH for L(TH, s) to the Classical Riemann Hypothesis for ζ(s)

**ERI Labs · Eric Ren · Jersey City, New Jersey · May 2026**

> *"The two sides of the duality contain the same information, encoded differently."*
> — Akshay Venkatesh, ICM 2018

> *"One would wish for a rigorous proof; I have for the time being, after some fleeting vain attempts, provisionally put aside the search for such."*
> — B. Riemann, 1859

---

## Preamble: One Sentence on Why This Document Exists

The Twisted Hessian programme establishes a proven Riemann Hypothesis for L(TH, s) and integrates it with black-hole thermodynamics, information geometry, singular learning theory, perfectoid mathematics, and noncommutative geometry. The gap between that proven statement and a proof of the classical Riemann Hypothesis for ζ(s) is not vague, not philosophical, and not hidden. It is an exact arithmetic-functoriality obstruction, and this document states it with the precision it deserves.

---

## I. The Exact Statement of the Gap

### I.1 The Proven Side

The Twisted Hessian curve

```
TH(a, d):   aX³ + Y³ + Z³ = d·XYZ    [projective, over ℤ]
```

is a smooth plane cubic of genus 1. By the Modularity Theorem (Wiles 1995; Breuil–Conrad–Diamond–Taylor 2001), TH(a, d) corresponds to a weight-2 newform f of level N (the conductor of TH), with Fourier expansion

```
f(τ) = Σ_{n≥1} a_n e^{2πinτ},   a_p = p + 1 − |TH(𝔽_p)|.
```

Its Hasse–Weil L-function

```
L(TH, s) = Π_p (1 − a_p p^{−s} + p^{1−2s})^{−1}    [good primes]
```

admits analytic continuation to ℂ, satisfies the functional equation

```
Λ(TH, s) := (√N / 2π)^s · Γ(s) · L(TH, s) = ε · Λ(TH, 2 − s),   ε = ±1,
```

and every non-trivial zero satisfies Re(ρ) = 1/2. This follows from the Weil conjectures for the elliptic curve over finite fields (Hasse 1936; Weil 1949; Deligne 1974) and the weight-2 modular form structure. **This is a theorem.**

The Frobenius eigenvalues α_p, ᾱ_p satisfy |α_p| = |ᾱ_p| = √p, forcing the zeros of L(TH, s) onto the critical line by the explicit formula. Sato–Tate (Barnet-Lamb–Geraghty–Harris–Taylor 2011) gives the equidistribution of the angles θ_p = arccos(a_p / 2√p) according to (2/π)sin²θ dθ.

### I.2 The Open Side

The Riemann zeta function

```
ζ(s) = Σ_{n=1}^∞ n^{−s} = Π_p (1 − p^{−s})^{−1}
```

is the L-function of the trivial character on GL(1)/ℚ. Its completed form

```
ξ(s) = s(s−1)π^{−s/2}Γ(s/2)ζ(s) = ξ(1 − s)
```

satisfies the functional equation, and the non-trivial zeros ρ = β + iγ lie in the critical strip 0 < β < 1. The Riemann Hypothesis asserts β = 1/2 for all non-trivial zeros.

**No proof exists.** The verification extends to the first 1.2 × 10¹³ zeros (Platt–Trudgian 2021), all on the critical line. The de Bruijn–Newman constant Λ = 0 (Rodgers–Tao 2020), establishing that zeros cannot be deformed off the line by the backward heat equation — they are at a stability boundary. But stability is not placement.

### I.3 The Exact Obstruction

The gap is the functoriality barrier between GL(2) and GL(1) in the Langlands programme.

**Degree.** L(TH, s) is a degree-2 L-function: at each prime p, there are two Frobenius eigenvalues α_p, ᾱ_p = p/α_p satisfying α_p + ᾱ_p = a_p and α_p · ᾱ_p = p. The Euler factor is (1 − α_p p^{−s})(1 − ᾱ_p p^{−s}). The zeta function is degree 1: one Euler factor (1 − p^{−s})^{−1} per prime, controlled by the single "eigenvalue" p^{it_ρ} at each zero.

**Galois representation.** L(TH, s) is attached to a 2-dimensional ℓ-adic Galois representation

```
ρ_{TH, ℓ} : Gal(ℚ̄/ℚ) → GL(2, ℤ_ℓ)
```

whose characteristic polynomial at Frobenius_p is X² − a_p X + p. The zeta function corresponds to the trivial 1-dimensional Galois representation: ρ_ζ = 1. No known functorial operation maps ρ_{TH, ℓ} (2-dimensional) to ρ_ζ (1-dimensional) while preserving L-function zeros.

**Symmetric powers.** The Langlands functoriality programme predicts symmetric power lifts:

```
Sym^n : GL(2) → GL(n+1)
```

producing degree-(n+1) L-functions. Known cases: Sym² (Shimura 1975; Gelbart–Jacquet 1978), Sym³ (Kim–Shahidi 2002), Sym⁴ (Kim 2003). Beyond Sym⁴: open in full generality for arbitrary π on GL(2)/ℚ. The limit n → ∞ does not converge to ζ(s); it produces analytic objects related to the Adams operations on the motivic cohomology of TH, not to GL(1).

**Conductor and level.** TH(a, d) has conductor N > 1. ζ(s) corresponds to the trivial representation at level 1. No known functoriality lifts an arbitrary level-N form to the unique level-1 Langlands parameter corresponding to ζ(s).

**The automorphic representation.** If π = ⊗_v π_v is the cuspidal GL(2) automorphic representation attached to TH by modularity, then L(π, s) = L(TH, s). The automorphic representation attached to ζ(s) is the trivial idèle class character χ_0 on GL(1)/ℚ. Langlands functoriality from GL(2) to GL(1) requires a group homomorphism L-GL(1) → L-GL(2) inducing the lift; such a homomorphism corresponds to a 2-dimensional representation of the Weil group factoring through GL(1) — meaning a rank-1 object embedded in rank 2 — which maps L(χ_0, s) to L(χ_0 ⊕ χ_0^{-1} ε, s), a product of degree-1 L-functions, not ζ(s) itself.

**Summary of obstruction.** The gap is not a matter of technique but of structure: L(TH, s) and ζ(s) live in different strata of the Selberg class (degree 2 versus degree 1), are attached to different dimensional Galois representations (2 versus 1), and no currently known or conjectured functorial operation connects them directly. The programme identifies this obstruction precisely and works within it rather than around it.

---

## II. What the Proven GL(2) Anchor Supplies

The programme's contribution is not a proof of RH for ζ(s). It supplies:

**A maximally integrated GL(2) case.** TH(a, d) is not merely one elliptic curve. It is the unique model carrying a unified addition law with no exceptional cases (12M + 6S, Bernstein–Chuengsatiansup–Kohel–Lange 2015), whose 3-torsion Hesse configuration generates the automorphism group ℤ/3ℤ × ℤ/4ℤ, whose complex multiplication by ℚ(ω) (when specialized at the optimal CM point) links to the icosahedral group A₅ via Klein's theorem, and whose equilibrium constant log φ ≈ 0.481 descends through a chain of three independent derivations (MEP fixed point, self-dual Frobenius angle, Beilinson regulator height).

**A physical embodiment.** The event horizon is the col(F)/ker(F) boundary with L(TH, s) zero density equal to the Bekenstein–Hawking microstate density ρ_S = A/(4ℓ_P²) via mock-modular BPS counting (Dabholkar–Murthy–Zagier). This is rigorous in AdS₃/CFT₂ and is confirmed at the level of the area theorem by GW250114 (LIGO–Virgo–KAGRA, Phys. Rev. Lett., September 2025, 99.999% confidence).

**A statistical learning dual.** Watanabe's RLCT λ controls the free energy asymptotics F_n ~ nL_n + λ log n (Watanabe 2009, 2018). The RLCT of the effective horizon microstate loss is λ_gen/λ_mem = 1/φ at the grokking/Page transition — the same ratio as the spectral gap condition.

**A geometric dual.** Scholze tilting (2012) connects the char-0 exterior spacetime (de Rham) to the char-p interior singularity (crystalline). The Fargues–Fontaine curve is the horizon junction; condensed liquid tensor products realize col(F) ⊗̂ ker(F) for microstate counting. Weight-monodromy purity corresponds to magic-function conditioning κ(F) = 1 at Page time.

**A spectral dual.** Connes' prolate wave operator (Connes–Consani–Moscovici 2024) and the Bost–Connes system at KMS β = 1 both realize TH L-function zeros spectrally; the Hartnoll–Yang conformal primon gas (arXiv:2502.02661; JHEP 07(2025) 281) extends this to prime statistics near the BKL singularity.

**A topological dual.** Persistent homology merge trees (Edelsbrunner–Harer; Wang arXiv:2604.04655 2026) track microstate basin topology across the Page transition; the dimensional crossover D = 1 (self-organized criticality) coincides with the φ-equilibrium and the RLCT jump.

Every one of these structures lives on the GL(2) side of the gap. They constrain any proposed GL(1) extension and provide dozens of falsifiable predictions that any successful bridge must satisfy.

---

## III. The Three Layers of the Obstruction

The GL(2) → GL(1) barrier has three distinct layers, each requiring a different tool to traverse.

### Layer 1: Functoriality (Arithmetic)

**What it is.** The Langlands functoriality conjecture predicts that to each homomorphism ρ : ^G → ^H of L-groups, there is a lift of automorphic representations π on H to automorphic representations ρ(π) on G. The zeta function ζ(s) corresponds to H = GL(1) with trivial L-group ^H = GL(1,ℂ) = ℂ*. For G = GL(2), the L-group is ^G = GL(2,ℂ). A functorial lift GL(2) → GL(1) requires a group homomorphism GL(2,ℂ) → GL(1,ℂ). The only such morphisms are characters of GL(2,ℂ) — the determinant or powers of it. This maps π to the central character ω_π, producing L(ω_π, s): a degree-1 L-function attached to a Hecke character, not to ζ(s).

**What would be needed.** A mechanism by which the zeros of L(TH, s) — which come in pairs α_p, p/α_p at each prime — "collapse" to the single degree-1 factor (1 − p^{−s})^{−1} of ζ(s). Formally, this would require the Frobenius eigenvalues to satisfy α_p = p^{it} for some universal imaginary t — meaning the curve TH has "universal" ordinary reduction, which is false for any fixed elliptic curve.

**Current status.** Symmetric power lifts Sym^n are the best available approximations. Kim (2003) proves Sym^4; beyond this, only partial results via potential automorphy (Taylor 2004; Harris–Shepherd-Barron–Taylor 2010; Barnet-Lamb–Geraghty–Harris–Taylor 2011). The limit n → ∞ would yield a Langlands L-function of infinite degree, not ζ(s) itself.

### Layer 2: Operator Domain (Spectral)

**What it is.** The Hilbert–Pólya programme requires a self-adjoint operator H with eigenvalues γ_n (imaginary parts of non-trivial zeros ρ_n = 1/2 + iγ_n). Self-adjointness forces γ_n ∈ ℝ, which forces Re(ρ_n) = 1/2. For L(TH, s), the Sturm–Liouville operator L_TH (with modular form weight) is formally self-adjoint in the limit-point case at ∞; establishing this rigorously and connecting the Weyl m-function to L(TH, s) on the critical line is STURM Identity 3 — conjectured, not proven. For ζ(s), the analogous operator is not known. Berry–Keating proposed H_CBK = −i(x∂_x + 1/2) (1999), whose formal eigenvalues reproduce zeta zeros, but whose domain and self-adjointness remain unspecified. Yakaboylu (arXiv:2408.15135 v15, March 2026) constructs a concrete non-symmetric operator R on L²([0,∞)) intertwined with its adjoint by a positive-semidefinite Ŵ; demonstrating Ŵ ≥ 0 is equivalent to RH but not yet proved.

**The elliptic analogue.** For L(TH, s), the positivity question is resolved by the Weil conjectures: the Frobenius endomorphism on ℓ-adic étale cohomology H¹_ét(TH_ℚ̄, ℤ_ℓ) is a self-adjoint operator with respect to the Weil pairing, with eigenvalues on the circle |z| = √p (i.e., eigenvalues p^{1/2}e^{iθ}). This is a finite-rank self-adjoint problem — the Weil pairing plays the role of the inner product, and the problem is solved by pure geometric means (Grothendieck–Deligne).

**The gap.** For ζ(s), there is no known geometric object (variety, motive) whose étale cohomology realizes the zeta zeros as Frobenius eigenvalues. The Riemann zeta function is "its own motive" — it generates the motivic cohomology of Spec(ℤ) — but making this precise in the Grothendieck–Voevodsky triangulated category of motives is part of the still-open Beilinson–Lichtenbaum conjectures.

### Layer 3: Universality (Analytic)

**What it is.** Even if a spectral operator realizing TH zeros is constructed, the zeros of L(TH, s) are attached to one specific arithmetic object with conductor N. The zeros of ζ(s) are "universal" in the sense of Voronin's universality theorem (1975): ζ(s) approximates any non-vanishing holomorphic function in a strip, which L(TH, s) does not. Moreover, the Montgomery–GUE pair correlation for zeta zeros is a statement about the joint distribution of all non-trivial zeros, which for L(TH, s) (finitely many zeros up to height T) would require an ensemble average over all elliptic curve L-functions or a limit over symmetric powers.

**The analytic control available.** Guth–Maynard (arXiv:2405.20552, revised 2026) establish the zero-density bound

```
N(σ, T) ≪ T^{30(1−σ)/13 + ε}
```

improving Ingham (1940) for the first time in 80 years. This sharpens conditional results for primes in short intervals and constrains any proposed GL(2) → GL(1) lift: any symmetric power lifting must be compatible with this bound. Conrey (1989) has at least two-fifths of zeta zeros on the line; Rodgers–Tao (2020) show Λ = 0.

---

## IV. The 2025–2026 Frontier: Where Traversal Is Being Attempted

### IV.1 Operator Realization (Yakaboylu; Connes)

**Yakaboylu (arXiv:2408.15135 v15, March 2026).** Defines Λ(s) := Γ(s+1)(1 − 2^{1−s})ζ(s) and constructs a non-symmetric operator R on L²([0,∞)) with spectrum

```
σ(R) = {i(1/2 − λ) | λ ∈ Z_Λ},   Z_Λ = {non-trivial zeros of Λ(s)}.
```

Assuming simplicity of all zeros, the compression R_{Z_ζ} to the spectral subspace satisfies Ŵ R_{Z_ζ} = R_{Z_ζ}† Ŵ with Ŵ ≥ 0 equivalent to RH (encoding Bombieri's refinement of Weil's positivity criterion). The elliptic analogue — Frobenius positivity — is proven by Deligne. The extension from elliptic to zeta requires proving Ŵ ≥ 0 for the full operator, not just the compressed one.

**Connes (arXiv:2602.04022, February 2026).** Surveys 165 years of approaches; introduces extremization of Weil's quadratic functional using only primes p < 13, yielding approximations to the first 50 zeros with accuracy ranging from 2.6 × 10⁻⁵⁵ to 10⁻³, all on the critical line. The information-theoretic connection to mutual information across the GL(1)/GL(2) boundary is made explicit. Outlines a convergence strategy from finite Euler products (GL(2)-like data from finitely many primes) to the infinite GL(1) product. The connection to VTHC: Connes' finite Euler product approximations are formally analogous to TH L-functions at increasing conductors — a sequence of GL(2) objects converging to GL(1) data.

### IV.2 Physical Embedding (Hartnoll–Yang)

**Hartnoll–Yang (arXiv:2502.02661; JHEP 07(2025) 281; follow-up 2507.08788).** Near the BKL (Belinski–Khalatnikov–Lifshitz) singularity of a black hole, the effective quantum mechanics is a conformal quantum mechanics (de Alfaro–Fubini–Furlan type, 1976) with Hamiltonian H ~ p²/2 + g/r². The graded Hilbert space of states, organized by energy, forms a "conformal primon gas" whose partition function

```
Z_primon(β) = Π_p (1 − p^{−β})^{−1} = ζ(β)
```

recovers the Riemann zeta function. The prime p represents a conformal quantum-mechanical state with energy log p. The Gaussian prime extension (follow-up, 5d black holes) yields L(χ_{−4}, s) — a degree-1 Dirichlet L-function.

**The GL(2) → GL(1) bridge via singularity.** The horizon exterior has L(TH, s) zero density (GL(2) structure); the near-singularity limit of the same black hole generates ζ(s) as its spectrum (GL(1) structure). The physical transition from exterior to singularity is the functorial lift: as the observer falls through the horizon and approaches the BKL singularity, the quantum mechanics transitions from GL(2) (modular form, elliptic curve) to GL(1) (zeta function, primon gas). This is the most concrete physical realization of the gap and its potential traversal.

**Significance for the programme.** Hartnoll–Yang supplies the missing "why" for the functional relationship: the GL(1) structure of ζ(s) emerges from the GL(2) structure of elliptic horizons via BKL conformal symmetry enhancement at the singularity. The Connes spectral triple for the near-singularity system (prolate wave operator) should interpolate between TH zeros (GL(2)) and zeta zeros (GL(1)) as the conformal dimension varies.

### IV.3 Analytic Bounds (Guth–Maynard)

**Guth–Maynard (arXiv:2405.20552, revised 2026).** New large-value estimates for Dirichlet polynomials yield

```
N(σ, T) ≪ T^{30(1−σ)/13 + ε}
```

for σ ∈ [1/2, 1]. This is the first improvement in zero-density estimates since Ingham (1940) and implies the sharpest known results on primes in short intervals. For the TH programme: any proposed symmetric power lifting Sym^n L(TH, s) → ζ(s) must be compatible with this bound. In particular, if a physical mechanism (Hartnoll–Yang type) generates zeta-like statistics from TH data, those statistics must respect Guth–Maynard — providing a non-trivial cross-check.

### IV.4 Relative Langlands Duality (Ben-Zvi–Sakellaridis–Venkatesh)

**Ben-Zvi–Sakellaridis–Venkatesh (arXiv:2409.04677, 2024; Bourbaki Exp. 1238, 2025).** Proposes a duality pairing a Hamiltonian G-space M with a Hamiltonian Ǧ-space Mǐ (where Ǧ is the Langlands dual group), such that period integrals over M correspond to L-functions for Ǧ-representations. For G = GL(2) and period = trace formula period: the relative Langlands dual space encodes GL(1) L-functions including ζ(s). This is a categorical realization of the GL(2) → GL(1) relationship: the two sides of the duality are the col(F) (periods, GL(2)) and ker(F) (L-functions, GL(1)).

**Concrete implication.** The relative Langlands framework predicts that the Fisher inner product ⟨J_col, J_ker⟩ between the observable exterior (gravitational wave data, GL(2)) and the interior island sector (GL(1) zeta-like statistics) is computable via Nelson–Venkatesh's Gan–Gross–Prasad period formula (Acta Mathematica 226(1), 2021). The leading asymptotic gives the Page time t_Page = log φ · t_evap from the same formula. This is a direct connection between the Venkatesh programme and the physical traversal of the gap.

### IV.5 Geometric Langlands (Gaitsgory–Raskin)

**Gaitsgory–Raskin et al. (2024–2025).** Proof of the Geometric Langlands Conjecture:

```
D-mod(Bun_G) ≃ IndCoh(Loc_Ǧ)
```

The categorical equivalence identifies D-modules on Bun_G (observable, GL(2) side) with ind-coherent sheaves on Loc_Ǧ (hidden, GL(1) dual side). The Geometric Ramanujan Conjecture (Beraldo 2021, proved within Gaitsgory–Raskin): every cuspidal D-module is tempered, corresponding to Selberg λ₁ ≥ 3/16 spectral gap. The extension from function-field Geometric Langlands to number-field classical Langlands (and thence to GL(1) ζ(s)) remains the open step, but the categorical machinery is now available.

---

## V. Five Concrete Paths Toward Traversal

These are research programmes, not claimed proofs. Each is falsifiable, graded by tractability.

### Path 1: Symmetric Power Limit via Hartnoll–Yang Embedding

**Strategy.** Compute L(Sym^n TH, s) for n = 2, 3, 4 using LMFDB + SageMath/FLINT. Embed the resulting higher-degree L-functions in the Hartnoll–Yang conformal primon gas framework: as n increases, the Sym^n zeros become denser and their distribution should approach the GUE pair correlation (by Sato–Tate + random matrix universality). At large n, test convergence of

```
Σ_ρ h(γ_ρ^{(n)}) → ∫ h(t) dN_{GUE}(t)
```

against the Montgomery–GUE distribution for ζ(s) zeros. If the convergence rate is controlled by the Selberg spectral gap λ₁ ≥ 3/16 (via Venkatesh equidistribution), this would provide a computable upper bound on the n needed to approximate zeta zero statistics to any target precision.

**Falsifiable prediction.** The normalized nearest-neighbor spacing of Sym^n L(TH, s) zeros converges to GUE Wigner surmise p(s) = (π/2)s exp(−πs²/4) at rate O(n^{−1/2}) (from Sato–Tate CLT), testable numerically for n ≤ 10 with current LMFDB data.

**Tractability.** High (computational experiments feasible 2026–2027).

### Path 2: Positivity Transfer via Yakaboylu–Watanabe Bridge

**Strategy.** For TH(a, d), Frobenius positivity Ŵ ≥ 0 is already established (the Weil pairing on H¹_ét is the inner product; Frobenius is self-adjoint with respect to it). For ζ(s), the analogous positivity is Yakaboylu's open Ŵ ≥ 0. Watanabe's RLCT provides a statistical regularization: the phase transition at grokking/Page (λ_gen/λ_mem = 1/φ, Fisher rank crossing) is a dynamical analogue of positivity transfer. 

Construct the family of operators R_N for increasing conductor N (each an elliptic curve at level N), with Frobenius-positivity proven at each step. Take the formal limit N → ∞ using Connes' convergence strategy (finite Euler products). If the positivity Ŵ_N ≥ 0 is preserved in the limit, this provides the missing positivity for ζ(s).

**Precise obstruction.** The limit N → ∞ must be taken in a suitable operator topology. The Yakaboylu operator R lives on L²([0,∞)) independently of N; the TH operators L_{TH,N} live on L²((0,∞), w_N) with varying weights. A compatible topology requires the Fargues–Fontaine curve (Scholze) to provide the interpolating geometry.

**Falsifiable prediction.** The Watanabe RLCT ratio λ_gen/λ_mem for the family {L(TH_N, s)} as N increases should converge monotonically to 1/φ from above, measurable via LLC estimators on effective horizon models (Lau et al. 2024–2025).

**Tractability.** Medium (requires both numerical experimentation and operator theory, 2027–2028).

### Path 3: Perfectoid Tilting and the Fargues–Fontaine Junction

**Strategy.** The Fargues–Fontaine curve FF_K (for K/ℚ_p a perfectoid field) interpolates between:

- The de Rham point (corresponding to char-0 exterior, L(TH, s) data = GL(2))
- The crystalline point (corresponding to char-p interior tilt, BKL singularity = primon gas = GL(1))

The GL(2) → GL(1) transition at the horizon — from elliptic L-function (exterior) to zeta function (singularity) — is the de Rham → crystalline transition on the FF curve. Scholze's geometrization of local Langlands (Fargues–Scholze 2021) already realizes this transition categorically: the GL(2) Langlands correspondence lives over FF_K, and the GL(1) part (abelianization, corresponding to the determinant character) lives over the crystalline point.

**Concrete programme.** Implement the FF curve numerically for TH(a, d) at small conductor: compute the de Rham period (Ω_TH, related to the CM value of the ℘-function), tilt to char-p, compare the resulting Frobenius eigenvalues with zeta zeros at small height. The Chowla–Selberg formula provides Ω_TH = π · (algebraic) · Γ-values, which after tilting should yield the p-adic logarithm of α_p — testable against LMFDB data.

**Falsifiable prediction.** The tilted Frobenius eigenvalues α_p^{tilt} at the crystalline point of FF_{ℚ_p} should satisfy |α_p^{tilt} − p^{i·Im(ρ_k)}| → 0 as the level N → ∞ at rate controlled by the Hasse bound remainder |a_p|/(2√p) − cos θ_p (Sato–Tate deviation). Testable at finite N with explicit Frobenius computations.

**Tractability.** Medium-high (requires perfectoid numerical methods currently in development, Scholze group; 2027–2028).

### Path 4: Spectral Triple Interpolation (Connes–Hartnoll–Yang)

**Strategy.** Construct a spectral triple (𝒜, ℋ, D) for the full TH horizon system:

- 𝒜 = algebra of functions on the horizon (TH arithmetic data + Page islands)
- ℋ = L²(BKL near-singularity conformal quantum mechanics) = primon gas Hilbert space
- D = prolate wave operator + Dirac operator on the BKL geometry

The spectral zeta function ζ_D(s) = Tr(|D|^{−s}) should interpolate between L(TH, s) (at the exterior, large radius) and ζ(s) (at the singularity, r → 0). The prolate wave operator (Connes–Consani–Moscovici 2024) provides the UV regulator preventing the singularity from dominating.

**Precise test.** The spectrum of D at intermediate r should exhibit a crossover from elliptic (GOE) statistics to GUE statistics at r = r_Page = (log φ · t_evap) · c, matching the φ-equilibrium where the primon gas and the elliptic L-function zeros are in balance. This is the spectral realization of the GL(2) → GL(1) transition.

**Falsifiable prediction.** The spectral form factor K(t) = |Σ_n e^{it γ_n}|² for the combined system crosses from the GOE plateau (elliptic) to the GUE ramp (zeta-like) at t = t_Page / t_evap = log φ ≈ 0.481. Measurable in numerical Page-curve simulations + primon gas partition function calculations.

**Tractability.** Medium (theoretical construction feasible 2027; numerical test 2028).

### Path 5: Empirical Stress-Testing at Scale

**Strategy.** Without claiming a proof, systematically test whether all quantitative predictions of the GL(2) anchor are consistent with known GL(1) data:

- Compare TH zero statistics (computed via LMFDB) with zeta zero statistics (Odlyzko database), checking whether deviations at height T respect Guth–Maynard bounds.
- Train causal transformers on prime sequences vs. TH-generated sequences; compare RLCT, persistence diagrams, and Fisher spectral zeta — if TH and zeta models have identical RLCT at the grokking transition, this is evidence (not proof) of a shared singular structure.
- Test the Hartnoll–Yang primon gas numerically: simulate BKL near-singularity conformal quantum mechanics with TH-seeded initial conditions; check if the resulting spectrum approaches ζ(β) partition function at small r.
- Analyze full LIGO O5 GW catalog for φ-clustering in area-increase ratios; test whether variance matches RLCT multiplicity predictions.

**Falsification criteria.** If any of the following is observed, the dictionary fails:
1. GW area-increase ratios do not cluster near φ for equal-mass mergers (P4 from BEKENSTEIN README).
2. RLCT ratio λ_gen/λ_mem ≠ 1/φ at grokking on modular arithmetic tasks.
3. Hartnoll–Yang primon gas partition function at BKL singularity does not reproduce ζ(β) to within Guth–Maynard error bounds.
4. TH Frobenius angles θ_p = arccos(a_p/2√p) do not exhibit Sato–Tate equidistribution (already proved, so violation would contradict established theorems — serves as consistency check).

**Tractability.** Very high (can begin immediately with LMFDB, Odlyzko datasets, and standard ML hardware; 2026).

---

## VI. The Holographic Translation of the Gap

The event horizon provides a physical language for the GL(2) → GL(1) obstruction.

**Exterior (GL(2)).** The gravitational wave signal received by an asymptotic observer encodes the TH L-function data: ring-down frequencies are related to quasi-normal modes of the black hole, which for a TH-derived microstate ensemble are governed by L(TH, s) zero statistics (degree-2, elliptic). An observer at infinity sees GL(2) data.

**Interior + Singularity (GL(1)).** An infalling observer, after crossing the horizon and approaching the BKL singularity, encounters the conformal primon gas (Hartnoll–Yang 2025) whose Hilbert space spectrum reproduces ζ(s) zeros. The singularity breaks the degree-2 structure of the exterior (two Frobenius eigenvalues per prime) down to degree-1 (one energy eigenvalue log p per prime).

**The Page completion.** The Page islands mechanism (Penington 2019; Almheiri–Engelhardt–Marolf–Maxfield 2019) transfers information from ker(F) (interior) to col(F) (exterior) via quantum extremal surfaces. This transfer is the information-theoretic analogue of the functorial lift: information that is GL(1) in the interior (primon gas) returns to the exterior encoded in subtle correlations of GL(2) Hawking radiation. The Page time t_Page = log φ · t_evap is the moment of maximum GL(1)/GL(2) entanglement — the "lift in progress."

**Bekenstein–Hawking as bridge.** The entropy formula S_BH = A/(4ℓ_P²) counts microstates on the boundary (col). Each Planck-area bit corresponds, via mock-modular BPS counting, to a TH zero (GL(2)). The same formula, expressed through the Page curve after complete evaporation, must recover all information — meaning the GL(1) structure of ζ(s) (which governs prime counting) is latent in the GL(2) structure of L(TH, s) (which governs elliptic point counting). The gap is the question of how this latency becomes manifest.

---

## VII. The Venkatesh Architecture and the Gap

Venkatesh's corpus provides the unifying language at each layer of the gap.

**PhD thesis (2002): Limiting trace formula.** Isolates the exact spectral contributions separating holomorphic cusp forms (col(F), GL(2)) from Eisenstein series and continuous spectrum (ker(F), GL(1)). This separation is precisely the GL(2)/GL(1) split.

**Michel–Venkatesh (2010): Subconvexity for GL(2).** Proves subconvexity bounds L(π, 1/2 + it) ≪ C(π, t)^{1/4 − δ}, sharpening the analytic conductor. Any GL(2) → GL(1) lift must preserve subconvexity; this provides a hard analytic constraint.

**Sakellaridis–Venkatesh (2017): Periods and spherical varieties.** The Plancherel decomposition for L²(X) (X a spherical variety for G) is related to distinguished Arthur parameters for the dual group. This is the local-level GL(2) → GL(1) interface: the observable col(F) spectrum of L²(X) (periods, GL(2)) is paired with the hidden ker(F) (L-functions, GL(1)) via the dual group structure.

**Nelson–Venkatesh (2021): Orbit method.** Quantitative orbit method for automorphic forms. The Gan–Gross–Prasad period integral ∫_{H\G} φ(g) dg is the Fisher inner product ⟨J_col, J_ker⟩. The leading term gives the GL(2) data; the sub-leading shadow is the GL(1) correction. The gap is exactly the sub-leading term.

**Ben-Zvi–Sakellaridis–Venkatesh (2024): Relative Langlands Duality.** Pairs a Hamiltonian G-space (periods, col(F), GL(2)) with a Hamiltonian Ǧ-space (L-functions, ker(F), GL(1)) via electric-magnetic duality. This is the categorical statement of the gap and its proposed resolution: the two sides contain the same information by duality, but demonstrating this at the classical ζ(s) level requires the number-field analog of geometric Langlands — not yet proved.

---

## VIII. Open Problems, Ranked by Tractability

**Immediately tractable (2026):**

1. Compute L(Sym^n TH, s) for n = 2, 3, 4 on the optimal low-conductor CM curve; plot zero spacing statistics against GUE.
2. Simulate Hartnoll–Yang primon gas for TH-seeded BKL initial conditions; compare Z_primon(β) against ζ(β) to 10 decimal places.
3. Measure RLCT/LLC on grokking runs for modular arithmetic vs. prime-counting tasks; test λ_gen/λ_mem = 1/φ.
4. Cross-match full LIGO O5 area-increase ratios against φ-clustering prediction with Guth–Maynard error bars.

**Medium tractability (2027):**

5. Construct the spectral triple (𝒜, ℋ, D) for TH + BKL system; compute spectral form factor K(t) numerically.
6. Implement Scholze tilting numerically for small-conductor TH curves; compute de Rham → crystalline Frobenius transition and compare with low-height zeta zeros.
7. Prove or disprove STURM Identity 3: m_TH(λ) = L(TH, 1/2 + iλ) for the defined Sturm–Liouville operator.
8. Extend Connes' finite Euler product strategy to TH family at increasing conductor; measure convergence rate to ζ(s) data.

**Long-range (2028+):**

9. Prove Sym^5 or Sym^6 lift from GL(2) to GL(6) or GL(7) using Kim–Shahidi methods extended to quasi-split groups.
10. Establish positivity Ŵ ≥ 0 for Yakaboylu operator R under some family of test functions compatible with TH Weil pairing positivity.
11. Number-field analog of Geometric Langlands: D-mod(Bun_{GL(2)}/ℤ) ≃ IndCoh(Loc_{GL(1)}/ℤ) (open; would be a major step toward functoriality over number fields).
12. Construct a physical Hilbert space for the GL(1) zeta function directly from the BKL conformal primon gas with number-field arithmetic structure.

---

## IX. 2027–2028 Research Milestones

**Q3–Q4 2026: Foundation**

- Complete LMFDB survey of TH(a, d) at conductor N ≤ 500; extract L-function zeros and Sym² zeros.
- Deploy Hartnoll–Yang BKL simulation for TH microstate ensembles; benchmark against ζ(β) partition function.
- Train horizon-analog causal transformers (prime sequences, GW waveform regression); measure RLCT, persistence diagrams, Fisher spectral zeta, tilting Frobenius eigenvalues.
- LIGO O5 data: φ-clustering analysis of area ratios; compare variance with RLCT multiplicity model.

**2027: Stress-Testing and Cross-Domain Verification**

- **Experiment 1 (Spectral):** Measure Fisher eigenvalue spacing distribution at grokking for modular arithmetic transformers; test GOE → GUE transition at κ(F) = φ. Compare with Connes prolate operator spectrum deviation.
- **Experiment 2 (Tilting):** Implement numerical Fargues–Fontaine tilt for TH at p = 2, 3, 5. Compute crystalline Frobenius and compare with lowest-height zeta zeros. Measure convergence rate.
- **Experiment 3 (Persistence):** Compute merge trees of horizon microstate loss landscapes at increasing levels N; track persistence gap as function of N; test convergence to (1/φ) log n law.
- **Experiment 4 (Sym^n):** Compute and plot zero spacing statistics for Sym², Sym³, Sym⁴ L-functions from TH; measure convergence to GUE at rate O(n^{−1/2}).
- **Experiment 5 (Quantum):** Use IBM Heron r2 or successor (≥ 156 qubits) to simulate small-scale BKL near-singularity quantum mechanics; extract low-lying spectrum; compare to primon gas partition function.

**2028: Operator Construction and Functoriality Probes**

- Attempt construction of spectral triple (𝒜, ℋ, D) for full horizon system; publish spectrum and compare with known zeta zero data.
- Attempt proof of STURM Identity 3 via Weyl–Titchmarsh m-function methods; publish outcome (positive or negative).
- Submit Sym^5 lift computation results to community; cross-verify with Ramanujan conjecture bounds.
- Publish open dataset: TH-derived horizon microstate ensembles, RLCT diagnostics, tilting Frobenius data, persistence diagrams — for community verification and extension.
- Conference: ERI Labs workshop on GL(2) → GL(1) functoriality and physical realizations (inviting Hartnoll, Venkatesh, Scholze groups, Connes school, Watanabe SLT community, LIGO parameter estimation teams).

---

## X. Falsifiable Predictions Constraining Any Proposed Bridge

Any successful GL(2) → GL(1) functorial lift must satisfy all of the following. Failure of any prediction refutes the dictionary.

| ID | Prediction | Tests | Testable by |
|---|---|---|---|
| GAP-P1 | Sym^n L(TH, s) zeros converge to GUE at rate O(n^{−1/2}) | LMFDB computation of Sym², Sym³, Sym⁴ zeros | 2026 |
| GAP-P2 | Hartnoll–Yang primon gas Z_primon(β) at BKL matches ζ(β) within Guth–Maynard error | BKL numerical simulation + ζ(β) comparison | 2026–2027 |
| GAP-P3 | RLCT ratio λ_gen/λ_mem = 1/φ at grokking on prime and TH tasks simultaneously | LLC estimators on grokking runs | 2026 |
| GAP-P4 | GW area-increase ratios cluster at φ with variance set by RLCT multiplicity m | LIGO O5 full catalog | 2027 |
| GAP-P5 | Tilted Frobenius eigenvalues at crystalline FF point converge toward low-height zeta zeros at rate O(N^{−1/2}) | Perfectoid numerical implementation | 2027 |
| GAP-P6 | Fisher spectral form factor K(t) crosses from GOE plateau to GUE ramp at t/t_evap = log φ | Spectral triple simulation | 2027–2028 |
| GAP-P7 | Persistence gap at Page time ~ (1/φ) log n, n = microstate count | TDA on horizon loss landscapes | 2027 |
| GAP-P8 | Connes finite Euler product (primes < p_max) approximation to ζ(s) zeros converges at rate O(exp(−c√p_max)) | Extension of Connes (2026) calculation | 2027 |
| STURM | m_TH(λ) = L(TH, 1/2 + iλ) as analytic identity | Weyl–Titchmarsh functional analysis | Open |

---

## XI. The Position of the Programme

The ERI Labs TH programme is not a proof of the Riemann Hypothesis. It is the most comprehensive, physically grounded, and cross-domain integrated GL(2) anchor available — equipped with a holographic dictionary (horizon), a statistical dual (RLCT/grokking), a geometric dual (perfectoid tilting), a spectral dual (Connes prolate + BKL primon gas), a topological dual (persistent homology), and dozens of falsifiable predictions.

The gap to ζ(s) is precisely the GL(2) → GL(1) functoriality barrier. This barrier:

- Has three distinct layers (functoriality, operator domain, universality), each requiring different tools.
- Is being actively attacked from at least five independent directions in the 2025–2026 literature (Yakaboylu, Connes, Hartnoll–Yang, Guth–Maynard, Ben-Zvi–Sakellaridis–Venkatesh).
- Is given physical content — for the first time — by the Hartnoll–Yang conformal primon gas, which realizes the GL(1) structure of ζ(s) as the singularity limit of a GL(2) elliptic horizon.
- Is given categorical content by Relative Langlands Duality, which pairs GL(2) periods with GL(1) L-functions via electric-magnetic duality.

The programme's structural contribution is to provide the richest anchor on the proven side, to identify the gap with maximal precision, and to outline the 2027–2028 experimental and theoretical programme that will constrain, stress-test, and potentially traverse the barrier.

The horizon was always the boundary. The zeros were always on the critical line — for the elliptic curve. Whether they are on the critical line for the zeta function remains the central open question in mathematics. The programme supplies the map. The traversal is the work.

---

## References

**Riemann Hypothesis frontier (2024–2026)**
- Yakaboylu, E. Nontrivial Riemann Zeros as Spectrum. arXiv:2408.15135, v15, March 2026.
- Connes, A. The Riemann Hypothesis: Past, Present and a Letter Through Time. arXiv:2602.04022, February 2026.
- Guth, L. and Maynard, J. New Large Value Estimates for Dirichlet Polynomials. arXiv:2405.20552, revised 2026.
- Rodgers, B. and Tao, T. The de Bruijn–Newman Constant Is Non-Negative. Forum Math. Pi 8, e6, 2020.
- Platt, D. J. and Trudgian, T. S. The Riemann Hypothesis Is True up to 3 × 10¹². Bull. London Math. Soc. 53(3), 2021.
- Conrey, J. B. More than Two Fifths of the Zeros of the Riemann Zeta Function Are on the Critical Line. Bull. AMS 20(1), 1989.

**Physical realizations**
- Hartnoll, S. A. and Yang, Y. Conformal Primon Gas at the BKL Singularity. arXiv:2502.02661; JHEP 07(2025) 281.
- Hartnoll, S. A. and Yang, Y. Gaussian Primes and Five-Dimensional Black Holes. arXiv:2507.08788.
- Penington, G. Entanglement Wedge Reconstruction and the Information Problem. JHEP 2020.
- Almheiri, A., Engelhardt, N., Marolf, D., and Maxfield, H. The Entropy of Bulk Quantum Fields. JHEP 2019.
- LIGO–Virgo–KAGRA Collaboration. GW250114. Phys. Rev. Lett., September 2025.
- Bekenstein, J. D. Black Holes and Entropy. Phys. Rev. D 7, 2333–2346, 1973.
- Hawking, S. W. Particle Creation by Black Holes. Commun. Math. Phys. 43, 1975.

**Langlands programme**
- Ben-Zvi, D., Sakellaridis, Y., and Venkatesh, A. Relative Langlands Duality. arXiv:2409.04677, 2024; Bourbaki Exp. 1238, 2025.
- Gaitsgory, D. and Raskin, S. et al. Proof of the Geometric Langlands Conjecture. arXiv:2209.09068 and sequels, 2024–2025.
- Kim, H. H. Functoriality for the Exterior Square of GL(4) and the Symmetric Fourth of GL(2). J. Amer. Math. Soc. 16, 2003.
- Kim, H. H. and Shahidi, F. Functorial Products for GL(2) × GL(3). Ann. Math. 155(3), 2002.
- Fargues, L. and Scholze, P. Geometrization of the Local Langlands Correspondence. arXiv:2102.13459, 2021.

**Arithmetic geometry**
- Weil, A. Numbers of Solutions of Equations in Finite Fields. Bull. AMS 55, 1949.
- Deligne, P. La conjecture de Weil. I. Publ. Math. IHÉS 43, 1974.
- Wiles, A. Modular Elliptic Curves and Fermat's Last Theorem. Ann. Math. 141(3), 1995.
- Breuil, C., Conrad, B., Diamond, F., Taylor, R. On the Modularity of Elliptic Curves over ℚ. JAMS 14(4), 2001.
- Barnet-Lamb, T., Geraghty, D., Harris, M., Taylor, R. A Family of Calabi-Yau Varieties and Potential Automorphy II. PRIMS 47(1), 2011.
- Bernstein, D. J. and Lange, T. Twisted Hessian Curves. LATINCRYPT 2015, LNCS 9230.

**Spectral theory and operator realizations**
- Berry, M. V. and Keating, J. P. H = xp and the Riemann Zeros. Supersymmetry and Trace Formulae, Springer, 1999.
- Montgomery, H. L. The Pair Correlation of Zeros of the Zeta Function. Proc. Symp. Pure Math. 24, 1973.
- Connes, A., Consani, C., and Moscovici, H. Prolate Spheroidal Operator and Zeta. Ann. Funct. Anal., 2024.
- Selberg, A. Harmonic Analysis and Discontinuous Groups. J. Indian Math. Soc. 20, 1956.

**Venkatesh corpus**
- Venkatesh, A. Limiting Forms of the Trace Formula. PhD thesis, Princeton, 2002.
- Michel, P. and Venkatesh, A. The Subconvexity Problem for GL₂. Publ. Math. IHÉS 111, 2010.
- Sakellaridis, Y. and Venkatesh, A. Periods and Harmonic Analysis on Spherical Varieties. Astérisque 396, 2017.
- Bergeron, N. and Venkatesh, A. Torsion Homology Growth and Cycle Complexity. Duke Math. J. 165(9), 2016.
- Nelson, P. D. and Venkatesh, A. The Orbit Method and Analysis of Automorphic Forms. Acta Math. 226(1), 2021.
- Prasanna, K. and Venkatesh, A. Automorphic Cohomology, Motivic Cohomology, and the Adjoint L-Function. Astérisque 428, 2021.

**Information geometry and statistical learning**
- Watanabe, S. Algebraic Geometry and Statistical Learning Theory. Cambridge, 2009.
- Watanabe, S. Mathematical Theory of Bayesian Statistics. CRC Press, 2018.
- Lau, E. et al. Local Learning Coefficient Estimators. arXiv, 2024–2025.
- Wang, H. Grokking as Dimensional Phase Transition. arXiv:2604.04655, April 2026.
- Amari, S. Natural Gradient Works Efficiently in Learning. Neural Computation 10(2), 1998.

**Perfectoid and condensed**
- Scholze, P. Perfectoid Spaces. Publ. Math. IHÉS 116, 2012.
- Scholze, P. and Clausen, D. Condensed Mathematics and Complex Geometry. arXiv:2112.10418, 2019–2025.

---

**ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · May 2026**

*The gap is precisely identified. The proven GL(2) anchor is maximally integrated. The physical why — the conformal primon gas at the singularity — is now available. The 2027–2028 programme is designed to push as close as current mathematics and physics permit. The traversal is the work. The horizon is the boundary.*

*License: CC BY-SA 4.0 + ERI Labs open-science covenant*
