# Covariant Paper Audit — Addendum to Review and Replace

**Private draft. Publish/send/submit nothing. 17 December 2026.**
**Source audited:** `~/workspace/theory-paper/Theory of Equilibrium - Covariant Theory Paper.docx`,
“The Theory of Equilibrium: A Covariant Two-Sector Theory of Density-Dependent Gravity,”
Timothy M. Zimmer, 11 October 2026, Zenodo DOI 10.5281/zenodo.23305968.
The `arxiv-prep` PDF is the same text. Frozen v5.0 distinct and untouched.

## 0. Source-gap correction

The equations were not lost. They were in the workspace all along, in the `.docx`
above (and identical PDF). §2.2 of `REVIEW-AND-REPLACE.md` already summarised the
inverted scalar-tensor correctly; this addendum audits the paper itself, verbatim,
and corrects one point of record: **the paper contains no supersymmetry and no
SUSY-CEP equations.** It is a two-sector construction — RT nonlocal gravity + Λ for
the background, inverted scalar-tensor for the environment. Any memory of a
supersymmetric covariant action is not in this document.

## 1. Equations, verbatim

Phenomenology (§1–2):

- η(ρ) = 1 − A/[1+(ρ/ρ₀)^α], G_eff = η(ρ)·G, A = 0.041, α = 1, ρ₀ = 10ρ_{m,0}
- G_eff(R,a) = G_N·η(ρ_R(a))

Background (§3): no equations are actually written. The text says only that RT
“modifies the Einstein equations with a nonlocal term involving □⁻¹R,” reports
validation (w₀ = −1.149 vs published −1.144; w_a = 0.086 vs 0.084; Ω_DE(0) = 0.70),
and tuning Ω_Λ = 0.460, γ = 0.003306 (m ≈ 0.17H₀), w_{0,eff} = −1.0500,
w_a ≈ +0.035. γ is never defined; auxiliary-field equations are absent despite the
§3.1 heading “RT equations and validation.”

Environmental sector (§4.1), the paper's only action:

> S = ∫ d⁴x √−g [ F(φ)R/2 − (∇φ)²/2 − V(φ) ] + S_m[Ã²(φ)g_{μν}, ψ]
>
> F(φ) = 1 + ξφ², V(φ) = (m²/2)(φ−Δ)², A(φ) = 1 + (β/2)φ²

(Ã in the action, A in the definition; Planck-mass factors omitted throughout, so
units are unstated — presumably M_Pl = 1. No numerical values for ξ, β, Δ, or m are
given anywhere in the paper.)

Derived claims (§4.2–5):

- φ_min(ρ) = Δ·m²/(m² + ρβ)
- α = M_Pl·βφ; α_void ≈ 0.003; fifth-force correction ≈ 2×10⁻⁵
- G_eff/G_* = 0.9606 (deep void), 0.9628 (background today), 0.9973 (cluster,
  100ρ_{m,0}), 1.0000 (solar system)
- slip η_s = Φ/Ψ differs from unity at ≈10⁻⁵; m²_eff = m² + ρβ > 0; c²_s = 1;
  Ω_φ ∼ 10⁻⁶
- PPN “equal GR to ~10⁻²⁰” (§7); c²_T = 1 via Horndeski G₄ = F(φ)/2, G₅ = 0
- Void mapping corrected: ΔR/R = η⁻¹ − 1 = +4.28% replaced by spherical-collapse
  ≈ +0.5% (§6)

That is the complete equation content. There is no combined RT+scalar action, no
Einstein equation, no scalar equation of motion, no perturbation equations, and no
PPN calculation in the document.

## 2. Audit against the day-one criteria

