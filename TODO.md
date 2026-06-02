# TODO

## Clarify the Lightlike-Connection Axiom

The proposed axiom involving a lightlike-connected event still needs to be
clarified.

Even if \(P\) and \(Q\) are both taken infinitesimally close to \(O\), the
Minkowski test leaves a nontrivial order condition.  With
\[
  O=(0,0), \qquad Q=(a\varepsilon,0),
  \qquad P=(b\varepsilon,x\varepsilon),
\]
where \(OP\) is timelike, the future lightlike intersection of \(P\) with
the observer worldline is at
\[
  t=\varepsilon(b+|x|).
\]
For \(O,Q,R\) to be in this order, one still needs
\[
  a \leq b+|x|.
\]
This does not follow merely from \(OP\) and \(OQ\) being timelike and
neighbouring.  We need to decide which extra local data are intended:

- no global time order should be introduced;
- a local ``same side'' relation relative to a base event and a direction
  marker;
- an orientation or order relation only along a local worldline segment;
- an existential choice of \(Q\) rather than arbitrary \(Q\);
- a side condition saying that \(Q\) lies before the relevant lightlike
  intersection;
- special handling of degenerate cases such as \(P\) on the observer
  worldline.

In an SDG model, order on nilpotent quantities is itself delicate, so this
should probably be expressed through a primitive ordered-worldline relation,
not through an external inequality.

Candidate primitive for discussion:
\[
  S(O,Q,P)
\]
read as: \(P\) lies on the same local side of \(O\) as \(Q\).  Here \(Q\)
acts as the local direction marker.  This should be local and should not
amount to a global temporal order.

The intended lightlike-connected axiom may need the shape:
\[
  O \sim Q \land O \sim P \land O \mathrel{T} Q
  \land O \mathrel{T} P \land S(O,Q,P)
  \to
  \exists R\,(\text{\(P\) lightlike-connected to \(R\)}
  \land W(O,Q,R)).
\]
This sketch is still insufficient if lightlike-connectedness is symmetric:
it does not rule out that \(R\) lies locally in the past lightlike direction
from \(P\).  In the Minkowski test, both intersections
\[
  t=b-|x|
  \qquad\text{and}\qquad
  t=b+|x|
\]
can lie on the same side of \(O\) marked by \(Q\), but only the second one is
future-directed from \(P\).

Thus the lightlike relation must carry a local directional condition.  We
should not introduce a global time order.  Instead, the likely minimal
options are:

- a primitive relative directed lightlike relation
  \(L^+(O,Q,P,R)\), read as: \(R\) is lightlike-connected to \(P\) in the
  local time side determined at \(O\) by the marker \(Q\);
- or a symmetric lightlike relation \(L(P,R)\) together with an additional
  primitive relation saying that \(R\) is on the \(Q\)-marked local side from
  \(P\).

The first option is currently cleaner because it packages lightlike
connectedness and the required local future-side condition into one
primitive relation, without introducing a global temporal order.

## Revisit the Definition of Remoteness

The current direction is to treat \(P \mathrel{\#} Q\) as a primitive
remoteness relation and define
\[
  P \sim Q \quad:\Longleftrightarrow\quad \neg(P \mathrel{\#} Q).
\]
This should replace the earlier idea \(P \sim Q :\Longleftrightarrow
\neg\neg(P=Q)\).

Open problem: if \(P\) is neighbouring \(O\), \(Q\) is neighbouring \(O\),
\(OQ\) is timelike, and \(OP\) is spacelike, then \(P\) and \(Q\) should be
distinguishable by their causal directions.  In that situation one may
expect \(\neg(P=Q)\), or perhaps a causal distinguishability relation.  But
since the present \(\sim\) is intended to be an equivalence relation,
\[
  P \sim O \quad\text{and}\quad O \sim Q
  \quad\Longrightarrow\quad
  P \sim Q .
\]
Thus causal distinguishability cannot automatically be the same thing as
remoteness.

Possible model direction: interpret remoteness by a local smooth observable
whose value difference is invertible.  Then neighbouring means same reduced
point / infinitesimal closeness of arbitrary order.  This deliberately does
not separate different infinitesimal causal directions over the same reduced
event.

We still need to determine whether the theory also needs:

- a relation indexed by order or causal type;
- a causal distinguishability relation separate from \(\#\);
- primitive spacelike connectedness;
- a refined notion of neighbouring relative to a causal direction.

This must be checked against the intended SDG-topos model before changing
further axioms.
