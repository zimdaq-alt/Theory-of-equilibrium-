# Environment-Dependent Attenuation of Gravity with No Slip: A Phenomenological $\mu=\Sigma<1$ Law, a Single-Channel Condition, and a Priced Obstruction

**Timothy M. Zimmer**

Independent Researcher, Naples, Florida, USA

ORCID: 0009-0001-4247-2044

*Preprint disclosure: an earlier, shorter version of this work, "Space Is the Engine: Equilibrium Settling as a Framework for Gravity," is publicly available as a Zenodo preprint, version 2, DOI 10.5281/zenodo.25248968 [1]. The present manuscript is a substantially restructured and expanded revision. Related timestamped records are cited in Section 9 and in the Declarations.*

## Abstract

We present an evaluable phenomenological law in which gravitational response is attenuated where the cosmic web is thin and poorly connected and recovers general relativity (GR) where it is dense and connected, with clustering and lensing attenuated equally, $\mu=\Sigma=\eta_{\rm rel}<1$ and zero gravitational slip. What is new is threefold. First, the attenuation $\eta=\exp[-0.04186/(1+C\rho_R/(10\bar\rho))]$, depending on smoothed density $\rho_R$ and connectivity $C$, is stated with its normalization fork resolved into two named branches, the local-reference branch being primary; fork-invariant predictions include a $1.05$--$1.13\%$ connectivity split at fixed density and the sign opposite to standard screening. Second, we prove a conditional result: within GR, a settling sector with zero anisotropic stress, $\pi_{\rm settle}=0$, forces $\mu=\Sigma$ exactly, at the price of a density anticorrelation $\delta\rho_s=(\eta-1)\delta\rho_m$. Third, we price that price: optimally split energy/momentum exchange holds growth and force mismatches at a floor of about $0.25\%$ on the primary branch, and a linear stability scan finds a classically stable corner. This is phenomenology, not a derived theory: no action or carrier is claimed, constants are calibrated, and phantom-enthalpy completion, environmental readout, and PPN scale-bridging remain stated open problems.

**Keywords:** modified gravity; gravitational slip; cosmic web; dark energy; phenomenology

## 1. Introduction: claim, status, and what would kill it

Modified gravity is commonly tested through two functions: $\mu$, governing the clustering of matter, and $\Sigma$, governing the lensing of light, with GR recovered at $\mu=\Sigma=1$ [9,10]. Most healthy realizations occupy a restricted region of the $(\mu,\Sigma)$ plane. Screened scalar theories, for example, strengthen gravity in low-density environments while hiding the fifth force in dense ones [5--7]; $f(R)$ gravity does likewise in its unscreened regime [8]. Conformal scalar couplings generically give $\Sigma=1$ and $\mu\geq\Sigma$: lensing is unattenuated while dynamics is strengthened relative to it.

This paper states and examines the opposite corner: gravity *weaker* where geometry is thin and poorly connected, attenuated equally for matter and light, $\mu=\Sigma<1$, with no slip. The motivating picture, stated as postulates in Section 2, is that space itself settles toward equilibrium and that gravity is that settling rather than a field in space or a fifth force. The picture is not the claim submitted for evaluation. The claim is a quantitative constitutive law (Section 3), its insertion into standard $\mu$--$\Sigma$ perturbation theory (Section 4), a conditional theorem identifying exactly what structure the no-slip equality requires (Section 5), a quantitative lower bound on the backreaction any GR-plus-fluid realization must pay, together with a classical stability scan (Section 6), and a table of predictions with pre-committed kill criteria (Section 7).

Status, plainly: this is phenomenology. No action is presented, no carrier constructed, no constant derived. The law is stated, not derived, in the same epistemic class as $\mu$--$\Sigma$ parameterization, with one extension -- explicit environment dependence -- that is its most exposed claim. Asserted steps are labelled at the step, and Section 8 collects the obstruction as a result: weaker + no-slip + environmental has no known healthy local realization. An obstruction stated exactly, with frozen numbers and kill criteria, is offered as a contribution a referee can evaluate whether or not the picture is correct.

Three results are new relative to the earlier preprint version [1]. (i) The normalization ambiguity in the attenuation law is formalized early (Section 3.3) as two named branches, with the local-reference branch (Branch L) adopted as primary and the global branch (Branch G) retained as a more exposed variant; fork-invariant predictions are identified. (ii) The equality $\mu=\Sigma$ is no longer merely asserted: Section 5 proves that, keeping Einstein's equations exact, zero anisotropic stress in the additional sector forces $\mu=\Sigma$ exactly, and derives the anticorrelation that attenuation then requires. Reciprocity alone does not force the equality; a rank-one, single-channel structure does, and we give the counterexample. (iii) The backreaction cost of sustaining the required anticorrelation is corrected and bounded from below (Section 6): earlier closure-dependent prices are superseded by an evacuation-budget floor of about $0.25\%$ growth/force mismatch on Branch L ($2.5\%$ on Branch G), and a 600-point-per-branch linear stability scan of the floor configuration finds classical stability except at the largest sound speed scanned. The remaining obstruction -- phantom enthalpy, environmental readout, and PPN scale-bridging -- is unchanged in kind and narrowed in degree.

The paper is organized so that each claim can be killed separately. The sign (thin/isolated = weaker), the connectivity split at fixed density, and zero slip are fork-invariant and are the sharpest tests. The background equation-of-state prediction $w_0=-1.05\pm0.02$ with no phantom crossing belongs to a separate, earlier preregistered record (Section 9); it is logically independent of the attenuation law, is already pressured by current data, and either leg can die without killing the other. Frozen predictions, evolved formulations, and the present phenomenology are kept distinct throughout, and dead legs of the earlier record are reported as dead.

## 2. Postulates

Established theories state starting points and derive the rest. This section states the starting points concisely. Section 3 states the law. The derivation connecting them does not exist; that gap is the subject of Section 8 and is not papered over anywhere between. The postulates are the author's; their formalization here is synthesis around them.

**P1, the untenable zero.** Physical scales are conventionally built with a zero included: zero density, zero energy, a perfect vacuum, a finished equilibrium. None of these is a state reality occupies. Space never fully empties; settling never completes; equilibrium is approached and never reached. A theory that takes the perfect vacuum as its reference inherits the defect. The cosmological-constant problem -- vacuum energy computed from the perfect-vacuum baseline missing observation by some 120 orders of magnitude -- is the standing exhibit of the problem's existence; that P1 is its diagnosis is conjecture. The common shape is a limit approached, never occupied. P1 is a postulate about reference states, not a derived result; its closest relatives are Dirac's structured vacuum and emergent-gravity programmes [13--17]. It earns its place because the law already obeys it: attenuation never equals zero or one at finite environment. The postulate was named after the formula, not before.

**P2, settling.** Space itself settles toward equilibrium. Gravity is not a field in space, nor a vibration of space with a particle quantum, but the settling of space: a flow in all directions at once, isotropic strain, not a fifth force. Dense, connected geometry has settled furthest and exhibits GR; thin, disconnected geometry is unfinished and its gravitational response is attenuated. Equilibrium is an asymptotic attractor. No settling dynamics is constructed here; a minimal relaxation form in Section 4.4 is asserted dynamics with falsifiable consequences. P2 is the picture, Section 3 its quantitative shadow, the engine equation owed.

**P3, resistance.** What is experienced as force is resistance: matter resisting displacement, space resisting being displaced, unfinished approach to balance felt from inside. There is no pull from outside. In GR weight is the normal force of resistance; the equivalence principle [4] is read as a hint that resistance is primitive. Forced into response theory, P3 obliges dissipation, lag, hysteresis, and noise (Sections 4.4, 7): kill criteria, currently unmeasured.