**Derived vs asserted.** The sign mechanism is genuinely derived *given the action
and parameters*: F > 1 in voids rescales gravity down by 1/F, and the attractive
fifth force (∝ α²) can be made subdominant. Everything quantitative is fitted:
A, ρ₀ to the phenomenology; Ω_Λ, γ tuned to hit w₀ = −1.05 exactly; ξΔ² = 0.041
and the crossover m²/β fitted to η(ρ). Pointwise profile matching is arithmetically
fair — 1/F(φ_min(ρ)) is a squared-denominator rational function, not η's
single-denominator form, but with crossover ≈ 29–33ρ̄_m the two agree within
≈0.35 percentage points, so “better than 0.4%” holds as curve-fitting. It is not a
derivation of η, and the paper's abstract claim “healthy two-sector covariant
theory… all standard constraints satisfied” outruns its contents: with ξ, β, Δ, m
never stated, α_void ≈ 0.003, Ω_φ ∼ 10⁻⁶, and the 10⁻²⁰ PPN figure are
unverifiable from the paper alone. (Reconstructed parameters from the wider record —
Δ ≈ 0.1M_Pl, ξ ≈ 4.1, m = H₀, β ≈ 0.032 — reproduce the quoted numbers, which is
how §2.2 of the main report scored it.)

**Conservation / Bianchi.** The scalar-tensor action alone is Bianchi-closed, with
matter non-conserved in the Jordan frame through A(φ) — a term the paper never
writes. The combined theory is not closed at all: RT is a nonlocal modification of
the Einstein equations, F(φ)R changes those same equations, and no combined action
or variation is given. “Both sectors are independently healthy” does not imply the
sum is. Worse, the separation claim fails on its own terms: Ω_φ ∼ 10⁻⁶ is the
scalar's energy density, but F(φ̄) ≈ 1.038 today is a 3.8% change in the effective
Planck mass in the Friedmann equation, with Ḟ terms as φ̄ evolves. The RT+Λ tuning
to w₀ = −1.0500 was evidently done without F, so the background numbers and the
environmental sector are mutually inconsistent as presented. This is the
normalisation fork in embryo: background G_eff/G_* = 0.9628 against solar-system
1.0000 is Branch G, a near-global 3.7% deficit, stated without its consequences
for CMB/lensing/growth normalisation.

**Stability.** Locally fine, as far as it goes: canonical kinetic term, F > 0,
Einstein-frame kinetic coefficient positive, m²_eff > 0 at the minimum, c_T = 1,
c_s ≈ 1. No ghost/gradient/tachyon in the scalar sector at the quoted point. RT
ghost-freedom is borrowed from the literature, and stability of the *combined*
system is unexamined. Score stands at partial credit.

**PPN.** The weakest claim in the paper. “φ → 0 in dense regions… PPN equal GR to
~10⁻²⁰” assumes φ sits at φ_min(ρ_local). It does not. With m = H₀ the field
smooths over horizon scales; even inside Earth, m_eff⁻¹ ∼ 10¹¹–10¹² m — larger than
Earth, comparable to AU scales — so compact bodies cannot pin φ to zero; the local
value is set by the ambient/background field, φ ≈ 0.97Δ, α ≈ 0.003. Then
γ − 1 ≈ −2α² ≈ −1.8×10⁻⁵: inside the Cassini bound (2.3×10⁻⁵) by luck of the
fitted α, not by the claimed mechanism, and nineteen orders of magnitude from
10⁻²⁰. Ġ/G from the evolving background F(φ̄) is likewise uncomputed and, at
percent-per-Hubble-time, would press LLR bounds. PPN safety was asserted, never
shown; the mechanism named for it (dense pinning) does not operate at solar-system
scales for these parameters.

**μ = Σ.** Approximately, and only in the homogeneous sense. Quasistatic
scalar-tensor gives μ ≈ F⁻¹(1 + 2α²·k²/(k²+a²m²_eff)) and Σ ≈ F⁻¹(1 + α²·…), so
slip deviates at O(α²) ∼ 10⁻⁵ — the paper's figure is right *at a point where φ
takes its void value*. But that point is not a solution (below), Σ is never
independently displayed, and what actually survives is μ ≈ Σ ≈ 1/F(φ̄(t)) ≈ 0.963
today: a time-dependent, near-global weakening, not the environmental fingerprint.
Equality by homogeneity is the cuscuton outcome of 9 Dec, arrived at early and
unrecognised.

