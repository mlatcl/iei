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
  Information isolation ($I + H = C$) and constrained entropy ascent
  yield a GENERIC-like split into dissipative and reversible dynamics;
  the classical origin obstruction ($I = C$ with $H = 0$) forces a move
  to noncommutative probability, von Neumann entropy, and the matrix
  exponential family, from which entropy time and effective Hamiltonian
  dynamics emerge. Course close: entropy forbids; probability
  prescribes. Post-quiz material is not examined.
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

\notes{Worksheet 4 is due at the start of this session (before Quiz 4). Quiz 4 occupies the first ten minutes and examines Weeks 6--7 as delivered. Everything after the quiz is unassessed: rather than introducing new examinable material, we take the machinery built across Weeks 1--7 and follow it into active research on self-governing systems — *The Inaccessible Game* — before closing the course.}

\subsection{This Session}

\slidesincremental{
* Quiz 4 (ten minutes); Worksheet 4 in
* Unassessed research lecture: *The Inaccessible Game*
* No-barber principle $\to$ information isolation ($I + H = C$)
* Constrained entropy ascent $\to$ classical origin obstruction $\to$ von Neumann entropy
* Course close: entropy forbids; probability prescribes
}

\sessionstart{10:05}
\sessionlength{110}

\notes{
\timeplan
}

\subsection{Quiz 4}

\blocktime{10}{Quiz 4 (paper); collect Worksheet 4}

\notes{Ten questions on Weeks 6--7 as delivered: Fisher $I(\theta)$ versus Shannon $H$ (Week 6); GRT overview ($D,S,A,Z$; $\min H(Z)$; $H(A\mid S)=0$ with both caveats); goal measure / $r=-\ln(\mathrm{d}\nu/\mathrm{d}\lambda)$; Shannon $R\le C$ and DPI statement/moral; plus Landauer / bandwidth tools for LO13. Post-quiz material today is not examined.}

\slidesincremental{
* Paper; no notes, no network, no LLMs
* Ten minutes
* Worksheet 4 in as you sit
}

\include{_iei/includes/iei-notebook-setup.md}

\subsection{From the Course to Active Research}

\blocktime{35}{No-barber principle, Baez axioms, and information isolation ($I + H = C$)}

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

\subsection{Dynamics from Week 6's Geometry}

\blocktime{45}{Constrained entropy ascent, classical origin obstruction, quantum geometry, and emergence}

\notes{In Week 6 we derived the exponential family from Jaynes' MaxEnt: $\psi(\boldsymbol{\theta}) = \log Z(-\boldsymbol{\theta})$, moment parameters $\boldsymbol{\eta} = \nabla\psi$, Fisher information $G = \nabla^2\psi = \mathrm{Cov}[T]$, entropy $H(\boldsymbol{\theta}) = \psi(\boldsymbol{\theta}) - \boldsymbol{\theta}\cdot\boldsymbol{\eta}$, and the natural gradient of entropy $\nabla^{\mathrm{nat}} H = G^{-1}\nabla_{\boldsymbol{\theta}} H = -\boldsymbol{\theta}$. We now put that exact geometry to work: instead of unconstrained steepest ascent $\dot{\boldsymbol{\theta}} = -\boldsymbol{\theta}$, we project the flow onto the information-isolation surface $\sum_i h_i = C$.}

\speakernotes{Direct callback to Week 6 on the board: we already proved $H = \psi - \theta\cdot\eta$ and $\nabla^{\mathrm{nat}} H = -\theta$. Here we see what happens when you constrain that flow to preserve $\sum_i h_i = C$.}

\include{_information-game/includes/axiomatically-distinguished-trajectory.md}

\include{_information-game/includes/constrained-entropy-ascent.md}

\include{_information-game/includes/generic-like-structure.md}

\include{_information-game/includes/information-relaxation-dynamics.md}

\notes{This brings us to a sharp no-go result — in the same spirit as the entropic no-go theorems we have traced since Week 1. Because conditional Shannon entropy is non-negative (as we used in Week 4's grouping identity), classical probability cannot realise the game's natural origin $I = C, H = 0$ with positive marginals.}

\speakernotes{Callback to Week 1 (*entropy forbids*) and Week 4 (grouping / non-negative conditional entropy): Shannon entropy structurally forbids $H = 0$ with positive marginals.}

\include{_information-game/includes/shannon-origin-impossibility.md}

\notes{Having seen why the state space must become noncommutative, we need the quantum analogue of Week 6's information geometry. The classical exponential family and Fisher metric $G = \nabla^2\psi$ generalise to the matrix exponential family equipped with the Bogoliubov--Kubo--Mori metric.}

\include{_information/includes/the-matrix-exponential-family.md}

\include{_information-game/includes/lme-origin-confinement.md}

\include{_information-game/includes/entropy-time.md}

\include{_information-game/includes/hamiltonian-emergence-preview.md}

\subsection{Conclusions}

\notes{We began with a tautology — self-governing systems cannot refer to external arbitration — and asked what mathematical structure it forces. Applying the no-barber principle to the information-theoretic machinery of this course yields a surprisingly tight set of conclusions:

- **No-barber principle.** Formalised through @Baez-characterisation11 and @Parzygnat-functorial22, internal adjudicability prohibits outcome spaces, Hamiltonians, clocks, and external observers from appearing as primitives [@Lawrence-nobarber26].
- **Information isolation.** Conserving the marginal entropy sum $\sum_i h_i = C$ produces the trade-off $I + H = C$, turning dynamics into the relaxation of multi-information into joint entropy.
- **Axiomatic selection.** Requiring a pure-state LME origin ($I = C, H = 0$) with positive marginal entropies is impossible under classical Shannon entropy [@Lawrence-origin26], forcing the move to von Neumann entropy and noncommutative probability.
- **Emergent effective rules.** Without a clock or Hamiltonian in the axioms, entropy time provides an internal clock that uniformises entropy production, and in Gibbs-locked regions an effective Hamiltonian emerges from the modular generator [@Lawrence-hamiltonian26].

These three preprints are active work in progress. The open question they leave us with is whether quantum-mechanical structure — density matrices, von Neumann entropy, unitary evolution, Gibbs states — is, within the assumptions of the no-barber programme, the unique internally consistent language for a self-governing system.}

\slides{* No-barber principle
* Information isolation ($I + H = C$)
* Classical origin obstruction $\to$ von Neumann entropy
* Emergent clock and effective Hamiltonian}

\speakernotes{Summarise the three papers (framework/GENERIC, origin/quantum necessity, Hamiltonian emergence) as work in progress — the point is that the tautology has mathematical teeth, and it uses the exact exponential-family and Fisher machinery from Weeks 5--6.}

\subsection{After This Lecture}

\blocktime{10}{Course close: Week 1 question; entropy forbids, probability prescribes}

\notes{Quiz 4 opened the session; there is no further assessed work in the module. Feedback will be returned within the 21-day ACS window.

Looking back to Week 1: we opened with perpetual motion, human bandwidth, and the question of whether claims about unbounded intelligence face conservation laws analogous to the second law of thermodynamics. Across eight weeks the same grammar has organised every topic — from Carnot, Boltzmann, and Landauer, through Jaynes' MaxEnt and exponential-family geometry, to Shannon capacity, the data-processing inequality, the Good Regulator, and today's no-barber obstruction: **entropy forbids; probability prescribes.**}

\slidesincremental{
* No further assessed work; feedback within 21 days
* The Week 1 question should now have a precise answer
* Entropy forbids; probability prescribes
}

\reading

\thanks

\references