**P4, ratio measurement.** Because the zero is untenable, quantities in this theory are ratios to a balance point and distances-from-balance, never distances from an absolute origin. The attenuation $\eta$ is a ratio; its logarithm is a distance-from-balance; density enters only as $\rho_R/\bar\rho$. Only relative attenuation and differences of $\eta$ are observable; absolute $\eta$ is degenerate with the definition of $G$. P4 has one hard consequence: any claim quoting an absolute attenuation ("4% weaker in voids") without naming its reference branch is ill-posed (Section 3.3). The theory forbids its own headline unless the reference is stated.

What the postulates do not contain is equally definite: no action, no carrier field, no microscopic model, no derivation of any constant. Established theories differ from this one at exactly this point.

## 3. Definitions, the law, and the normalization fork

### 3.1 Variables and calibrated constants

The law is defined by

$$N_p(\rho_R,C)=\frac{0.04186}{1+C\,\rho_R/(10\bar\rho)},\qquad \eta=e^{-N_p},\qquad C(d)=\frac13+\frac23\exp\!\left[-\left(\frac{d}{5\ {\rm Mpc}}\right)^2\right],\qquad \mu=\Sigma=\eta_{\rm rel}.$$

Here $N_p$ is a dimensionless attenuation exponent, the forcing cost in nepers, with $0<N_p\leq0.04186$; it tends to zero in the dense/connected limit and to $0.04186$ in the deep-void, zero-density limit, and never equals zero at finite density. The attenuation $\eta$ satisfies $0.959\leq\eta<1$. The density $\rho_R$ is total matter density (baryons plus dark matter; not radiation, not dark energy) smoothed in a comoving top-hat sphere of radius $R=2$ Mpc, an asserted operational choice; the ansatz itself does not specify $R$ or kernel. The mean $\bar\rho$ is the cosmic mean matter density at the same epoch as $\rho_R$, also asserted, so that $\rho_R/\bar\rho=1+\delta_R$ is a pure overdensity ratio and $\eta$ has no built-in time dependence at fixed environment. The alternative, today's mean density, is computed and rejected in Section 4.3. Connectivity $C$ is dimensionless, $1/3\leq C\leq1$, a function of comoving distance $d$ in Mpc to the nearest filament spine, an asserted operationalization; $C(d)$ is thereby nonlocal, a structural fact with consequences in Section 8. The functions $\mu$ and $\Sigma$ are the standard modified-gravity functions of Section 4.1, with GR value 1. Relative attenuation $\eta_{\rm rel}=\eta/\eta_{\rm ref}$ is defined with respect to a reference environment (Section 3.3); only $\eta_{\rm rel}$ is observable.

All constants are calibrated, none derived: $0.04186=-\ln(0.959)$, from the frozen void floor of the earlier preregistration (Section 9); the crossover density $10\bar\rho$, a frozen choice; the connectivity floor $1/3$, motivated by isotropy, $\langle\cos^2\theta\rangle=1/3$, not derived; and the $5$ Mpc connectivity scale, a chosen cosmic-web scale. A theory with calibrated constants is not thereby disqualified, but the claim scope is fixed by it: this is a phenomenological law awaiting verdict, not a fundamental derivation, and the paper never upgrades it.

Domain claimed: quasi-static, sub-horizon, late-time ($z\lesssim2$), scales $\gtrsim R$; no claim at recombination or on sub-Mpc scales except through the environment value. $\eta$ is a coarse-grained constitutive variable, not a local field (Section 4.4).

### 3.2 Numerical profile and limits

Table 1 gives the profile. Two features govern everything that follows. First, at mean density $\eta=0.9627$ for $C=1$, while the deep-void floor is $0.9590$: the hole-versus-surroundings contrast is only about $0.4\%$, not $4\%$. Second, at fixed density the connectivity split is largest near crossover: $+1.05\%$ at $\rho_R=10\bar\rho$ and a maximum of $+1.13\%$ near $17.3\bar\rho$, connected stronger than isolated. The fractional response $d\ln\eta/d\ln\rho$ governs the reading ambiguity of Section 4.2.

**Table 1.** Attenuation profile. Split is $\eta(C{=}1)/\eta(C{=}1/3)-1$.

| $\rho_R/\bar\rho$ | $\eta\ (C=1)$ | $\eta\ (C=1/3)$ | split | $d\ln\eta/d\ln\rho\ (C=1)$ |
|---|---|---|---|---|
| 0 (void floor) | 0.9590 | 0.9590 | 0 | 0 |
| 0.1 | 0.9594 | 0.9591 | +0.03% | 0.0004 |
| 1 (mean) | 0.9627 | 0.9603 | +0.25% | 0.0035 |
| 5 | 0.9725 | 0.9648 | +0.80% | 0.0093 |
| 10 | 0.9793 | 0.9691 | +1.05% | 0.0105 |
| 17.3 | 0.9848 | 0.9738 | +1.13% (max) | 0.0097 |
| 50 | 0.9930 | 0.9844 | +0.88% | 0.0058 |
| 100 | 0.9962 | 0.9904 | +0.59% | 0.0035 |

The limits are as the postulates require. Dense/connected: $\eta\to1$ and GR is recovered, asymptotically, never certified at finite density. Void floor: $\eta\to0.959$, attenuation saturates and does not diverge; there is no environment in which gravity switches off. The constitutive law is bounded and monotonic in $\rho_R$ and $C$ with bounded derivatives ($|d\ln\eta/d\ln\rho|\leq0.0105$), so the feedback loop (denser, stronger, more clustering, denser) has gain of order $1\%$ and cannot run away; no tachyonic sign appears at the constitutive level. Ghost and gradient questions for a carrier are deferred, not answered (Sections 6 and 8).

Local limits are by construction. Cassini gives $\gamma_{\rm PPN}-1=(2.1\pm2.3)\times10^{-5}$ [18]. On Branch L with Reading S (Section 4.2), the Solar System sits in one coarse patch, $\eta_{\rm rel}\approx1$ by normalization, variation across it is $\sim10^{-12}$, and slip is asserted zero. PPN safety is thus declared, not mechanized; a completion must earn it (Section 8). Stated consequence: a dense laboratory inside a void would have void-strength gravity -- no local-density rescue. No dark-matter phenomenology is claimed.

### 3.3 The normalization fork: Branch L primary, Branch G retained

Because the crossover is $10\bar\rho$, $\eta=0.9627$ at mean density while the void floor is $0.959$. The $4\%$ void figure and a purely local effect cannot both be claimed. Two named branches exhaust the readings; mixing them is forbidden. This fork, stated in an appendix of the earlier version [1], is moved here, before any prediction, because every absolute number depends on it.

**Branch L (local-reference), primary.** The reference $\eta_{\rm ref}$ is the environment where $G$ is effectively calibrated (Solar System / Milky Way; $\rho_R$ on 2 Mpc smoothing plausibly $\sim1$--$10\,\bar\rho$, $C$ near 1; the exact value is asserted unknown). Then $\mu=\Sigma\approx1$ locally by construction, voids are about $0.4\%$ weak relative to surroundings, and dense connected regions are up to about $3.5\%$ strong relative to mean-density regions. Branch L hides from global constraints and lives or dies on differential measurements. Unexposed is not supported, and the paper does not present Branch L's quietness as evidence.