**Sign.** Correct and mechanism-based: weaker in voids via 1/F beating the
attractive fifth force ~2000:1 at the fitted point. This remains the paper's real
contribution — the first correct-sign environmental mechanism in the record,
against chameleon/symmetron/f(R) wrong-sign screening.

**Tracking.** Fatal, as reconstructed in §2.2, now confirmed against the source:
φ_min(ρ) is pointwise minimisation of V_eff, not a solution of □φ = V′ + coupling.
With m = H₀, response to density structure at 5 Mpc is suppressed by
(m/k)² ∼ 10⁻⁶; φ is effectively homogeneous at φ̄, and the environmental profile
— the paper's central claim — does not exist in its own field equations. Raising
m to track 5 Mpc forces β up until the fifth force and slip explode (f ∼ 1.6×10³,
γ − 1 ∼ −0.27 in the December tradeoff). The 2000:1 dominance was evaluated at a
field configuration the theory never occupies.

**Gradient energy.** The other face of tracking. If φ *did* follow φ_min(ρ(x))
with Δφ ∼ 0.1M_Pl over L ∼ 5 Mpc, gradient energy (∇φ)²/2 would be ∼10³× the
critical density — the profile is energetically impossible for a canonical field.
The actual solution avoids this by not varying, which is precisely the failure.
Either the gradients kill the cosmology or their absence kills the environment;
the paper prices neither horn.

**Void section.** §6 is honest and, in retrospect, the paper's best scientific
moment: the +4.28% mapping is reported as not surviving dynamical derivation,
≈+0.5% instead, frozen record untouched. But the shell integration uses the
phenomenological η(ρ_v), not the scalar solution, so even +0.5% is not derived
from the action — and later paired simulations (−0.8%/−0.21%, opposite sign)
superseded it. The honesty survives; the number does not.

## 3. Was this his best work?

No — but it was his best *early* work, and the distinction matters. Scored as in
the main report (Derived 1, Consistency 0, Stability 1, PPN 0, μ=Σ 1, Sign 1,
Environment 1 = **5/14**; as a standalone document, lower, since parameters and
combined equations are missing), it sits below Charge-Balance/Barrier (11/14,
action-complete, fingerprint surrendered) and below the December
anticorrelation + π=0 theorem, which is the record's load-bearing result. What
October had that December kept: the correct sign mechanism, near-zero slip as a
design target from day one, and the refusal to cherry-pick the void number. What
it lacked — tracking, PPN, combined conservation, the fork — is exactly what the
following two months priced. The paper's failure mode, pointwise minimisation
mistaken for a solution, became the standing warning for every environmental
claim after it. That is a real legacy for a five-page October draft.

## 4. What survives

1. **The inverted-rescaling sign mechanism** (1/F weaker in voids, fifth force
   subdominant by parameter choice) — correct in embryo, killed by tracking, still
   the template any future scalar claim must beat.
2. **Slip ≈ 1 as a fingerprint**, present here at 10⁻⁵ before μ–Σ language existed.
3. **The §6 self-correction** — frozen prediction reported against, in the same
   paper that built its carrier. Conduct, not equations, and it holds up.
4. **RT+Λ background tuning** as arithmetic (w₀ = −1.05 reachable, RT alone
   −1.149 reproduced) — but as tuning, not derivation, and inconsistent with the
   scalar sector's F(φ̄) as combined.
5. **Nothing quantitative as stated**: not the environmental profile (not a
   solution), not PPN 10⁻²⁰ (mechanism inoperative; γ−1 ∼ −10⁻⁵ by fitted α),
   not “all constraints satisfied,” not +0.5% voids.

**Verdict unchanged from the main report, now source-verified:** best early
construction, not best work; sign mechanism and honesty survive, equations as a
combined theory do not. Frozen v5.0 untouched. Nothing published, sent, or
submitted.
