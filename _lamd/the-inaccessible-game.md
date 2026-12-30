---
title: "The Inaccessible Game"
week: 8
layout: lecture
date: 2026-12-01
venue: FW26, William Gates Building
room: FW26
transition: None
abstract: >
  Final session: Quiz 4 and Worksheet 4 in, then an unassessed research
  lecture on The Inaccessible Game. Building directly on the course's
  machinery — Shannon entropy, MaxEnt, exponential families, Fisher
  geometry, and the natural gradient of entropy — we ask what
  mathematical structure is forced on a self-governing system that
  cannot appeal to external arbitration (the no-barber principle).
  Lawvere diagonalisation and the Baez–Fritz–Leinster information-loss
  axioms motivate information isolation ($I + H = C$) and constrained
  entropy ascent; a GENERIC-like split into dissipative and reversible
  dynamics appears on linearisation; the classical origin obstruction
  ($I = C$ with $H = 0$) forces a move to noncommutative probability,
  von Neumann entropy, and the matrix exponential family. Entropy time
  and emergent Gibbs Hamiltonians remain ongoing work in the notes.
  Course close: entropy forbids; probability prescribes. Post-quiz
  material is not examined.
author:
- given: Neil D.
  family: Lawrence
  institution: University of Cambridge
  url: http://inverseprobability.com
outcomes: [LO11, LO12, LO13]
duration_hours: 2
type: lecture
worksheet_due: W4
in_class_test:
  id: Q4
  duration_minutes: 10
  timing: start
reading:
  - title: "A Characterization of Entropy in Terms of Information Loss"
    author: "Baez, Fritz and Leinster"
    chapter: "whole paper (2011)"
    estimated_hours: 1
    required: false
  - title: "A Functorial Characterization of von Neumann Entropy"
    author: "Parzygnat"
    chapter: "whole paper (2022)"
    estimated_hours: 1
    required: false
  - title: "Quantum Computation and Quantum Information"
    author: "Nielsen and Chuang"
    chapter: "Chapter 11 (von Neumann entropy)"
    estimated_hours: 1
    required: false
  - title: "The Atomic Human"
    author: "Lawrence"
    chapter: "Chapter 1"
    estimated_hours: 0.5
    required: false
---

\notes{Worksheet 4 is due at the start of this session (before Quiz 4). Quiz 4 occupies the opening block and examines Weeks 6--7: Fisher versus Shannon $H$; Good Regulator overview and goal measure; Shannon capacity and DPI; Landauer / bandwidth. Everything after the quiz is unassessed: rather than introducing new examinable material, we take the machinery built across Weeks 1--7 and follow it into active research on self-governing systems — *The Inaccessible Game* — before closing the course. The live spine after the quiz is no-barber / Lawvere, Baez information-loss axioms, information isolation and $I+H=C$, constrained entropy ascent with Fisher geometry, the classical origin obstruction, and the move to von Neumann / matrix exponential family. Schottky stalls and conserved Gibbs Hamiltonians stay in the notes as ongoing work.}

\subsection{This Session}

\slidesincremental{
* Quiz 4 (ten minutes); Worksheet 4 in
* Unassessed research lecture: *The Inaccessible Game*
* No-barber / Lawvere $\to$ Baez axioms $\to$ information isolation ($I + H = C$)
* Constrained entropy ascent $\to$ classical origin obstruction $\to$ von Neumann
* Course close: entropy forbids; probability prescribes
}

\sessionstart{10:05}
\sessionlength{110}

\notes{
**Time plan.** The slot is 10:05--11:55 (110 minutes, not 120). Post-quiz material is not examined.

| Clock | Block |
|------:|-------|
| 10:05--10:15 | Quiz 4 (paper); collect Worksheet 4 |
| 10:15--10:50 | No-barber, Lawvere, Baez axioms, information isolation ($I+H=C$) |
| 10:50--11:00 | Break |
| 11:00--11:45 | Constrained ascent, GENERIC-like split, origin obstruction, von Neumann / matrix exp family |
| 11:45--11:55 | Course close; Week 1 answer |
}

\classtimertitled{10:05}{Quiz 4}

\subsection{Quiz 4}

\blocktime{10}{Quiz 4 (paper); collect Worksheet 4}

\notes{Ten questions on Weeks 6--7: Fisher $I(\theta)$ versus Shannon $H$ (Week 6); GRT overview ($D,S,A,Z$; $\min H(Z)$; $H(A\mid S)=0$ with both caveats); goal measure / $r=-\ln(\mathrm{d}\nu/\mathrm{d}\lambda)$; Shannon $R\le C$ and DPI statement/moral; plus Landauer / bandwidth tools for LO13. Single-answer multiple choice. Post-quiz material today is not examined.}