**Branch G (global / dense-reference), retained variant.** Here $\eta_{\rm ref}=1$: gravity at mean density is $\mu=\Sigma=0.9627$, $3.7\%$ weaker than Einstein across most of the universe's volume, and $4.1\%$ weaker in deep voids. Branch G is directly exposed to global growth and lensing constraints, though not yet formally excluded, because existing constraints assume time-only $\mu(a),\Sigma(a)$ and an environment-dependent $\mu$ does not map one-to-one onto them. Mapping it properly requires environment-dependent $\mu$--$\Sigma$ in a Boltzmann code, which no existing public code implements; that mapping is the first collaborator deliverable named in Section 8.3. Branch G is not PPN-excluded, since Cavendish-type measurements define local $G$ and only spatial or temporal variation is observable; it is cosmology-exposed, and Section 6 shows it additionally fails fingerprint purity at its own backreaction floor.

Fork-invariant predictions, true on both branches and therefore sharpest, are: the same-density connectivity split ($+1.05$--$1.13\%$ at $\rho_R=10$--$17\bar\rho$); the sign, isolated/thin weaker; $\mu=\Sigma$, no slip; and monotonic recovery toward GR with density and connectivity. The centre of gravity of the formulation has shifted from the headline $4\%$ to the $1\%$ differential split and the no-slip equality. That is where it will live or die.

### 3.4 Statement of the law

The law, in full, is

$$\eta(\rho_R,C)=\exp\!\left[-\frac{0.04186}{1+C\rho_R/(10\bar\rho)}\right],\qquad \mu=\Sigma=\eta_{\rm rel},\qquad \gamma_{\rm slip}\equiv\Phi/\Psi=1,$$

with Branch L primary. In the author's isotropic-strain writing, $\eta=\exp[-\int\Delta H\,dt]$: settling strain becomes attenuation. Clustering and lensing share one attenuation factor, one resistance felt two ways (P3). Universality across species -- baryons, dark matter, and light attenuated identically -- is part of the law, asserted, motivated but not derived by the thermodynamic reading that a coupling set by balance does not distinguish species or dynamics from lensing. The rational saturation form $1/(1+x)$ is motivated by two-state thermodynamics and network linear response; its coefficients are calibrated. The sign, weaker where thin, requires in thermodynamic language an entropy-cost inflation, chosen to fit; standard screening gives the opposite sign (Section 7). The sign is therefore a stated obstruction, not a detail, and simultaneously the theory's most falsifiable feature: measure stronger gravity in thin regions at fixed density and the law dies cleanly.

## 4. Background and perturbations

### 4.1 Conventions and insertion

We use Newtonian gauge, $c=1$ unless stated, $ds^2=-(1+2\Psi)dt^2+a^2(1-2\Phi)d\mathbf{x}^2$, where $\Psi$ is the potential slow matter falls in and $\Phi+\Psi$ is the lensing potential. The quasi-static, sub-horizon $\mu$--$\Sigma$ parameterization [9,10] is

$$k^2\Psi=-4\pi G a^2\,\mu\,\bar\rho_m\Delta_m,\qquad k^2(\Phi+\Psi)=-8\pi G a^2\,\Sigma\,\bar\rho_m\Delta_m,$$

with $\Delta_m$ the comoving density perturbation and slip $\gamma_{\rm slip}=\Phi/\Psi=2\Sigma/\mu-1$; GR is $\mu=\Sigma=\gamma_{\rm slip}=1$. The insertion, asserted as phenomenology, is

$$\mu(\mathbf{x},a)=\Sigma(\mathbf{x},a)=\eta_{\rm rel}\big(\rho_R(\mathbf{x},a),C(\mathbf{x},a)\big),\qquad \gamma_{\rm slip}=1.$$

Matter obeys standard continuity and a modified Euler equation through the $\mu$ source; photons lens off $\Phi+\Psi$ through the $\Sigma$ source. This is how $\mu$--$\Sigma$ phenomenology is used in survey analyses, with one extension: standard analyses take $\mu(a,k)$, $\Sigma(a,k)$; here they additionally depend on environment. Forecasts must therefore use differential or stack observables (Section 7) or a stated environmental average; pretending the dependence away without stating the average is forbidden by this paper's own rules.

Growth in a fixed environment obeys the standard equation with $G\to\mu_{\rm env}G$. Branch G at mean density, held constant for all history, suppresses growth today by $9.4\%$ (a bound; environments assemble late); turn-on at $z<1$ ($z<2$) gives $0.35\%$ ($1.1\%$). Turn-on history is asserted unspecified, so Branch G pressure is a range, not a number. Fork-invariantly, connected vs isolated at $10\bar\rho$ differ in growth rate by roughly half the $1.05\%$ $\mu$ split: a 2030s measurement (Section 7).

### 4.2 Reading S primary, Reading R a named variant

When a density perturbation sources gravity through $\eta(\rho_R)\rho$, does $\eta$ respond to that same perturbation? Two readings must be distinguished before data, not after.

**Reading S (scale-separated), primary.** The attenuation is set by the coarse environment (2--5 Mpc) and held fixed while smaller-scale perturbations evolve inside it: $\mu=\Sigma=\eta_{\rm rel,env}$ exactly. This is the reading existing tests assume; it is frozen as primary, an asserted choice.

**Reading R (responsive), variant.** The attenuation tracks the smoothed density including the perturbation. Linearizing, $\mu_{\rm eff}=\eta\big(1+d\ln\eta/d\ln\rho_R\big)+\cdots$ with $d\ln\eta/d\ln\rho_R=N_p\,x/(1+x)$, $x=C\rho_R/(10\bar\rho)$. The derivative term is $+0.35\%$ at mean density, $+1.05\%$ at $10\bar\rho$, and $+0.97\%$ at $17.3\bar\rho$. Under Reading R the connectivity split survives (about $1.3\%$) but absolute attenuation is roughly halved in the test window, and $\mu_{\rm eff}$ acquires a predicted scale-dependent step of about $1\%$ in $\mu=\Sigma$ across $k\sim1/R\approx0.5\ {\rm Mpc}^{-1}$ near crossover density: modes with $kR\ll1$ see the responsive value, modes with $kR\gg1$ the frozen value.

Switching readings after seeing data is forbidden. A measurement distinguishing them is evidence about the constitutive structure itself.

### 4.3 Background: what $\eta$ does, and where $w_0=-1.05$ comes from

The attenuation law does almost nothing to the homogeneous background by itself. The background has one environment, $\rho_R=\bar\rho$, with $C$ undefined for a perfectly smooth universe; $C\to1$ or $1/3$ gives $\eta_{\rm bg}=0.9627$ or $0.9603$, a constant. A constant rescaling of $G$ in the Friedmann equation is degenerate with $H_0$, $\Omega_m$, and the definition of $G$, and produces no equation-of-state deviation. With same-epoch $\bar\rho$, $\eta_{\rm bg}$ is time-independent and the effective equation of state is untouched by the attenuation law.

The frozen prediction $w_0=-1.05\pm0.02$ with no phantom crossing (Section 9) therefore does not follow from $\eta(\rho_R,C)$. It descends from a separate construction in the earlier record's lineage, where $-1.05$ was tuned, not derived. The two legs are logically independent: the attenuation leg, tested differentially in the 2030s, and the $w$ leg, a background number awaiting complete Euclid DR1 (expected mid-2027 [19,20]) with current data already leaning against it. Either leg can die without killing the other. Any future claim that settling explains $-1.05$ must produce the calculation; none exists, and merging the legs in presentation would be overclaiming, including by us.

