# Constraint Shadow Tomography (CST)

*Mathematical research brief — 28 November 2026*

Inference, observation design and necessary resources

## 1. Current definition

CST is task-conditioned inverse constraints, certified experiment design, and selective proof revision. It determines what incomplete evidence forces about an unobserved system, which additional observations can resolve a goal, and which conclusions remain justified as evidence changes. The modern NRH formulation treats CST as a nonempty compatible-model shadow with licensed, goal-relevant probes. [1–3]

**Central principle:** Certifying the answer to a task does not require uniquely reconstructing the hidden mechanism. It requires agreement on that answer across all admissible worlds.

## 2. Mathematical core

Let $M$ be the declared model class, $E$ the evidence, and $T:M\to Y$ the task readout. Define the compatible-model shadow

$$
S(E)=\{w\in M:w\models E\}.
$$

For $S(E)\ne\varnothing$, a Boolean proposition $p$ is necessary if $S(E\land\neg p)=\varnothing$, possible if $S(E\land p)\ne\varnothing$, and excluded if $S(E\land p)=\varnothing$. An empty shadow signals inconsistent evidence or a failed model contract, not vacuous certification.

$$
\text{Task determined}\iff S(E)\ne\varnothing\land |T(S(E))|=1.
$$

A pair $u,v\in S(E)$ with $T(u)\ne T(v)$ certifies nondetermination. If every licensed static deterministic probe gives identical results on the pair, no finite adaptive policy using only that menu can always resolve the task.

## 3. Simple worked example

Suppose hidden Boolean variables $x,y$ satisfy $x\lor y=1$. The shadow is $\{(1,0),(0,1),(1,1)\}$. The task $T=x\lor y$ is already determined, despite three possible hidden states. The task $T'=x$ is not: $(1,0)$ and $(0,1)$ disagree. A licensed exact observation of $x$ resolves $T'$ without necessarily identifying $y$.

CST also distinguishes fault diagnosis from task resolution: under a valid conflict-set model, minimal diagnoses are subset-minimal hitting sets. A minimum-cost diagnosis is a different optimization problem; neither alone identifies the actual mechanism.

## 4. Adaptive acquisition and resource certificates

For a licensed action $a$ in a finite hidden-state system, let $K_a(w)$ be the nonempty joint support of observations and successor states. An action must be legal in every surviving world. The updated shadow is

$$
S_{a,o}=\{w':\exists w\in S,(o,w')\in K_a(w)\}.
$$

Discard impossible outcomes only. For bounded horizon $h$, nonnegative public cost $c$, and a certified stopping goal, the exact worst-case cost obeys

$$
V_{h+1}(S)=
\begin{cases}
0 & \text{if stopping is certified},\\
\min_{a\text{ legal}}\max_{o:S_{a,o}\ne\varnothing}[c(S,a,o)+V_h(S_{a,o})] & \text{otherwise}.
\end{cases}
$$

Here $V_0=0$ at stopping states and $+\infty$ elsewhere; no legal action means $+\infty$. The finite-horizon recurrence follows by induction over the first action and all possible outcomes. It admits enabling actions even when they do not immediately shrink the shadow. [3]

**Lower-bound certificate.** For deterministic fixed-world probes, if a potential $\ell$ is nonpositive at stopping states and every legal progress query $q$ admits an outcome satisfying

$$
\ell(S)\le c(q)+\ell(S_{q,o}),
$$

then any complete finite policy has worst-case realized cost at least $\ell(S_{\mathrm{start}})$. Following the witnessing outcomes telescopes the inequalities. This is not automatically a worst-case expected-cost bound for randomized policies against an oblivious world. [2,3]

## 5. What must be preserved

**Joint evidence:** a persistent fair bit $B$ yields identical individual marginals in $(B,B)$ and $(B,1-B)$, but their joint parity distinguishes the mechanisms. Independent marginal summaries can erase the decisive constraint.

**Selective revision:** retain proof dependencies and scope; withdraw or recheck affected certificates when evidence, rules or epochs change.

**Abstraction:** a GBC quotient preserves robust decisions and costs only when goal, legality, joint successor support and relevant costs are preserved. [1–3]

## 6. Status and current frontier

The historical F10 record reports 109/109 scoped nodes, 12 contracts, nine stages and 14 adversarial classes. The November 23–25 extensions establish scoped finite results, not an unrestricted inference engine; independent verification of the later NRH synthesis remains pending. No general polynomial-time guarantee follows. Recent WPC-13.15 research reports CST/GBC application to irreducible resource lower bounds; the unrestricted Gap-MCSP lower bound remains open. That application is not a replacement definition or a proof of $P\ne NP$. [4]

## Project sources

1. URE Unified Novel Mathematics Human and AI Guide, §5 (Nov 23 Library copy).
2. Victor Math Full Toolkit Razor Edge, §4 (Nov 23).
3. NRH_U_CURRENT.md, U08-T2–T4 and U14-T3/T9 (Nov 25 checkpoint and subsequent preserved derivations).
4. Nov 28 WPC-13.15 handoff; frontier reported in recent project context, not independently reopened here.

This brief is a synthesis, not a new theorem or independent certification.

*Victor Math / NRH research brief*