\slidesincremental{
* Paper; no notes, no network, no LLMs
* Ten minutes
* Worksheet 4 in as you sit
}

\include{_iei/includes/iei-notebook-setup.md}

\subsection{From the Course to Active Research}

\blocktime{35}{No-barber principle, Lawvere diagonalisation, Baez axioms, and information isolation ($I + H = C$)}

\notes{With Quiz 4 done, there is no further assessed material in the module. That frees us to ask where the tools you have built this term actually lead when pushed to their foundations. Over the last seven weeks we have assembled:

- **Weeks 2--4**: Shannon entropy $H$, grouping / coarse-graining, and the information game.
- **Weeks 5--6**: Jaynes' MaxEnt, the exponential family ($\psi = \log Z$, $\boldsymbol{\eta} = \nabla\psi$, Fisher metric $G = \nabla^2\psi$), and the natural gradient of entropy $\nabla^{\mathrm{nat}} H = -\boldsymbol{\theta}$.
- **Week 7**: Channels, the data-processing inequality, and the Good Regulator's focus on what an agent can represent from within.

Today we apply that exact toolkit to a foundational question: *what mathematical structure is forced on a system that must govern itself, with no external referee?*}

\speakernotes{Frame the transition clearly: everything from here on is unassessed. We are taking the exact objects from Weeks 2--7 — Shannon entropy, KL/MI, exponential families, Fisher $G$, and $\nabla^{\mathrm{nat}} H = -\boldsymbol{\theta}$ — and seeing what happens when you demand that a physical or informational system be self-governing.}

\include{_information-game/includes/munchkin-provision.md}

\subsection{A Tautology}

\notes{> Self-governing systems cannot refer to external arbitration.}

\slides{> Self-governing systems cannot refer to external arbitration.}

\notes{While this is a tautology, we can formalise it through information theory. The rules of physics cannot pause to consult an external referee outside the system. The question is whether formalising this tautology forces a specific mathematical structure.}