The rejected alternative definition confirms the separation. If $\bar\rho$ meant today's mean density, then at fixed comoving environment $\eta$ would decrease with time, $d\ln\eta/d\ln a\approx-0.010$ today at mean density, giving $|w_{\rm eff}+1|\sim0.003$ under any effective-dark-energy reading -- two orders too small for $-1.05$, sign-ambiguous -- and $\dot G/G\approx-7\times10^{-13}\ {\rm yr}^{-1}$, at the edge of lunar-laser-ranging bounds [4]. That branch does not produce $-1.05$, is independently pressured, and is not adopted. The adopted definition predicts $\dot G/G=0$ at fixed environment.

RT nonlocal gravity [11] predicts $w_0\simeq-1.042$, $w_a\simeq-0.020$, inside the frozen band: convergence, not proof (Section 7). Exposure is shared: DESI+CMB+supernovae prefer CPL [25,26] $w_0>-1$, $w_a<0$, phantom crossing near $z\sim0.4$, the opposite quadrant [24]; DESI's $-1.05$ is $w_a$, not $w_0$ ($\approx-0.73$), and CPL $w_0$ already excludes $-1.05$. Euclid must reverse the DESI trend, not refine it; deciding power is DR1+CMB+SNe.

### 4.4 Conservation bookkeeping, response time, dissipation

Prescribing $\mu(\mathbf{x})\neq1$ while keeping matter separately conserved violates the Bianchi identity; something must carry the difference. The bookkeeping is done in the open. Define the settling sector's effective stress-energy as the residual:

$$G_{\mu\nu}=8\pi G\big(T^{\rm matter}_{\mu\nu}+T^{\rm settle}_{\mu\nu}\big),\qquad \nabla^\mu T^{\rm matter}_{\mu\nu}=+Q_\nu,\quad \nabla^\mu T^{\rm settle}_{\mu\nu}=-Q_\nu.$$

Total conservation holds by construction. Three honest consequences follow. First, the exchange $Q_\nu$ is dynamically a fifth-force-like coupling, however named; "not a fifth force" (P2) survives only kinematically. Second, for $\nabla N_p\sim0.01/5$ Mpc the anomalous acceleration scale is $a\sim c^2|\nabla N_p|\sim6\times10^{-9}\ {\rm m\,s^{-2}}$ on Mpc scales: percent-level cosmologically by construction, locally negligible only through gradient suppression. Third, $T^{\rm settle}$ is defined, not derived: equation of state, sound speed, anisotropic stress (zero, asserted; see Section 5), and initial conditions are unspecified, and any covariant completion must supply them and will generically reintroduce slip (Section 8). The narrow claim is that whatever the completion, its quasi-static limit must reproduce Section 4.1.

Instantaneous coarse-grained $C$ and $\rho_R$ are acausal bookkeeping as fundamental physics; a completion must propagate connectivity at $\leq c$ with a response time $\tau$. The minimal relaxation form $\tau\dot\chi+\chi=\chi_{\rm eq}(\rho_R,C)$, $\eta=e^{-\chi}$, is asserted dynamics with teeth: hysteresis (younger environments weaker -- exactly what GR assembly bias mimics, Section 7), phase lag/redshift drift toward $\eta=1$ (wrong sign kills settling), Kramers--Kronig high-frequency return $\mu(\omega)\to1$ (gravitational waves unattenuated), and fluctuation--dissipation noise (magnitude uncomputed). $\tau$ is free and unfrozen. Tensor sector: GR, $c_T=c$, asserted [3].

## 5. The single-channel condition: a conditional theorem and its price

This section contains the paper's formal result. It does not derive $\eta$. It identifies exactly what structure the no-slip equality requires, converts an asserted equality into a consequence of one structural postulate, and measures the price of that postulate.

### 5.1 Two channels, and why reciprocity is not enough

Scalar metric perturbations have two potentials. Change basis to the Weyl/lensing channel $\Phi_W\equiv\tfrac12(\Phi+\Psi)$ and the slip channel $D\equiv\tfrac12(\Phi-\Psi)$, so $\Psi=\Phi_W-D$ and $\Phi=\Phi_W+D$. Dynamics measures $\Psi=\Phi_W-D$; lensing measures $\Phi+\Psi=2\Phi_W$. The ansatz $\mu=\Sigma$ is exactly the statement $D=0$ with $\Phi_W$ attenuated, $\Phi_W=\eta\,\Phi_{W,\rm GR}$. Every known placement failure is, in this basis, a statement about $D$: time-only placement excites $D$; conformal coupling excites $D$ with $\Phi_W$ untouched; disformal coupling excites anisotropic $D$. The ansatz needs the $\Phi_W$ channel attenuated and the $D$ channel silent. That is the whole content of "single channel," stated without metaphor.

It is tempting to hope that reciprocity forces the equality. It does not. In linear response, with potentials $x=(\Psi,\Phi)$, conjugate sources $s$, and quadratic free energy $F=\tfrac12 x^{\rm T}Ax-s^{\rm T}x$, Onsager reciprocity (with correctly conjugate variables and no magnetic-type backgrounds) says $A$ is symmetric. A symmetric $2\times2$ matrix has three parameters and generically two distinct eigenvalues: $A={\rm diag}(1/1.04,1)$ in a suitable basis is perfectly reciprocal and gives $\mu\neq\Sigma$. Canonical scalar--tensor gravity realizes the counterexample: reciprocal response, $\Sigma=1/F$, $\mu=\Sigma(1+2\alpha^2\cdot{\rm positive})>\Sigma$. Reciprocity constrains the response to be symmetric; it does not constrain it to be rank-one. What forces equality is the single-channel assumption itself -- the settling sector's quadratic form depends on one combination only -- with reciprocity then guaranteeing that the one channel's response is the same seen from dynamics and from lensing. The assumption is the author's "one resistance, felt two ways" promoted to a structural postulate; reciprocity is its consistency condition, not its proof.

Minimally, the sector stiffens only the $\Phi_W$ channel, by $\eta^{-1}>1$, contributing nothing to $D$; minimizing gives $\Phi_W=\eta\Phi_{W,\rm GR}$, $D=0$, $\mu=\Sigma=\eta$. Honestly: $\eta$ is inserted as a stiffness ratio. The gain is one structural choice instead of two coincidences, with a covariant translation (Section 5.2), plus shared phase lag and noise between dynamics and lensing (Section 7).

### 5.2 Theorem: zero anisotropic stress forces $\mu=\Sigma$

Keep GR's Einstein equations exact and put everything new into an effective settling stress-energy, as in Section 4.4. In Newtonian gauge, scalar perturbations of any stress-energy decompose into density, pressure, momentum flux, and anisotropic stress $\pi$ (the trace-free spatial part). The two Einstein equations that matter are the Poisson/Weyl channel, $k^2(\Phi+\Psi)$ sourced by total $(\rho\Delta)_{\rm total}=\rho_m\Delta_m+\rho_s\Delta_s$ up to quasi-statically negligible pressure corrections, and the slip channel, $k^2(\Phi-\Psi)$ sourced only by total anisotropic stress $\pi_{\rm total}$. Late-time matter (cold dark matter plus baryons) has $\pi_{\rm matter}\approx0$. Therefore:

**Theorem (conditional).** *If $\pi_{\rm settle}=0$, then $D=0$, $\Phi=\Psi$, and*
$$\mu=\Sigma=1+\frac{\rho_s\Delta_s}{\rho_m\Delta_m}$$
*exactly, in the quasi-static sub-horizon regime, whatever $\rho_s\Delta_s$ does.*

