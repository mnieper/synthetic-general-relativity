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

## Abstract Synchronized One-Parameter Structure

The discussion around \(L^+\) and echo clocks points to a more general
notion than any particular lightlike construction: a tuple of neighbouring
events may be required to come from a common infinitesimal one-parameter
family.

This should first be treated as a property, not as an existence axiom.  If
we postulate that such synchronized tuples always exist from arbitrary local
data, we are adding a principle of synchronously parametrized motion or
synchronously parametrized experiments.  That may be too strong, and it
should be checked separately against the intended SDG model.

Without using a Lorentz metric, the model meaning on a smooth manifold \(M\)
is as follows.  At a Weil stage \(A\), a tuple of generalized points
\[
  p_1,\ldots,p_n \colon \ell A \to M
\]
is synchronized by one infinitesimal scale if, locally on the stage, there
is a nilpotent element \(d \in \mathfrak m_A\) and a smooth one-parameter
germ
\[
  c \colon (\mathbb R,0) \to M^n
\]
such that
\[
  (p_1,\ldots,p_n)=c(d).
\]
Equivalently, in local coordinates, the coordinate components of the
infinitesimal displacements factor through the same nilpotent element
\(d\).  At a multidimensional Weil stage this is a real restriction: for
example, dependence on independent parameters \(\varepsilon\) and \(\delta\)
is neighbouring but not one-parameter synchronized.

Physically, this does not mean that the events lie on one worldline.  It
means that they are the events produced by one coherent infinitesimal
variation of a local experimental arrangement.  The common parameter is a
shared probe scale, not an ordered time parameter.  In particular, no
condition \(d \geq 0\) is involved; orientation information has to be carried
by relations such as \(W\) or \(L^+\), or by the labelling of the family.

Open questions:

- decide whether the event language should contain a reusable primitive
  synchronization relation for finite tuples or pairs of microsegments;
- determine whether such a primitive can be kept first-order without adding
  sorts for curves, tangent vectors, or one-parameter germs;
- separate clearly any synchronization property from possible existence
  principles for synchronized configurations.

## Echo Clocks and One-Parameter Families

An echo clock between two neighbouring worldline segments should not be
axiomatized too quickly as a special existence principle for arbitrary close
worldlines.  The current axioms do not create new events; in particular,
they do not imply the existence of a return event \(A_2\).  They only say
what follows if a configuration satisfying \(W\), \(T\), and future
lightlike-connectedness has already been given.

The SDG model suggests a more natural source of echo clocks: a synchronized
infinitesimal one-parameter family.  In flat Minkowski space, at a Weil
stage \(A\), choose a point \(x\), a parameter \(d \in \mathfrak m_A\), a
timelike vector \(U\), and a spacelike vector \(N\) such that \(U+N\) and
\(U-N\) are lightlike.  Then set
\[
  A_0=x,\qquad A_1=x+dU,\qquad A_2=x+2dU
\]
and
\[
  B_0=x+dN,\qquad B_1=x+dN+dU,\qquad B_2=x+dN+2dU .
\]
This gives the expected local echo diamond:
\[
  W(A_0,A_1,A_2),
  \qquad
  W(B_0,B_1,B_2),
\]
\[
  L^+(A_0,A_1,A_0,B_1),
  \qquad
  L^+(B_1,B_2,B_1,A_2).
\]
The two lightlike legs are sampled by the same infinitesimal parameter \(d\)
as the timelike marker segments.  Thus the construction is compatible with
the current candidate interpretation of \(L^+\).  No order condition
\(d \geq 0\) is involved.

This is different from saying that any two neighbouring worldlines admit an
echo clock.  At a multidimensional Weil stage, two arbitrary neighbouring
segments may be carried by independent infinitesimal parameters and need not
form a synchronized one-parameter family.

Open questions:

- formulate the curved Lorentzian version using normal/Fermi coordinates,
  local geodesic flow, and parallel transport;
- decide whether the first-order event language should introduce a primitive
  echo-diamond relation, or whether such configurations should remain only
  model-theoretic examples;
- decide whether any echo-existence axiom can be stated without adding
  extra sorts for curves, tangent vectors, or one-parameter germs;
- check which nondegeneracy or transversality assumptions are needed before
  asking for the existence of intersection events such as \(B_1\) and
  \(A_2\).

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