\speakernotes{A rule of physics cannot pause and check VAR — an external decision made outside the game. A self-sustaining dynamical system has to be self-adjudicating. Let's see what mathematical teeth this tautology has.}

\include{_information-game/includes/no-barber-principle.md}

\include{_maths/includes/lawvere-diagonalisation.md}

\include{_information-game/includes/baez-information-loss-axioms.md}

\include{_information-game/includes/inaccessible-game-set-up.md}

\include{_information-game/includes/information-isolation.md}

\include{_physics/includes/classical-observer-velocities.md}

\include{_information-game/includes/observer-inaccessible-entropy.md}

\notes{Recall from Week 5 that mutual information is the KL divergence between a joint distribution and the product of its marginals, $I(X;Y) = D_{\mathrm{KL}}(p(x,y) \,\|\, p(x)p(y))$. Extending that to $N$ variables gives Watanabe's multi-information $I = \sum_{i=1}^N h_i - H$, which turns the conservation of marginal entropies into the trade-off $I + H = C$.}

\speakernotes{Callback to Week 5: students already know mutual information as KL to the product of marginals. Multi-information is the same object for $N$ variables, so $\sum_i h_i = C$ immediately becomes $I + H = C$.}

\include{_physics/includes/i-plus-h-equals-c.md}

\include{_information-game/includes/entropy-configuration-mapping.md}

\blocktime{10}{Break}

\subsection{Dynamics from Weeks 5--6: MaxEnt and Fisher Geometry}

\blocktime{45}{Constrained entropy ascent, classical origin obstruction, quantum geometry, and emergence}

\notes{In Week 5 we maximised Shannon entropy $H(p)$ subject to moment constraints via Lagrange multipliers ($\boldsymbol{\theta} = -\boldsymbol{\lambda}$), deriving the exponential family. In Week 6 we developed its geometry: $\psi(\boldsymbol{\theta}) = \log Z(-\boldsymbol{\theta})$, moment parameters $\boldsymbol{\eta} = \nabla\psi$, Fisher information $G = \nabla^2\psi = \mathrm{Cov}[T]$, entropy $H(\boldsymbol{\theta}) = \psi(\boldsymbol{\theta}) - \boldsymbol{\theta}\cdot\boldsymbol{\eta}$, and the natural gradient of entropy $\nabla^{\mathrm{nat}} H = G^{-1}\nabla_{\boldsymbol{\theta}} H = -\boldsymbol{\theta}$. We now put both moves to work together: instead of static MaxEnt or unconstrained steepest ascent $\dot{\boldsymbol{\theta}} = -\boldsymbol{\theta}$, we enforce the information-isolation constraint $\sum_i h_i = C$ dynamically with a Lagrange multiplier $\nu(\tau)$.}

\speakernotes{Direct callback to Weeks 5 and 6 on the board: in Week 5 we used Lagrange multipliers to maximise $H$ under moment constraints; in Week 6 we proved $H = \psi - \theta\cdot\eta$ and $\nabla^{\mathrm{nat}} H = -\theta$. Here we apply the same Lagrange-multiplier move to the rate of entropy ascent, constraining the flow to preserve $\sum_i h_i = C$.}

\include{_information-game/includes/axiomatically-distinguished-trajectory.md}

\include{_information-game/includes/constrained-entropy-ascent.md}

\newslide{From Static MaxEnt to Constrained Ascent}

\notes{Notice how this mirrors and extends Week 5's MaxEnt under constraints. In Week 5 we maximised $H(p)$ subject to linear moment constraints $\mathbb{E}[f_k] = \mu_k$: the static Lagrange multipliers $\lambda_k$ fixed a single equilibrium distribution in the exponential family ($\boldsymbol{\theta} = -\boldsymbol{\lambda}$, with $\lambda = \beta$ for mean energy). Here we apply the same Lagrange-multiplier construction dynamically: at every point on the exponential family we maximise the *rate* of entropy ascent $\mathrm{d}H/\mathrm{d}\tau$ subject to the nonlinear constraint $\sum_i h_i(\boldsymbol{\theta}) = C$. Because that constraint is nonlinear in $\boldsymbol{\theta}$, the Lagrange multiplier $\nu(\boldsymbol{\theta})$ varies along the trajectory — and it is precisely this state-dependence that generates the antisymmetric, reversible sector when we linearise.}

\slides{
**Week 5 — Static MaxEnt under constraints:**

* Maximise $H(p)$ subject to linear moments $\mathbb{E}[f_k] = \mu_k$
* Static Lagrange multipliers $\boldsymbol{\lambda} = -\boldsymbol{\theta}$ fix an equilibrium state

**Here — Dynamical constrained ascent:**

* Maximise $\mathrm{d}H/\mathrm{d}\tau$ subject to $\sum_i h_i(\boldsymbol{\theta}) = C$
* State-dependent Lagrange multiplier $\nu(\boldsymbol{\theta})$ keeps the flow on the constraint surface
* Its $\boldsymbol{\theta}$-dependence seeds the reversible (antisymmetric) sector
}

\speakernotes{Tie this explicitly back to Week 5's board derivation of MaxEnt. Same Lagrange-multiplier logic, two differences: we constrain the *rate* of entropy increase rather than a single static state, and the constraint $\sum_i h_i = C$ is nonlinear in $\boldsymbol{\theta}$, so $\nu(\boldsymbol{\theta})$ varies with state and produces the reversible part.}

\include{_information-game/includes/generic-like-structure.md}

\include{_information-game/includes/information-relaxation-dynamics.md}

\notes{This brings us to a sharp no-go result — in the same spirit as the entropic no-go theorems we have traced since Week 1. Because conditional Shannon entropy is non-negative (as we used in Week 4's grouping identity), classical probability cannot realise the game's natural origin $I = C, H = 0$ with positive marginals.}

\speakernotes{Callback to Week 1 (*entropy forbids*) and Week 4 (grouping / non-negative conditional entropy): Shannon entropy structurally forbids $H = 0$ with positive marginals.}

\include{_information-game/includes/shannon-origin-impossibility.md}

\notes{Having seen why the state space must become noncommutative, we need the quantum analogue of Week 6's information geometry. The classical exponential family and Fisher metric $G = \nabla^2\psi$ generalise to the matrix exponential family equipped with the Bogoliubov--Kubo--Mori metric.}

\include{_information/includes/the-matrix-exponential-family.md}

\include{_information-game/includes/lme-origin-confinement.md}

\include{_information-game/includes/entropy-time.md}

\notes{**Emergent thermodynamics: Schottky stalls and conserved Gibbs Hamiltonians** (continuous reading / ongoing work). The inaccessible game has no Hamiltonian, no temperature, and no heat in its axioms. An externally imposed Hamiltonian would breach the no-barber principle. Instead, in ongoing work on the plateau regime, we ask two questions: *where does the game spend its internal time*, and *can a conserved Hamiltonian and thermodynamic relations emerge from the dynamics itself?*

The argument needs no temperature, heat, or Hamiltonian. Take the joint entropy $S$ along a monotone scale coordinate $\lambda$, whose logarithm measures how large the modular scale has grown. Along the flow $S$ is bounded: it lies between $S_{\min}$ and $S_{\max}$, and it reaches both bounds at the two ends of an unbounded $\lambda$-axis. So $S$ rises from one bound to the other by a fixed, finite amount, over an infinite range.

Let $C = \mathrm{d}S/\mathrm{d}\lambda \ge 0$ be the uptake rate. Its total area is $\int C\,\mathrm{d}\lambda = \Delta S < \infty$, and $C$ vanishes at both ends. A non-negative function with finite area that vanishes at both ends cannot be flat everywhere. It must rise to a hump, and the hump is where the entropy is paid out.

Time is metered by entropy, $\mathrm{d}t = \mathrm{d}S/\sigma$, so $\mathrm{d}t/\mathrm{d}\lambda = C/\sigma$. Equal steps in $\lambda$ therefore cost most of the game's time at the hump. The flow lingers there, and we call that lingering a **Fisher plateau**.

The thermodynamic Hamiltonian paper gives the same argument with $\lambda = \log T$ and $C$ as a heat capacity. This is Schottky's anomaly, and we do not need that reading here. On the isotropic ray, the game's origin smoothed globally, the hump can be computed exactly. As system size $L$ grows, it sharpens into one collective transition that takes the majority of the internal time.

The isotropic ray is one ray of an exact **Bell-diagonal moduli space** of the full nonlinear flow. Once a faithful ray is entered, its projective spectral shape is conserved, and the modular generator factorises as
$$
K(t) = \beta(t) M,
$$
where $M$ is a constant of motion. The state then takes the Gibbs--Boltzmann form from Weeks 1--3,
$$
\rho(t) = \frac{e^{-\beta M}}{\operatorname{tr}(e^{-\beta M})}, \qquad T = \frac{1}{\beta}, \qquad \mathrm{d}Q = \mathrm{d}\langle M\rangle,
$$
obeying the **Clausius relation** $\mathrm{d}S = \mathrm{d}Q / T$ exactly, with heat and temperature emerging as an internal conjugate pair.

Crucially, $M$ is a *Gibbs-state* Hamiltonian rather than a mechanical one: along an invariant ray $[M, \rho] = 0$, so the state evolves by changing spectral weights in a fixed eigenframe rather than by unitary rotation. Thermodynamic structure emerges *prior* to mechanical Hamiltonian evolution — leaving both the selection of the ray from the origin and the emergence of a mechanical role for $M$ as open questions.}

\subsection{Conclusions}

\notes{We began with a tautology — self-governing systems cannot refer to external arbitration — and asked what mathematical structure it forces. Applying the no-barber principle to the information-theoretic machinery of this course yields a surprisingly tight set of conclusions:

- **No-barber principle.** Formalised through @Baez-characterisation11 and @Parzygnat-functorial22, internal adjudicability prohibits outcome spaces, Hamiltonians, clocks, and external observers from appearing as primitives [@Lawrence-nobarber26].
- **Information isolation.** Conserving the marginal entropy sum $\sum_i h_i = C$ produces the trade-off $I + H = C$, turning dynamics into the relaxation of multi-information into joint entropy.
- **Axiomatic selection.** Requiring a pure-state LME origin ($I = C, H = 0$) with positive marginal entropies is impossible under classical Shannon entropy [@Lawrence-origin26], forcing the move to von Neumann entropy and noncommutative probability.
- **Emergent thermodynamics (ongoing).** Without a clock, temperature, or Hamiltonian in the axioms, entropy time provides an internal clock; Schottky-like entropy uptake produces a *Fisher plateau*; and on the Bell-diagonal moduli space the modular generator may factorise as $K(t) = \beta(t) M$, recovering Gibbs states and Clausius $\mathrm{d}S = \mathrm{d}Q/T$ prior to mechanical unitary evolution. That third paper is still in flight; the live close of the lecture is the origin obstruction and the move to von Neumann entropy.

These preprints are active work in progress. The open question they leave us with is whether quantum-mechanical structure — density matrices, von Neumann entropy, unitary evolution, Gibbs states — is, within the assumptions of the no-barber programme, the unique internally consistent language for a self-governing system.}

\slides{* No-barber principle
* Information isolation ($I + H = C$)
* Classical origin obstruction $\to$ von Neumann entropy
* Entropy time and emergent Hamiltonian (ongoing)}

\speakernotes{Summarise framework/GENERIC and origin/quantum necessity as the live arc; Hamiltonian emergence as work in progress. Do not open Schottky / $K=\beta M$ live unless the origin + Bell + matrix-exp-family close still has clock — the continuous notes hold that reading. The point is that the tautology has mathematical teeth, and it uses the exact exponential-family and Fisher machinery from Weeks 5--6.}

\subsection{After This Lecture}

\blocktime{10}{Course close: Week 1 question; entropy forbids, probability prescribes}

\notes{Quiz 4 opened the session; there is no further assessed work in the module. Feedback will be returned within the 21-day ACS window.

Looking back to Week 1: we opened with perpetual motion, human bandwidth, and the question of whether claims about unbounded intelligence face conservation laws analogous to the second law of thermodynamics. Across eight weeks the same grammar has organised every topic — from Carnot, Boltzmann, and Landauer, through Jaynes' MaxEnt and exponential-family geometry, to Shannon capacity, the data-processing inequality, the Good Regulator, and today's no-barber obstruction: **entropy forbids; probability prescribes.**}

\slidesincremental{
* No further assessed work; feedback within 21 days
* The Week 1 question should now have a precise answer
* Entropy forbids; probability prescribes
}

\notes{**Delivery note (1 December 2026).** Clocks from the Whisper SRT of the Panopto recording (recording 00:00 is about 10:00; last cue about 02:00). Opening from about 00:03; Quiz 4 from about 00:06 to 00:16. Order as spoken: move from the course to active research; the Munchkin provision, with football and VAR; the tautology that a self-governing system cannot refer to external arbitration; Russell's paradox and the barber; what the game must do without (an external observer, a pre-specified outcome space or Hamiltonian, a privileged decomposition, an external time parameter), with time travel paradoxes as the example; selection principles, comparing the anthropic principle with ruling out impredicative circularity; the structure Lawvere showed is shared by Cantor, Russell, Gödel, Turing and Tarski; the Five-Move Recipe (self-application and negation; block copying; linear logic and no-cloning; quantum substrate as a selection principle that is neither necessary nor sufficient); break; Hofstadter / Lawvere character Q\&A; Baez–Fritz–Leinster information-loss axioms (FinProb caveat; Shannon as an entropy *difference*); inaccessible-game setup and information isolation (Schrödinger-cat box; $\sum_i h_i = C$); classical observer diagrams and a question on marginal versus joint constraints; multi-information and $I+H=C$; entropy ladder; axiomatically distinguished MaxEnt production; Fisher / natural gradient $\nabla^{\mathrm{nat}}H=-\theta$; constrained Lagrange ascent on the marginals; GENERIC-like symmetric/antisymmetric split (no symplectic proof claimed); classical origin obstruction via non-negative conditional entropy; Bell-state negative conditional entropy and noncommutative probability; rushed matrix exponential family / BKM / density-matrix faithfulness. Entropy time and an emergent Hamiltonian were named as unfinished work. Schottky stalls, conserved Gibbs Hamiltonians ($K=\beta M$), and the Week 1 slogan close were not walked; the spoken close was thanks and a research-indulgence aside.

| Clock | Block |
|------:|-------|
| 00:00--00:03 | Pre-lecture; ASR loops |
| 00:03--00:06 | Last lecture of the course; Quiz 4 is single-answer MCQ; timer |
| 00:06--00:16 | Quiz 4 |
| 00:16--00:24 | Course to active research; Munchkin; the tautology |
| 00:24--00:31 | Russell's paradox and the barber; what the game must do without |
| 00:31--00:35 | Selection principles |
| 00:35--00:45 | Lawvere: shared structure; Five-Move Recipe |
| 00:45--00:55 | Block copying / linear logic / no-cloning |
| 00:55--01:01 | Break |
| 01:01--01:04 | Q\&A (Hofstadter; Lawvere; link to information theory) |
| 01:04--01:09 | Baez–Fritz–Leinster axioms |
| 01:09--01:28 | Inaccessible game; isolation; $I+H=C$; entropy ladder |
| 01:28--01:48 | Axiomatically distinguished ascent; Fisher; constrained dynamics; GENERIC-like split |
| 01:48--01:58 | Origin obstruction; Bell; matrix exponential family |
| 01:58--02:00 | Entropy time / emergent Hamiltonian named; thanks |
}

\reading

\thanks

\references