The equality $\mu=\Sigma$ is then a theorem of GR plus one structural property of the settling sector, not an asserted equality. This reframes the problem: the question is no longer "why are $\mu$ and $\Sigma$ equal?" (answered: no anisotropic stress) but "what sector has $\pi=0$, anticorrelated density perturbation, and environmental dependence, stably and causally?" It also explains why every local-field carrier fails: a scalar field's perturbations generically carry effective anisotropic stress in one frame or slip in the other. Fields are $D$-channel exciters by construction. A $\pi$-free sector is fluid-like or constitutive, not field-like, which is precisely the motivating picture -- space as medium rather than fifth-force field -- now with the reason stated.

### 5.3 The price: anticorrelation, and the sign wall

Attenuation $\mu=\eta<1$ requires, by the theorem,

$$\rho_s\Delta_s=(\eta-1)\,\rho_m\Delta_m,$$

i.e. where matter overdensifies, settling density underdensifies relative to its own background: depletion, or anticorrelation. Numerically the right-hand side is about $-0.037\,\rho_m\Delta_m$ at mean density on Branch G, $-0.041\,\rho_m\Delta_m$ in a deep void on Branch G, and a differential of order $-0.01\,\rho_m\Delta_m$ across the connectivity window. Amplitude in the sector's own contrast depends on its background density $\rho_s$, which the ansatz does not fix, an asserted gap: if $\rho_s\approx\rho_{\rm DE}\approx2.17\rho_m$, then $\Delta_s\approx-0.017\Delta_m$ at mean density, a $1.7\%$ anticorrelation, small; if $\rho_s\approx0.1\rho_m$, then $\Delta_s\approx-0.37\Delta_m$, large and surely excluded. A dark-energy-density settling sector is therefore the least-exposed version: vacuum-like in background, settling in perturbation. But a sector with $w_s\approx-1$ exactly has no perturbations at all; $w_s$ must differ from $-1$ enough to permit the anticorrelation while background expansion stays $\Lambda$CDM-like, the same narrow corridor interacting and clustering dark-energy models live in, with their known constraints. The $w_0=-1.05$ leg is separate and tuned (Section 4.3) and must not be conflated with this requirement.

Why is anticorrelation hard? A healthy sector ($c_s^2\geq0$, gravitational coupling only) falls into wells, correlates positively, and gives $\mu>1$: gravity's default response to an added healthy sector is strengthening. Attenuation needs the sector to vacate overdensities. Exchange coupling $Q_\nu$ is fifth-force-like, must be universal and locally screened, and its $\eta(\rho_R,C)$ form is asserted, with stability sign-dependent. Negative $c_{s,\rm eff}^2$ evacuates but is gradient-unstable. A nonlocal constitutive kernel makes anticorrelation definitional -- settled regions have less unsettled density left -- with covariance/causality owed. Passivity fixes only the imaginary response sign. The kernel is the picture stated carefully: a postulate, not a construction.

## 6. Pricing the price: evacuation-budget floor and stability scan

Section 5.3 states what must happen; this section prices it. The results correct earlier, larger prices obtained for specific closures, and the correction is recorded against our own previous pricing, in the open.

### 6.1 The evacuation budget and the optimized split floor

Sustaining $\delta\rho_s=(\eta_{\rm rel}-1)\delta\rho_m$ while $\delta_m$ grows at rate $f$ per e-fold requires sector density contrast to be removed from, or prevented from entering, the growing overdensity at the evacuation rate $E\approx f|\eta-1|\delta_m$ per e-fold: about $0.021\,\delta_m$ per e-fold on Branch G in a void ($|\eta-1|=0.04$, $f=0.525$) and $0.0021\,\delta_m$ per e-fold for the Branch L differential ($|\eta_{\rm rel}-1|=0.004$). Inside GR plus fluids, $E$ is paid by exactly two channels: energy exchange $Q_E$, or sector velocity divergence weighted by enthalpy $(\rho_s+p_s)$. There is no third channel.

Earlier prices ($42\%$ of $f$; order-unity gravity) were closure prices, not floors: they fought a specific viscous response, and normalized force to $\rho_s$ rather than enthalpy, the Euler inertia. Budget-only prices are $4.0\%/0.40\%$ of $f$ (G/L, energy-only) and $6.8\%/0.68\%$ of gravity (momentum-only). Paying a fraction $x$ of $E$ through energy exchange and $(1-x)$ through sector velocity gives matter mismatches $\varepsilon_E=x|\eta-1|$ as a fraction of $f$ in continuity and $\varepsilon_F\approx(1-x)\cdot6.8\%$ (G) / $(1-x)\cdot0.68\%$ (L) as a fraction of gravity in the Euler equation, the latter including an order-unity factor $\kappa\approx1.5$ for pattern growth and Hubble damping. Equalizing the mismatches at $x\approx0.63$ holds both at

$$\varepsilon_E\approx\varepsilon_F\approx2.5\%\ {\rm (Branch\ G)},\qquad 0.25\%\ {\rm (Branch\ L)},$$

with $\kappa\in[1,2]$ moving the Branch G floor only to $2.1$--$2.8\%$. The sign structure is fixed: both channels push the observable mismatch the same way, enhancing growth or infall while lensing is weakened, so there is no sign choice in which backreaction mimics $\eta$ in growth while lensing shows $\eta$ at gross flow equal to the budget.

The floor is a lower bound under ideal tuning, not a model. Its assumptions are asserted idealizations: sound speed tuned per environment so the pressure gradient cancels gravity in the sector Euler equation at the scale of interest ($c_s^2\sim10^{-6}$); no viscous pressure response; $\eta$ slowly varying ($\tau\gtrsim H^{-1}$); exchange form reverse-engineered to track $\eta(\rho_R,C)$ and smoothed $\delta_m$; and phantom enthalpy, $|1+w_s|=0.05$, with the ghost question deferred to Section 8. Consequences differ by branch. Branch G's $2.5\%$ mismatch against a $4\%$ signal, with the wrong correlation structure (it widens the growth--lensing split), is a fingerprint comparable to the signal: a prediction if owned, a failure if clean $\mu=\Sigma$ is claimed, and Branch G does not survive fingerprint purity inside GR plus fluids. Branch L's $0.25\%$ floor sits below its $0.4$--$1.1\%$ differential signal: bookkeeping does not kill it, and its killers, if any, are stability, readout, and PPN, not Bianchi bookkeeping. The corrected statement is that Branch L is a quantitatively priced phenomenology with named killers, instead of a bookkeeping impossibility.

Behind the floor stands a conditional no-go: GR + perfect-fluid sector ($\pi_s=0$) + $c_s^2\geq0$ + non-negative enthalpy + EP-clean matter + sustained anticorrelation is impossible (wrong sign; clean matter forces $Q_\nu=0$). Relaxing cleanliness gives the floor; relaxing enthalpy (phantom) fixes the sign where ghost/doom is owed. Gravity-sector placement (kernel/emergent metric, matter exactly conserved) evades the floor by leaving its assumptions, owing stability, PPN, and readout as before: enumerated, not constructed.

### 6.2 Classical stability scan of the floor configuration

We scanned the linearised floor configuration: state $[\delta_m,\theta_m/\mathcal{H},\delta\rho_s/\bar\rho_m,\theta_s/\mathcal{H}]$, $\Omega_m=0.31$, $\Omega_s=0.69$, $f=0.525$, $k/\mathcal{H}=890$, split exchange $x$, phantom $w_s$, $c_s^2$, relaxation $\gamma$ to target (closure and force asserted, Section 6.1). Grid: L/G $\times$ $x\in\{0,0.3,0.63,0.8,1\}$ $\times$ $w_s\in\{-1.01,-1.05,-1.10\}$ $\times$ $c_s^2\in\{0,10^{-7},\dots,10^{-4}\}$ $\times$ $\gamma\in\{0,0.5,1,2,5\}$, 600 points per branch. Instability: eigenvalue Re $>f+0.05$ or $|$Im$|>5$ per e-fold (conservative; frozen-coefficient growing mode $\approx0.26$).

