# Agent Notes

This repository contains a LaTeX article, `main.tex`, on Synthetic General
Relativity.  The article text is written in English; discussion with the user is
usually in German.

## Working Style

- Do not add mathematical content that has not first been discussed with the
  user.
- Keep edits narrow and preserve the current formal notation unless the user
  explicitly changes it.
- When adding formal material, also add the obvious intuitive interpretation,
  clearly marked as interpretation rather than as an additional axiom.
- Prefer primitive relations at this stage over prematurely introducing extra
  sorts or derived structures.
- While developing axioms, keep model existence in view.  The intended
  consistency check is interpretation in spacetimes modeled by manifolds,
  internally to a topos used in synthetic differential geometry, so that the
  intuitionistic logic is the topos's internal logic.
- Keep the differential-geometric model discussion in the appendix of
  `main.tex`.

## Current Formal Conventions

- The logic is intuitionistic first-order logic with equality.
- There is initially one sort, whose elements are events.
- \(P \mathrel{\#} Q\) is a primitive binary relation, read as "\(P\) and
  \(Q\) are remote".
- \(P \sim Q\) means that events \(P\) and \(Q\) are neighbouring, i.e.
  \(\neg(P \mathrel{\#} Q)\).
- Neighbouring is proved to be an equivalence relation from constructive
  apartness-style axioms on \(\#\).
- \(P \mathrel{T} Q\) is a primitive binary relation, read as "\(P Q\) is
  timelike"; it is axiomatized as reflexive and symmetric.
- \(W(P,Q,R)\) is a primitive ternary relation, read as "\(P,Q,R\) lie in this
  order on a worldline".
- Current worldline axioms are local: they concern pairwise neighbouring
  triples and should not be read as global causal assumptions.
- Candidate axioms should be checked against the intended SDG-topos
  interpretation before being treated as settled.
- In the model check, \(\#\) is primitive in the theory.  A candidate SDG
  interpretation is remoteness by a local smooth observable with invertible
  value difference; then \(\sim := \neg\#\) should mean same reduced point /
  infinitesimal neighbouring of arbitrary order.
- Because \(P \mathrel{T} P\) is an axiom, \(T\) should not be read as the
  strict classical timelike relation between distinct points.  Its intended
  local model reading is: the events lie on a common timelike geodesic, with
  the reflexive case supplied by timelike geodesics through the event.
- Keep worldline axioms local unless global causal hypotheses have been
  explicitly added; global worldline order can fail to be unique or well
  behaved.
- Do not introduce a global time order.  Directional/time-orientation
  information should be local, for example "same side" relative to a base
  event and a local direction marker, or order along a local worldline
  segment.
- Use "lightlike connected" rather than "lies on the light cone" as the
  primitive terminology, analogously to \(T\).
- The initially discussed lightlike-connection axiom is not model-valid in
  its unrestricted form: arbitrary \(Q\) on the observer worldline need not
  lie before the lightlike intersection from \(P\).  Future versions need
  extra local order/time-orientation data, an existential choice of \(Q\), or
  other side conditions.
- A symmetric lightlike-connected relation is not enough for the intended
  axiom, because it does not exclude the locally past lightlike branch from
  \(P\).  Prefer considering a relative directed primitive such as
  \(L^+(O,Q,P,R)\), where \(Q\) marks the local time side at \(O\).
- In the SDG model, a bare infinitesimal neighbour \(Q \sim O\) does not by
  itself orient a light cone: nilpotent parameters have no intrinsic sign, and
  \(t \leftrightarrow -t\) cannot be ruled out by order.
- The current candidate interpretation of \(L^+(O,Q,P,R)\), when
  \(O,Q,P,R\) are pairwise neighbouring, is as a synchronized infinitesimal
  one-parameter family: the timelike marker segment \(OQ\) and the lightlike
  segment \(PR\) should factor through the same nilpotent parameter \(d\) in
  the stage algebra.  At multidimensional Weil stages this is a genuine
  principal/rank-one condition, not a consequence of neighbouring.
- Treat synchronized one-parameter structure first as an additional property
  of a tuple of events, not automatically as an existence principle.  An
  existence axiom for such tuples would amount to postulating synchronously
  parametrized motion/experiments and needs separate model checking.
- Do not treat the lightlike-connected relation or any lightlike-existence
  axiom as settled.  The appendix model sketch records the current candidate
  interpretation only.

## Verification

- Compile with:
  ```sh
  pdflatex -interaction=nonstopmode -halt-on-error main.tex
  ```
- LaTeX build outputs such as `main.aux`, `main.log`, `main.out`, and
  `main.pdf` may be present; treat `main.tex` and `AGENTS.md` as the source
  files unless the user asks otherwise.