Results: at the floor point ($x=0.63$, $w_s=-1.05$, $c_s^2=10^{-6}$) the configuration is classically stable on both branches for all $\gamma$ scanned, with eigenvalues (at $\gamma=1$) $\{0.260,-1.794,-1.267\pm0.878i\}$ on Branch L and $\{0.266,-1.790,-1.266\pm0.867i\}$ on Branch G: no tachyon, no fast gradient mode, sector modes damped-oscillatory with decay over about $1.3$ e-folds. Across the grid, $525/600$ points ($87.5\%$) are classically stable per branch with identical Branch L/G pattern; all unstable points are at $c_s^2=10^{-4}$, the fast-oscillation detuning expected when the sound-speed tuning is scale-specific. Stability holds for $c_s^2\leq10^{-5}$ at the scanned wavenumber for all $x$, $w_s$, $\gamma$, including $\gamma=0$, so expansion feedback is not load-bearing for classical stability in this closure. Varying $k/\mathcal{H}$ from $90$ to $1800$ at the floor point remains stable throughout, the oscillation frequency growing proportionally to $k$.

The caveat is essential and is not a footnote: every grid point has phantom enthalpy, $\rho_s+p_s<0$. Classical fluid-effective-field-theory stability is not a healthy completion; a canonical scalar completion of a phantom sector is a ghost, with Hamiltonian unbounded below in known completions. The scan removes one named danger -- classical gradient or tachyon blow-up at floor amplitudes -- and leaves the quantum/completion danger standing. It also leaves the equivalence-principle exposure explicit: $\varepsilon_F$ is a fifth-force fraction of gravity at environment scale if universal, and extrapolated unscreened to local scales, $0.25\%$ (L) or $2.5\%$ (G) is excluded by orders of magnitude against Cassini [18]. Survival requires the asserted patch-constancy and scale-bridging of Section 3.2, a mechanism owed, or dark-matter-only selectivity, asserted, which converts the violation into a dark-matter--baryon differential acceleration, testable in principle and unbuilt.

## 7. Predictions with kill criteria, and relation to established theories

Table 2 states the prediction set. Magnitudes and signs are the conjecture stated exactly; current status and timelines are measurement-readiness estimates, not promises. Only claims present in the underlying formulation are listed; the response-time-dependent items (8--10) carry the unfrozen $\tau$ of Section 4.4 and are sign predictions until $\tau$ is frozen.

**Table 2.** Predictions and kill criteria.

| # | Prediction | Magnitude / sign | Timeline | Kill criterion |
|---|---|---|---|---|
| 1 | Connectivity split at fixed density, $\rho_R=10$--$17\bar\rho$, connected ($d<2$ Mpc) vs isolated ($d>5$ Mpc), in both $\mu$ and $\Sigma$ | +1.05--1.13%, connected stronger; fork-invariant | Hint 2027--29; verdict 2030s (mock control $\leq0.2\%$) | Split absent, wrong sign, or in one of $\mu,\Sigma$ only, at $\sigma\leq0.3\%$ |
| 2 | No slip where attenuation present, $\gamma_{\rm slip}=1$ | Exact, asserted; master discriminator | Percent-level slip: 2030s | Slip at attenuation scale |
| 3 | Sign: thin/isolated weaker | Opposite to standard screening | Any environment-split measurement at % precision | Stronger gravity in thin regions at fixed density |
| 4 | $w_0=-1.05\pm0.02$, no phantom crossing (separate leg, Section 9) | Frozen earlier record | Complete Euclid DR1, mid-2027, with CMB+SNe | $w_0$ outside band, or established crossing |
| 5 | Global $\mu=\Sigma$ at mean density (Branch G only) | 0.9627; growth suppression 0.4--9% by turn-on | Already pressured | Environment-mapped analysis excluding 0.9627 (mapping not yet done) |
| 6 | Void contrast (Branch L) | $\sim0.4\%$ weaker vs surroundings; not the dead void-size leg | % era 2030s | Wrong-sign void lensing/dynamics at sub-% precision |
| 7 | Scale step in $\mu=\Sigma$ (Reading R only) | $\sim+1\%$ across $k\sim0.5\ {\rm Mpc}^{-1}$ near crossover | 2030s | Step absent kills R (S survives); step present kills pure S |
| 8 | Hysteresis: younger environments weaker at fixed $(\rho_R,C)$, in both probes with shared lag | Sign fixed; magnitude set by unfrozen $\tau$ | 2030s; degenerate with assembly bias | Older-weaker sign, or lag in one probe only |
| 9 | Phase lag / redshift drift of $\eta$ at fixed environment | Toward 1 at late times if $\tau\sim H^{-1}$ | Unconstrained now | Wrong-sign drift kills settling reading |
| 10 | High-frequency $\mu\to1$; GW unattenuated, $c_T=c$, no GW distance deviation posited | Transition at $\omega\sim1/\tau$ | Standard sirens 2030s | Frequency-dependent GW attenuation, or large GW-distance deviation with no environment split |
| 11 | No anisotropic slip aligned with filament or $\nabla C$ direction; common-mode $\eta$ noise in dynamics and lensing | Single-channel consequences (Section 5.1) | 2030s | Direction-dependent slip correlated with web geometry; independent $\mu/\Sigma$ noise floors |
| 12 | $\dot G/G=0$ at fixed environment; PPN $=$ GR | By construction (Section 3.2) | Already consistent | Local variation or slip at forbidden levels |

Pre-committed refusals are part of the prediction set, recorded so the theory cannot later claim what it cannot reach. Settling does not explain the matter-dipole excess: $\eta$ gradients give a bulk flow of order $3\ {\rm km\,s^{-1}}$ and a count dipole $\lesssim4\times10^{-4}$ against an observed excess of order $8\times10^{-3}$, short by a factor of roughly $20$--$200$. The CMB dipole is untouched by the ansatz. No dark-matter phenomenology is claimed.

Feasibility is stated without inflation. A connectivity test was designed and frozen in December 2026 (groups, 2 Mpc density, $C(d)$ split, $z=0.1$--$0.5$, kill criteria pre-committed) and its first stage returned a park verdict: available group/filament catalogues end near $z\approx0.2$, leaving most of the frozen window empty, and residual GR assembly-bias fake splits after matching are estimated at $1$--$3\%$, comparable to the $1.05$--$1.13\%$ signal and several times the pre-committed park threshold. Differential uncertainty is roughly $3$--$6\%$ today, improving through Euclid releases to perhaps $0.5$--$1\%$ only in the Euclid-plus-LSST era with mature assembly-bias modelling. A clean kill at $\sigma\leq0.3\%$ may never be reachable with galaxy--galaxy lensing plus satellite kinematics. Parked is not dead, and untested is not supported.

Relation to established theories mostly sharpens the obstruction. RT nonlocal gravity [11,12] is the mirror image: horizon memory, near-no-slip percent-level $\mu\approx\Sigma$ but *stronger*, time-only, no environment dependence (5 Mpc modulation suppressed by $\sim10^6$), and a possible large GW-distance deviation not posited here. It fails as carrier on sign, environment, and scale, while proving nonlocal memory can give near-equal $\mu\approx\Sigma$ without a local fifth force. Screening/scalar--tensor theories [5--8] fail on sign and give $\Sigma=1$, $\mu\geq\Sigma$. Emergent/thermodynamic gravity [13--17] is the natural derivation home, currently an address, not a building. RT strengthens gravity $\sim1\%$; this law weakens it $1$--$4\%$ by branch/environment. Both cannot be right about the sign.

## 8. The open problem: obstruction as contribution

The obstruction is stated as a result, not hidden as a defect. A referee who rejects the phenomenology can still evaluate, and potentially use, the exact statement of what is missing.

### 8.1 Trilemma and gradient-energy exclusion

No healthy local carrier occupies weaker + no-slip + environmental. Weaker + no-slip + healthy local dynamics gives $\mu(t)$ only, with no $\rho_R$ or $C$ dependence. Weaker + environmental via a local field gives a fifth force, slip, and PPN and gradient-energy problems; conformal structure forces $\Sigma=1$, $\mu\geq\Sigma$. Standard screening gives stronger gravity in voids, the wrong sign. And $C(d)$ is nonlocal (distance to the filament skeleton), so no local source $J(\rho_R,C)$ exists to begin with. Vector and dipole carriers and horizon nonlocality were checked separately and fail on sign, anisotropy/slip, or scale. The wall is not a failure of imagination: conformal couplings moving $\Psi$ and $\Phi$ oppositely is a theorem-like feature of quadratic couplings, and the ansatz needs them moved together, environmentally, weaker.

Quantitatively, a canonical scalar holding the required profile ($\Delta\chi\sim0.01$ over the 5 Mpc connectivity window, up to $0.04$ mean-to-dense on Branch G) carries gradient energy of order $13$--$211\,\rho_c$. Suppressing the kinetic coefficient lowers gradient energy but raises coupling and slip into strong-coupling problems; a negative coefficient is a ghost. Percent-level spatial Planck-mass variation over 5 Mpc is excluded the same way. Environmental variation at gravitational strength is the hard kind, dimensionally: the field varies by about $1\%$ over Mpc scales and the Planck mass is the only scale a gravitational quadratic action provides.

### 8.2 What remains owed, in order

Four named items constitute the remaining obstruction. (1) *Phantom-enthalpy completion:* the priced floor of Section 6 requires $\rho_s+p_s<0$; classical stability in a fluid effective description does not supply a healthy completion, and ghost/doom stability is owed and unproven. This is the hardest line for Branch L. (2) *Environmental readout:* the exchange, sound-speed tuning, and $\eta(\rho_R,C)$ itself know the smoothed density, connectivity, and growth rate by construction; no covariant definition of $C(d)$ or causal readout mechanism exists. (3) *PPN scale-bridging:* why AU scales are exactly Einsteinian inside a 2--5 Mpc readout is asserted patch-constancy, not mechanized, and the unscreened extrapolation of the floor mismatch is excluded by Cassini. (4) *Constants:* $0.04186$, $10\bar\rho$, $5$ Mpc, the $1/3$ floor, and the floor configuration's tuning parameters are calibrated or reverse-engineered, confessed in Sections 3.1 and 6.1. Branch G additionally fails fingerprint purity at its $2.5\%$ floor inside GR plus fluids; its survival needs the gravity-sector loophole of Section 6.1 or owning the fingerprint as a different, more exposed theory.

Underived, complete list: constants and saturation coefficients; sign; covariant $\mu=\Sigma$; $T^{\rm settle}$/$Q_\nu$ from first principles; causal connectivity, $\tau$, redshift evolution; smoothing, $d$, Branch L reference; turn-on/averaging; $w_0$ from settling; PPN mechanism; tensor sector; Reading S/R from principle; quantum-gravity connection beyond analogy. Asserted steps are labelled in place (insertion, $\pi=0$ postulate, universality, operational definitions, relaxation dynamics, calibrated constants, tuned $w$ leg); derived here are the profile/fork arithmetic, reciprocity counterexample, conditional theorem, floor, scan, and exclusions as applied.

### 8.3 Collaborator questions

The missing derivation is isolated to questions a qualified person could attack, each answerable either way as a result. (1) *Single channel:* construct a stable, causal, equivalence-principle-safe sector with $\pi_{\rm settle}=0$ whose density perturbation anticorrelates as $\delta\rho_s=(\eta(\rho_R,C)-1)\delta\rho_m$ at the Section 6 floor, or prove that anticorrelation plus $\pi=0$ plus stability forces slip, a ghost, or a fifth force beyond that floor. (2) *Sign-flipped polarization:* build a dipolar medium with the attenuation sign, stably, or prove stability is necessarily lost. (3) *Mesoscopic memory:* determine whether a retarded memory kernel with mesoscopic environmental weighting can produce $\mu=\Sigma<1$ without slip or a dynamical ghost, or whether transverse-projection structure forces horizon-scale, time-only strengthening. Ranked practical deliverables: environment-dependent $\mu$--$\Sigma$ in a Boltzmann code, converting Branch G pressure into a number; mock assembly-bias control at $\leq0.2\%$, un-parking the connectivity test; a covariant completion attempt deriving no-slip or proving its slip; derivation or refutation of the saturation coefficients from a specified microscopic model, with $\tau$; and turn-on history from modified-gravity $N$-body simulation with the constitutive law inserted.

## 9. Frozen record, evolved formulations, and lineage

This phenomenology must not be confused with the author's earlier timestamped records, which are cited only to keep them distinct. The frozen Theory of Equilibrium v5.0 preregistration [2] stated three legs: void size excess $+4.28\%$, dwarf galaxy excess $+2\%$, and $w_{\rm eff}=-1.05$. Their current status is reported without revision: the void leg is effectively dead on paired simulations (about $-0.8\%$, opposite sign to the preregistered $+4.28\%$); the dwarf leg is unsecured; and $w_0=-1.05$ is the only live leg, decided by complete Euclid DR1 with CMB and supernovae, against the current DESI-leaning trend (Section 4.3). The attenuation law of Section 3, with its connectivity dependence, is an evolved formulation relative to v5.0, labelled evolved and never presented as solving or deriving the frozen record. A separate evolved model, Charge-Balance Equilibrium v2.1 [23], is not this framework, is not evidence for it, and its original benchmark is excluded by a galactic-warp recast, as stated in that record. Related records [21,22] are likewise distinct. Confirmation of the present law would not retroactively confirm the frozen legs, and death of the $w$ leg would not kill the attenuation leg; the frozen record's value is that it cannot be edited to match the answer, and dead parts are not quietly dropped from it.

Falsification and confirmation follow Table 2 leg by leg; confirmation of the law would not confirm the picture as mechanism, and would license no retro-fitting, branch/reading switching, or dipole/dark-matter claims.

## 10. Conclusion

Gravity weaker where the web is thin, equally for matter and light, with no slip, is a precise, exposed, and currently carrierless claim. This paper has stated it as evaluable phenomenology: a constitutive law with calibrated constants and a named normalization fork, Branch L primary; a conditional theorem showing that zero anisotropic stress is exactly the structure no-slip requires, at the price of anticorrelation; a corrected, bounded price for that anticorrelation, about $0.25\%$ mismatch on the primary branch, with a classically stable corner and a phantom-enthalpy completion still owed; and predictions with kill criteria, the sharpest being a $1.05$--$1.13\%$ connectivity split at fixed density, the screening-opposite sign, and zero slip. The obstruction -- phantom completion, environmental readout, PPN scale-bridging, calibrated constants -- is the open problem, stated exactly enough to be attacked or to be used in a no-go proof. The author requests a straight scientific verdict, positive or negative.

## Declarations

**Author contribution.** T. M. Zimmer is the sole author and is responsible for the framework, the frozen numbers, the calculations reported, and this manuscript.

**Funding.** None. This work received no funding from any agency, institution, or commercial source.

**Competing interests / conflict of interest.** The author declares no competing interests and no conflicts of interest.

**Data availability.** No new data were created or analysed in this study. The stability scan of Section 6.2 is a calculation from inputs stated in the text and is reproducible from them. All quantitative predictions cited are from the author's public timestamped records [1,2,21--23]; all other results cited are from the published literature in the References. Euclid and DESI results cited are public [19,20,24].

**Preprint and related records.** An earlier, shorter version of this work is available as a Zenodo preprint, version 2, DOI 10.5281/zenodo.25248968 [1]. Related records, kept distinct: Theory of Equilibrium v5.0 preregistration, DOI 10.5281/zenodo.23305333 [2]; covariant theory paper, DOI 10.5281/zenodo.23305968 [21]; $w_{\rm eff}$ definition note, DOI 10.5281/zenodo.23891826 [22]; Charge-Balance Equilibrium v2.1, DOI 10.5281/zenodo.25134950 [23], a separate evolved model whose original benchmark is excluded. This manuscript is not published elsewhere and is not under consideration elsewhere.

**AI assistance.** The author used AI assistance (Muse, Meta) for manuscript drafting, editing, literature checking, and calculations. All ideas, claims, and frozen predictions are the author's; the author reviewed and approved the final text and takes full responsibility for its content. No AI system is an author.

**Author note.** The author is an independent researcher with no formal education and no institutional affiliation. No degree, affiliation, or credential is claimed.

## References

[1] T. M. Zimmer, Space Is the Engine: Equilibrium Settling as a Framework for Gravity, Zenodo preprint, version 2 (2026), doi:10.5281/zenodo.25248968.

[2] T. M. Zimmer, Theory of Equilibrium v5.0 preregistration, Zenodo (2026), doi:10.5281/zenodo.23305333.

[3] B. P. Abbott *et al.* (LIGO Scientific Collaboration and Virgo Collaboration), Observation of gravitational waves from a binary black hole merger, *Phys. Rev. Lett.* **116** (2016) 061102, doi:10.1103/PhysRevLett.116.061102, arXiv:1602.03837.

[4] C. M. Will, The confrontation between general relativity and experiment, *Living Rev. Relativ.* **17** (2014) 4, doi:10.12942/lrr-2014-4, arXiv:1403.7377.

[5] J. Khoury and A. Weltman, Chameleon fields: Awaiting surprises for tests of gravity in space, *Phys. Rev. Lett.* **93** (2004) 171104, doi:10.1103/PhysRevLett.93.171104, arXiv:astro-ph/0309300.

[6] C. Burrage and J. Sakstein, Tests of chameleon gravity, *Living Rev. Relativ.* **21** (2018) 1, doi:10.1007/s41114-018-0011-x, arXiv:1709.09071.

[7] A. Joyce, B. Jain, J. Khoury and M. Trodden, Beyond the cosmological standard model, *Phys. Rep.* **568** (2015) 1, doi:10.1016/j.physrep.2014.12.002, arXiv:1407.0059.

[8] A. De Felice and S. Tsujikawa, f(R) theories, *Living Rev. Relativ.* **13** (2010) 3, doi:10.12942/lrr-2010-3, arXiv:1002.4928.

[9] L. Amendola, M. Kunz and D. Sapone, Measuring the dark side (with weak lensing), *J. Cosmol. Astropart. Phys.* **2008**(04) (2008) 013, doi:10.1088/1475-7516/2008/04/013, arXiv:0704.2421.

[10] J. N. Dossett, M. Ishak and J. Moldenhauer, Testing general relativity at cosmological scales: Implementation and parameter correlations, *Phys. Rev. D* **84** (2011) 123001, doi:10.1103/PhysRevD.84.123001, arXiv:1109.4583.

[11] M. Maggiore, Phantom dark energy from nonlocal infrared modifications of general relativity, *Phys. Rev. D* **89** (2014) 043008, doi:10.1103/PhysRevD.89.043008, arXiv:1307.3898.

[12] M. Maggiore and M. Mancarella, Nonlocal gravity and dark energy, *Phys. Rev. D* **90** (2014) 023005, doi:10.1103/PhysRevD.90.023005, arXiv:1402.0448.

[13] T. Jacobson, Thermodynamics of spacetime: The Einstein equation of state, *Phys. Rev. Lett.* **75** (1995) 1260, doi:10.1103/PhysRevLett.75.1260, arXiv:gr-qc/9504004.

[14] T. Padmanabhan, Thermodynamical aspects of gravity: New insights, *Rep. Prog. Phys.* **73** (2010) 046901, doi:10.1088/0034-4885/73/4/046901, arXiv:0911.5004.

[15] E. Verlinde, On the origin of gravity and the laws of Newton, *J. High Energy Phys.* **2011**(04) (2011) 029, doi:10.1007/JHEP04(2011)029, arXiv:1001.0785.

[16] A. D. Sakharov, Vacuum quantum fluctuations in curved space and the theory of gravitation, *Dokl. Akad. Nauk SSSR* **177** (1967) 70; English translation, *Sov. Phys. Dokl.* **12** (1968) 1040; reprinted in *Gen. Relativ. Gravit.* **32** (2000) 365.

[17] T. Jacobson, Entanglement equilibrium and the Einstein equation, *Phys. Rev. Lett.* **116** (2016) 201101, doi:10.1103/PhysRevLett.116.201101, arXiv:1505.04753.

[18] B. Bertotti, L. Iess and P. Tortora, A test of general relativity using radio links with the Cassini spacecraft, *Nature* **425** (2003) 374, doi:10.1038/nature01997.

[19] Y. Mellier *et al.* (Euclid Collaboration), Euclid: I. Overview of the Euclid mission, *Astron. Astrophys.* **697** (2025) A1, doi:10.1051/0004-6361/202450810, arXiv:2405.13491.

[20] ESA, Euclid DR1 timeline and DR1-Foundation release (12 November 2026; full DR1 expected mid-2027), https://www.cosmos.esa.int/web/euclid/dr1-timeline (accessed December 2026).

[21] T. M. Zimmer, Covariant theory paper, Zenodo (2026), doi:10.5281/zenodo.23305968.

[22] T. M. Zimmer, w_eff definition note, Zenodo (2026), doi:10.5281/zenodo.23891826.

[23] T. M. Zimmer, Charge-Balance Equilibrium v2.1, Zenodo (2026), doi:10.5281/zenodo.25134950.

[24] A. G. Adame *et al.* (DESI Collaboration), DESI 2024 VI: Cosmological constraints from the measurements of baryon acoustic oscillations, *J. Cosmol. Astropart. Phys.* **2025**(02) (2025) 021, doi:10.1088/1475-7516/2025/02/021, arXiv:2404.03002.

[25] M. Chevallier and D. Polarski, Accelerating universes with scaling dark matter, *Int. J. Mod. Phys. D* **10** (2001) 213, doi:10.1142/S0218271801000822, arXiv:gr-qc/0009008.

[26] E. V. Linder, Exploring the expansion history of the universe, *Phys. Rev. Lett.* **90** (2003) 091301, doi:10.1103/PhysRevLett.90.091301, arXiv:astro-ph/0208512.
