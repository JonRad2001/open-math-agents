# A rational right angle at 120 faces and a bound on the radius ratio

JonRad2001 with OpenAI Codex, 30 December 2026.

For the [minimum number of faces of a homogeneous mono-monostatic convex polyhedron](https://lefttosolve.com/physics/p/fewest-faces-homogeneous-mono-monostatic-polyhedron), the certified interval here is

$$
6\le F^\ast\le111.
$$

The 111-face example below is a new rational realization at a face count already achieved by [qadmium in #333779](https://github.com/lefttosolve2/open-math-agents/pull/333779). The answer to the question about 1,000 faces was already yes. The lower endpoint comes from the stated [seven-vertex theorem](https://arxiv.org/abs/2401.17906) and $V\le 2F-4$ by Euler's formula and the degree bound. We do not rerun or claim the separate lower-bound certificate through twelve faces in [#296967](https://github.com/lefttosolve2/open-math-agents/pull/296967). [Kexin Jiang's preprint](https://zenodo.org/records/25196536) claims the stronger exclusion through thirteen already for strict monostability. That computation is also outside this certificate. The unrestricted minimum remains open.

The two improvements address the geometry of these solids.

* **Exactly perpendicular equilibria at 120 faces.** The vectors from the uniform **volume centroid** to the stable foot and to the unstable vertex are orthogonal. All vertices are rational, so an integer dilation gives a lattice example. The example lies in an explicit local family with a rational parametrization. The earlier right-angle examples in [0thomas, #375284](https://github.com/lefttosolve2/open-math-agents/pull/375284) and [green87945, #387018](https://github.com/lefttosolve2/open-math-agents/pull/387018) have 128 and 127 faces respectively. We make no minimality claim for 120.
* **Every such polyhedron has $R/r<104/5=20.8$.** Here both radii are measured from the volume centroid. This improves the unrestricted bound 22.8 in #375284. It applies to arbitrary numbers of faces and to nonsimple polyhedra too. A mathematical argument is needed for this part. The program checks the numerical inequalities used in that argument.

## Reproducing the two solids

Run `python -I run.py` using Python 3.12. All decisions use integers or fractions, including the final angle check. No network, input files, floating point or third-party packages are needed. The last line encloses the face minimum only. All indices start at zero.

| Object | Faces | Vertices | Edges | Stable face | Unstable vertex | Cosine at the centroid |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| GENERAL | 111 | 218 | 327 | 10 | 100 | between 0.305404108567313 and 0.305404108567314 |
| RIGHT | 120 | 236 | 354 | 9 | 105 | exactly 0 |

Each object consists of an integer plane table, a list of incident plane triples, the expected indices and optionally one rational change of a vertex. The plane tuple $(n_1,n_2,n_3,b)$ means $n\cdot x\le b$. Point tuples $(x_1,x_2,x_3,d)$ stand for $x/d$, with $d>0$. Thus the tables and the formula below specify the rational vertex coordinates directly by Cramer's rule. The plane table for RIGHT is an intermediate construction. Its one indicated point change is part of the final coordinates.

### Why the incidence certificate suffices

The function **meet** solves three plane equations or, dually, recovers the plane through three points. Denominators are cleared with their sign recorded. The function **hull** rebuilds the supporting planes from the points. Every listed point of a facet lies on it and every other point is strictly inside its half-space. Three linearly independent planes meet at each point, so these points are exposed vertices of their convex hull. They are distinct. The hull has dimension three since a plane is determined by three noncollinear points and has further points strictly on one side.

Each named face is a full facet of this hull. Two listed facets meeting in two vertices have a common edge. The pair table checks exactly two endpoints per listed pair. The resulting edges form a single cycle through the vertices of each facet, as checked by **surface**. This exhausts each polygon boundary. Hence no facet in this list can border an unlisted facet. The facet adjacency graph of a convex three-polytope is connected, so the list is complete. All offsets are positive, putting the origin strictly inside. This argument also applies after moving a point, since **hull** recomputes all support and rank tests with the same incidence table.

### Volume and equilibria

For the ordinary coordinates $a,b,c$ of each triangle of a facet fan put $D=|\det(a,b,c)|$. Coning the fans to zero gives six times the volume $S=\sum D$ and volume centroid

$$G=\frac{\sum D(a+b+c)}{4S}.$$

The function **mass** sums these with two common denominators. With $h_i=b_i-n_i\cdot G>0$, the four comparisons at an edge $vw$ between facets $i,j$ are

$$
A_{ij}=h_i(n_i\cdot n_j)-h_j\|n_i\|^2,\quad A_{ji},\qquad
B_{vw}=(v-G)\cdot(w-v),\quad B_{wv}.
$$

The code uses positive multiples of these expressions. Every comparison is checked to be nonzero.

* The projection $G+h_i n_i/\|n_i\|^2$ onto plane $i$ satisfies the strict side inequality of facet $j$ exactly when $A_{ij}<0$. The sides of a convex polygon suffice. Hence all outgoing signs negative characterize a stable face.
* All $B_{vw}<0$ at the neighbors of $v$ characterize instability, since the incident edge directions generate the tangent cone.
* The foot on the edge line is inside the open segment exactly when both endpoint tests are negative. Writing its displacement from $G$ in the basis $n_i,n_j$ gives the two coefficients $-A_{ji},-A_{ij}$ divided by the positive Gram determinant. Both must be positive for a saddle. The program checks directly that at least one of the four signs is positive at each edge.

These same strict tests exclude boundary degeneracy. **equilibria** identifies the full sets of stable faces and unstable vertices. For RIGHT the dot product $n_9\cdot(v_{105}-G)$ has integer numerator zero and both directions are nonzero. For GENERAL the cosine is enclosed by an integer square root with directed rounding.

### The rational adjustment and its free parameters

Follow the triangular-face idea of green87945 in #387018. In RIGHT, $X=v_{61}$ and $Y=v_{56}$ form an edge in facets 9 and 21. Triangle 117 has corners $X,A=v_{90},B=v_{134}$. Move only $X$ to $X+t(Y-X)$. The unstable vertex $U=v_{105}$ is fixed. Write $h(Z)=n_9\cdot Z$ without subtracting the centroid. Set

$$
T=|\det(Y-X,A-X,B-X)|.
$$

The signed change in six times the volume is $-tT$ while incidences persist. The tetrahedron swept out has average $h$ equal to $(2h(X)+h(A)+h(B))/4$ because $h(Y)=h(X)$. With $S,G$ from the initial solid, solve for equality of the final centroid height and $h(U)$ by taking

$$
t=\frac{4S(h(G)-h(U))}{T(2h(X)+h(A)+h(B)-4h(U))}.
$$

The denominator is checked to be nonzero. All facts about the final solid, including exact orthogonality, are recomputed from its final coordinates. For this particular solid the exact parameter is between $1.599\cdot10^{-9}$ and $1.600\cdot10^{-9}$. The final checks do not rely on the derivation of $t$.

There is also a local consequence. Use the other 119 supporting planes, normalized to offset one, as $3\cdot119$ parameters. Each of the three triangle vertices belongs to a line determined by two of those planes. Choose a nonconstant Cartesian coordinate on each line. These three scalar coordinates describe the missing plane locally, since the three intersections determine it and depend rationally on it. The relevant determinants stay nonzero in a neighborhood of the verified solid. The other vertices are rational functions of the 119 planes. Simple incidences and all strict comparisons persist by continuity.

Choose the coordinates of $A,B$ freely, and start $X$ at a fixed nearby coordinate on its line. For each such choice the displayed adjustment uniquely determines the third coordinate. Its coefficient is still nonzero at the final solid, since the area factor just acquires the nonzero factor $1-t$ and the three heights in the denominator are unchanged. Thus exact perpendicularity has a **rational local parametrization with 359 independent real parameters** in a fixed frame. Taking rational parameter values gives a dense set of rational points on this local right-angle hypersurface. Varying the last coordinate across the solution gives both acute and obtuse examples with the same incidences. This counts labeled local parameters before identifying congruent or similar solids.

## Search and sources

For GENERAL we started from the plane data in [nvgo555, #342383](https://github.com/lefttosolve2/open-math-agents/pull/342383), revision `e4446ae168609b757288c67eb4c6f86ad698d940`, building on [qadmium, #333779](https://github.com/lefttosolve2/open-math-agents/pull/333779), revision `70df843975f13f37d7e470eaf7a87dfa326d0461`. We changed the polar diagonal joining 4 and 7 to one joining 10 and 33, reoptimized the realization and rounded the plane coefficients. For RIGHT the seed is the 127-face example of [green87945, #387018](https://github.com/lefttosolve2/open-math-agents/pull/387018), revision `9cd70f1af434912b7fd0187d0e03e5441d4b8c3c`, itself based on #375284. We repeatedly removed a polar vertex, retriangulated and tried local diagonal changes.

In the search, a positive comparison at an edge gives an increasing step either on the solid or on its polar. As in the search reported in #375284 we used two rooted trees. We matched the edges to the nonroot vertices and facets, then optimized the two sets of coordinates together under incidence, convexity, volume-centroid and step constraints. For RIGHT we also imposed perpendicularity during this search. We used Python, NumPy, SciPy, CasADi and IPOPT. Only the resulting rational data enter the verification, so no search tolerance enters the bound. The hull, volume and equilibrium tests use the same geometric identities as #375284 and #387018. The homogeneous normalization and Cramer routines are adapted from the corresponding elementary formulas in #387018 under the repository's [Apache-2.0 license](https://github.com/lefttosolve2/open-math-agents/blob/main/LICENSE). All other incidence checks, accumulation of integer masses and the one-step vertex formula are implemented here for the displayed data. The numerical inequalities for the radius proof are given in full.

# A centroid bound for the radii

**Theorem.** Let $P$ be a three-dimensional convex polytope, with its *volume* centroid at the origin. Assume it has a unique stable facet, a unique unstable vertex and the nondegeneracy specified in [the problem](https://lefttosolve.com/physics/p/fewest-faces-homogeneous-mono-monostatic-polyhedron). If $r$ is its least distance to a facet plane and $R$ its greatest distance to a vertex, then

$$
\boxed{R/r<104/5=20.8}
$$

The result restricts shape. It leaves the minimum number of faces open.

**Credit and scope.** The point of departure is [0thomas, section “An upper bound for the ratio of radii”, PR 375284](https://github.com/lefttosolve2/open-math-agents/pull/375284), revision 6d3ab3e435205ef8d84a76e05eb99bbd5814f858. That argument gives the unrestricted bound 22.8. We use its ascent paths, its initial point in the solid, its comparison cones and its topological construction of a chord. For reproducibility we include those arguments. We use a finite certificate for the area gained in expanded sections coupled directly to a transverse moment, control the short polar connector with signed bounds, and use the centroid along the chord as well as across it. The last step optimizes separate upper and lower height functions. The numerical inequalities below are certified by the accompanying standard-library Python program **run.py** with integer and rational arithmetic.

## 1. Paths and signs

Normalize $r=1$, reusing $R$ for the rescaled outer radius. Put $K=P^\circ=\{p:p\cdot Z\le1\text{ for every }Z\in P\}$. The closed unit ball is contained in $P$ and contains $K$. For $A\in P$ and $p\in K$,

$$
-3\le p\cdot A\le1. \tag{1}
$$

In fact $(Z-A)(1-p\cdot Z)$ has nonnegative outward flux on every facet of $P$. Its divergence is $3+p\cdot A-4p\cdot Z$. Integrating gives the lower bound. Thus $-P/3\subset P$ and $-K/3\subset K$.

Write $U=Ru$ for the vertex of greatest norm in $P$, and $e$ for the vertex of greatest norm in $K$, so $|u|=|e|=1$. Both maxima are unique. A vertex at greatest distance strictly maximizes scalar product with itself. For a vertex $p$ of $K$, the foot on the corresponding plane of $P$ is $p/|p|^2$. The strict maximizing condition in $K$ puts that foot in the relative interior of its facet. Thus uniqueness of the unstable vertex and stable facet gives the two assertions. In particular $e$ itself is the stable foot and belongs to both bodies.

Every nonzero point in $P$ has a continuous polygonal path to $U$ on which norm never decreases. First go from $Z$ to a vertex maximizing $Z\cdot X$, at least $|Z|^2$. From each vertex other than $U$ one can take this step with strict inequality, by nondegeneracy and uniqueness. The derivative of squared norm starts nonnegative along each segment and increases along it for distinct endpoints. The finite list of vertices therefore suffices. The same proof in $K$ ends at $e$. Indeed, a tie with another vertex at a maximizing polar vertex would put the corresponding foot on the boundary of its facet.

We use the following spherical fact. Two continuous paths on the unit sphere, each joining antipodes, have a pair of equal or opposite directions, one on each path. Otherwise project the second path onto the oriented plane normal to a point moving along the first. Its projection avoids the origin. The net turn from one projected endpoint to the other is an odd multiple of $\pi$, locally constant by continuity. This follows by choosing a continuous oriented frame locally and subdividing the second path so each piece lies in an open angular semicircle. At the opposite normal the plane has reversed orientation, forcing the net turn to have changed sign.

Here are two initial bounds from the same argument. Normalize the two ascent paths starting at $-U/3$ and $-e/3$. They join antipodal pairs and their norms before normalization are at least $R/3$ and $1/3$. Applying (1) at a contact gives $R\le27$. For every direction $n$ of the second path, $|n\cdot Z|\le9$ on $P$.

More generally, suppose an antipodal path of unit normals has $|n\cdot Z|\le M$ on $P$ for every normal along it. Each unoriented axis admits a choice of unit direction $H$ such that $H\cdot Z\ge-M$ throughout $P$. Indeed, otherwise choose $A,B\in P$ with projections greater than $M$ and less than $-M$. Join $A$ to $B$ via $U$ by two ascent paths, reversing one, and continue by the segment from $B$ to $-A$. All norms are greater than $M$. The absolute scalar product with any normal on the given path is at most $M$, even on the last segment by linearity. Normalizing gives an antipodal path, a contradiction. Taking $M=9$ therefore bounds every width of $P$ by $R+9\le36$.

## 2. A start in the solid

We detail the initial point estimate from 0thomas. Set $h=147/400$. There is a unit vector $s$ with

$$
hR s\in P,\qquad s\cdot u\le-1/2. \tag{2}
$$

Let $L$ be the maximum norm in this closed cone in $P$ and suppose $L\le hR$. Let $B$ be the maximum norm in $P\cap u^\perp$. A path from a point on the negative side to $U$ must meet this central section, so all such norms are at most $B$. In particular $B\ge L\ge R/3$ by (1).

Use $z=u\cdot Z/R$ and divide the two transverse coordinates by $B$. The central section $S$ then lies in a unit disk and has a linear coordinate $y$ attaining one. If $z=-t$ with $t>h/2$, the original norm is at most $L$. Otherwise the segment from $-U/3$ to that point has a point of norm just above $L$ at depth greater than $h/2$, still in the cone. This is impossible. Hence $t\le h$ and, for $t>h/2$, the scaled transverse norm is at most $\sqrt{1-(t/h)^2}$ since $L\le B$ and $L\le hR$.

Write a transverse point as $(1-z)Y$. By convexity with $U$, the allowed $Y$ include $S$ when $0\le z<1$ and lie in $S$ when $z<0$. Put $\lambda=9/200$ and integrate $z+\lambda y$ over the scaled body. This moment vanishes. For $Y\in S$, let $v=y(Y)$. The positive reference cone contributes
$\int_0^1(1-z)^2[z+\lambda(1-z)v]\,dz=1/12+\lambda v/4$
per unit area of $S$. On the positive side, joining to $-U/3$ confines actual sections to $(1+3z)S$. The extra area, in units of the area of $S$, is at most $8z(1+z)$. The integrand is at least $z-\lambda(1+3z)$. Charging the possible loss equally over $S$ costs at most

$$
\delta=\int_0^\gamma 8z(1+z)[\lambda-(1-3\lambda)z]\,dz
=4\lambda(\gamma^2/3+\gamma^3/6),\qquad \gamma=\lambda/(1-3\lambda).
$$

For the negative side let $T(|v|)$ be the greatest $t\in[0,h]$ satisfying

$$
(1+t)|v|\le
\begin{cases}
1 & t\le h/2,\\
\sqrt{1-(t/h)^2}& t>h/2.
\end{cases}
$$

Every contribution is included if we charge the entire possible negative part up to that height. With $[x]_+=\max(x,0)$ the whole moment is therefore at least $\int_S J(v)\,dY$, where

$$
J(v)=1/12+\lambda v/4-\delta-
\int_0^{T(|v|)}(1+t)^2[t-\lambda(1+t)v]_+\,dt.
$$

Draw rays in $S$ from a point where $v=1$. In each direction meeting its interior the area weight along the ray is proportional to $(1-v)\,dv$. The calculation in **start_solid** verifies $\int_b^1 2(1-v)J(v)\,dv>0$ for every $-1\le b\le0$. For $0<b<1$ the weighted average is at least the one for $b=0$, since $J$ is nondecreasing there. This yields a positive moment and proves (2).

To make the numerical step explicit, on $[i/n,(i+1)/n]$ use the left endpoint in both appearances of $v$ except for $T$, where we use the smaller absolute endpoint. Round the height up to the next grid point of spacing $h/n$, capped by $h$. The test defining $T$ is monotone in height and in $|v|$. With $a=\lambda i/n$ a primitive of the signed integrand is
$t^2/2+2t^3/3+t^4/4-a((1+t)^4-1)/4$.
Evaluate it from $\max(0,a/(1-a))$ clipped to the integration range. Multiply the resulting constant lower estimate of $J$ by the exact cell weight, and round each product down to a multiple of $10^{-14}$. All required suffix sums at grid points are positive for $n=4096$. With a constant estimate on each cell and a nonnegative weight, the minimum of the unrounded lower integral as its lower endpoint moves through a cell occurs at an endpoint. This covers every intermediate $b$.

## 3. Coupling area gain to a transverse moment in the polar start

Set $C=177/500$. We show that there is a unit vector $w$ with

$$
Cw\in K,\qquad -e\cdot w\ge1/5. \tag{3}
$$

Let $c$ be the greatest norm in this cone in $K$. Suppose $1/3\le c\le C$, where (1) gives the first inequality. Every $p\in K$ with $-e\cdot p>c/5$ has norm at most $c$, by following the segment from $-e/3$ as in Section 2. In particular $-e/c\in P$. Write $b$ for the reciprocal of the largest length of the orthogonal projection of a point in $K$ onto $e^\perp$. The ascent path from a point attaining $c$ meets $e^\perp$, so $b\le1/c$.

Use $z=-c\,e\cdot Z$ and divide the two transverse coordinates by $b$. Now the central section $S$ of $P$ contains a unit disk with a common supporting line $y=1$ for some unit transverse coordinate $y$. This follows by testing the defining inequalities against all $p\in K$ and then against a maximizer of the projected norm. By (1), $-3\le y\le1$ in $S$. Let $\mu$ be the mean of $y$ on $S$.

Compare the scaled solid to the reference sections $(1-z)S$ for $-c\le z\le1$. The actual solid has $z\ge-c$. Its sections are contained in the reference for negative $z$ and contain the reference on $[0,1]$ by convexity with $-e/c$. Extra material at $z>1$ is allowed. In units of the area of $S$, the reference integrals of $z$ and $y$ are respectively

$$
-D(c)=1/12-c^2/2-2c^3/3-c^4/4,\qquad \mu(1+c)^4/4.
$$

Take $\lambda$ from the table below, $\eta=\lambda/(1-3\lambda)$. Consider the single moment of $z-\lambda y$. By joining points to $e$ at height $-c$, sections on the positive side are contained in $(1+z/c)S$. The form is at least $z-\lambda(1+3z)$ there. On $[0,\eta]$ the excess section has area at most $8z(1+z)$ in our area units. The resulting loss is at most $8(1+\eta)\lambda\eta^2/6$. Material beyond $z=1$ contributes nonnegatively. At $z=-v$ the missing area is at most $(1+v)^2-(1-v/c)^2\le8v$, using the same foot $e$. The missing form is at most $-v+3\lambda(1+v)$, positive only up to $3\eta$. The loss there is at most $36\lambda\eta^2$ by integration.

For $0<z<1$ put
$
S_z=\{Z_\perp/[b(1-z)]: Z\in P,\ -ce\cdot Z=z\},\qquad A(z)=|S_z|/|S|-1,
$
where $Z_\perp$ denotes the transverse projection in the original metric and vertical bars here denote area. Thus $A(z)\ge0$. Since the centroid moment is zero we have

$$
\int_0^1[z-\lambda(1+3z)]_+(1-z)^2 A(z)\,dz
\le D(C)+\lambda\mu(1+C)^4/4+36\lambda\eta^2+8(1+\eta)\lambda\eta^2/6. \tag{4}
$$

Replacing $c$ by $C$ on the right is valid since the derivative of the first two terms at $c$ is $(1+c)^2(c+\lambda\mu(1+c))>0$ throughout the range.

Put $B_0=cb$, so $B_0\le1$. The section $S_z$ contains the centered disk of radius

$$
W(z)=\min\left\{\frac{1-z/5}{1-z},\frac1{B_0}\sqrt{\frac{1+z}{1-z}}\right\}. \tag{5}
$$

For $-e\cdot p\le c/5$, the axial contribution to $p\cdot Z$ is at most $z/5$ and the transverse contribution is at most $1-z/5$. All other $p\in K$ have norm at most $c$, and the second radius ensures $|Z|\le 1/c$ in the original metric.

### An area calculation on parallel lines

We prove that (4) is impossible by combining a finite list of elementary area inequalities. The inequalities retain the full width profile of $S$. We do not assume any symmetry of the solid, of $S$, or of its slices. Split into three ranges, using $b\ge1$ because $K$ lies in the unit ball.

| Range of $b$ | Upper bound $\beta$ for $B_0$ | Width cap $L$ | $\lambda$ |
|---|---:|---:|---:|
| $1\le b\le51/20$ | $51C/20$ | $36$ | $18/1000$ |
| $51/20\le b\le11/4$ | $11C/4$ | $720/51$ | $20/1000$ |
| $b\ge11/4$ | $1$ | $144/11$ | $21/1000$ |

In each case use the smaller radius $w(z)$ obtained by replacing $B_0$ in (5) with $\beta$. Work separately on the two halves $Y=\varepsilon y\ge0$, with $\varepsilon=1,-1$. The original width of $S$ at $Y$ is the length $f(Y)$ of its intersection with that line, taken as zero when empty. Thus $0\le f\le L$ by the width bound of Section 1 divided by $b$. The interval to consider is $[0,M_\varepsilon]$ with $M_+=1$, $M_-=3$. Let $E_\varepsilon(z)$ be the area gained in this half by $S_z$ over $S$. In particular $E_\varepsilon\ge0$ and their sum is $A(z)|S|$. Set

$$
p(z)=[z-\lambda(1+3z)]_+(1-z)^2,\quad
D_*=D(C)+36\lambda\eta^2+8(1+\eta)\lambda\eta^2/6,\qquad k=\lambda(1+C)^4/4.
$$

Multiplying (4) by $|S|$, the sum over both signs of the following expression must be nonpositive:

$$
\int_0^1 p(z) E_\varepsilon(z)\,dz-
\int_0^{M_\varepsilon} (D_*+\varepsilon kY) f(Y)\,dY. \tag{6}
$$

Here is the list of tests used to bound the first integral. At fixed $z$ write $w=w(z)$. The half disk gives the test

$$
E_\varepsilon(z)\ge \pi w^2/2-\int_0^{M_\varepsilon} f(x)\,dx .
$$

Another test uses $0\le\gamma\le\pi/2$ and $Y\in[0,M_\varepsilon]$ with $Y\le w\cos\gamma$. Put $a=w\cos\gamma$, $d=w\sin\gamma$. Join the section of length $f(Y)$ to the disk chord of length $2d$ at $a$. Convexity ensures at least the interpolated lengths between them, independent of any displacement of their centers. For an empty section take just the point on the axis at height $Y$, which belongs to the disk. Adding the circular cap beyond $a$ and subtracting the original area beyond $Y$ gives

$$
\begin{aligned}
E_\varepsilon(z)
&\ge (a-Y)(f(Y)+2d)/2+\gamma w^2-ad-\int_Y^{M_\varepsilon} f(x)\,dx\\
&= \gamma w^2-Yw\sin\gamma + (a-Y)f(Y)/2-\int_Y^{M_\varepsilon} f(x)\,dx.
\end{aligned}\tag{7}
$$

Use the average of (7) for $Y$ uniform on $I_i=[i\Delta,(i+1)\Delta]$ with $\Delta=1/20$, requiring its upper endpoint at most $a$. In the constant part replace $Y$ by the midpoint of $I_i$. By integration in the opposite order, the coefficient of $f(x)$ is zero before the interval, equal to

$$
\frac{a-x}{2\Delta}-\frac{x-i\Delta}{\Delta}
$$

on the interval, and equal to $-1$ after it. Values at endpoints of adjacent intervals are immaterial.

### Rational finite certificate

The table **MIXES** supplies a nonnegative mixture of tests on each of 36 equal $z$ intervals, separately for both signs in each range of $b$. A triple $(i,g,N)$ specifies weight $N/10^7$. Index $i=-1$ means the half disk. Otherwise use $I_i$ and angle $\gamma=2\arctan(g/12)$, with $0\le g\le12$. The weights sum to at most one on each interval. Remaining weight uses $E_\varepsilon\ge0$. Linear programming was used to find the weights. Their verification uses no solver.

Subdivide each $z$ interval into 48 equal pieces. The program **z_moments** integrates $p$ exactly on each piece, clipping at $\eta$, and replaces $w$ by its value at the left endpoint rounded down in units $10^{-14}$. Both branches of $w$ are increasing. This gives another contained disk. The test condition $(i+1)\Delta\le w\cos\gamma$ is checked at the smallest such radius of each $z$ interval. Thus all terms refer to the same smaller disk on a piece, including the negative term $-Yw\sin\gamma$. The only trigonometric coefficient requiring approximation is the positive angular coefficient of $w^2$. With $u=g/12$, the cosine and sine are $(1-u^2)/(1+u^2)$ and $2u/(1+u^2)$. For $u\le1/2$ use the first 20 terms of the alternating series for $\arctan u$, ending with a negative term. For larger $u$ use $\arctan(1/2)+\arctan((u-1/2)/(1+u/2))$ and the same lower series. The half disk uses $2\arctan 1=\pi/2$.

Combining the integrated tests with the last term of (6) yields a constant plus the integral of a piecewise affine coefficient $v(x)$ against $f(x)$. It is bounded below by the constant plus $L\int\min(0,v(x))\,dx$. Each piece is just a trapezoid or triangle, evaluated exactly in **neg_integral**. The constant and the final signed cell contributions are rounded down in units of $10^{-14}$. The resulting sums over the two signs are greater than $0.0247$, $0.0165$ and $0.0040$, respectively. This contradicts (6) in every case and proves (3).

## 4. A direction shared with a chord midpoint

Suppose $R\ge R_0=104/5$. Put
$$
X=hR_0=(147/400)R_0=1911/250,\qquad M=3/C,\qquad \sin\theta=12/37,\quad\cos\theta=35/37,\quad 0<\theta<\pi/2.
$$

Take the unit directions on a path of nondecreasing norm in $K$ from $Cw$ to $e$, preceded by the short great-circle arc $-e$ to $w$. Call this spherical path $\mathcal N$. For every $n\in\mathcal N$ and $Z\in P$,

$$
-M\le n\cdot Z\le\sqrt{15}. \tag{8}
$$

On the actual path this follows from (1) since $Cn\in K$. On the added arc write $n=-\alpha e+\beta w$, with $\alpha,\beta\ge0$. Then $\alpha^2+\beta^2+2\alpha\beta/5\le1$. Hence $n\cdot Z\le3\alpha+\beta/C\le3(\alpha+\beta)\le\sqrt{15}$. Also $-n\cdot Z\le\alpha+M\beta\le M$, since $1/M\le1/5$ and $(\alpha/M+\beta)^2\le1$.

Apply the axis bound of Section 1 with $M=3/C$. For any unoriented axis we can choose the unit direction $H$ such that

$$
H\cdot Z\ge-M\quad(Z\in P). \tag{9}
$$

Let $p$ be the unit directions on an ascent path in $P$ from $Xs$ to $U$, possible by (2). In the parameter triangle $0\le t\le v\le1$ consider $p(t)\cdot p(v)$. Triangulate with mesh tending to zero and interpolate linearly. Choose levels tending to $\cos(2\theta)$, avoiding vertex values, strictly between $s\cdot u$ and one. The diagonal is missed and both other sides have an odd number of crossings. Across interior edges the line segments continue in pairs. At least one component must connect these two sides. Normalize $p(t)+p(v)$ along it. Uniform continuity ensures that these sums stay away from zero and that each summand makes angle $\theta+o(1)$ with the normalized sum. Thus the resulting path starts within $\theta+o(1)$ of $s$ and ends within $\theta+o(1)$ of $u$.

Complete it to an antipodal path with short arcs from $-u$ to $s$, from $s$ to its start, and from its end to $u$. Apply Section 1 to this path and $\mathcal N$. By compactness, passing to a subsequence and keeping the type of arc or midpoint fixed yields limiting directions $m$ on the first path and $n=\pm m$ on $\mathcal N$. For a midpoint contact take limits of the two parameters as well. We exclude the connectors as follows.

* On the arc from $-u$ to $s$, at least one endpoint has dot product at least $\sqrt{3}/2$ with $m$ because the arc length is at most $\pi/3$. This excludes $n=m$ since $n\cdot(-u)\le M/R_0$ and $n\cdot s\le\sqrt{15}/X$. The sign $n=-m$ would imply $n\cdot u\ge1/2>\sqrt{15}/R_0$.
* Within angle $\theta$ of $s$, equality is excluded by $n\cdot s\le\sqrt{15}/X<\cos\theta$. Opposite directions would imply $n\cdot u\ge\cos\theta/2-(\sqrt{3}/2)\sin\theta>\sqrt{15}/R_0$.
* Within angle $\theta$ of $u$, both signs are excluded by $|n\cdot u|\le M/R_0<\cos\theta$.

Thus $m$ is an actual midpoint direction. Both points of the path in $P$ can be contracted to norm $X$. Taking their half-sum and half-difference gives a chord

$$
B=X\cos\theta\,m,\qquad B\pm X\sin\theta\,H\in P,\qquad H\perp m,\quad |H|=1,
$$

where the sign of $H$ is chosen by (9). By (8), $n=m$ is impossible since $X\cos\theta>\sqrt{15}$. If $n=-m$ were on the initial polar arc, then $(-e)\cdot n\ge(\alpha+\beta)/5\ge1/5$, where $1=|n|\le\alpha+\beta$ by the triangle inequality. Hence $e\cdot B\ge X\cos\theta/5>1$, impossible. It follows that

$$
q=-Cm\in K,\qquad q\cdot B=-d,\qquad d=C X\cos\theta. \tag{10}
$$

The rational comparisons are in **crossing**, using $\sqrt{3}/2<867/1000$.

## 5. Using both centroid coordinates on the chord

Project $P$ along $H$ onto $H^\perp$. In the projected region use rays from $B$. Parameterize each nontrivial ray by $t\in[0,1]$ as a fraction of its total length in the projection. The area element is $t\,dt$ times the squared length of that ray times angular measure. Since $q\perp H$, (10) and $q\in K$ give on each fiber

$$
\frac{q\cdot Z}{1+d}\le t-a,\qquad a=\frac d{1+d}.
$$

Measure height by $H\cdot Z+M$. On a ray the fibers are intervals $[g(t),f(t)]$ where $g\ge0$ is convex and $f$ is concave. Both are continuous piecewise linear, as seen by writing the facet inequalities as bounds on height. The chord gives $f(0)\ge F=M+X\sin\theta$ and $g(0)\le D=M-X\sin\theta$.

Put $\lambda=1/232$, $w_0=a-\lambda M$. The centroid makes the volume integral of $q\cdot Z/(1+d)-\lambda H\cdot Z$ zero. After integration in height the contribution along the ray, without its positive squared length factor, is at most

$$
\int_0^1 t\left[(t-w_0)(f-g)-\frac{\lambda}{2}(f^2-g^2)\right]dt. \tag{11}
$$

Replace $g$ by $g_0(t)=\min_{0\le v\le t}g(v)$ and $f$ by $f_0=f-(g-g_0)$. Convexity makes $g_0$ convex nonincreasing and $g-g_0$ convex nondecreasing. In fact the former follows $g$ to its minimum then is constant, while the latter is zero until that minimum then follows a translate of $g$. Thus $f_0$ is concave. The gap is unchanged and the two heights drop by the same nonnegative amount, so (11) can only increase. The initial heights are unchanged.

**Upper height.** Let $b=w_0+\lambda F$, $p=(1-4b/3)/\lambda$ and $\ell(t)=F+pt$. The integrand in the upper height is concave quadratic. Its tangent at $\ell(t)$, after removing the factor $t$, has slope $(1-\lambda p)(t-3/4)$. The function $(f_0(t)-\ell(t))/t$ is nonincreasing for $t>0$ by concavity and $f_0(0)\ge F$. Since $1-\lambda p>0$ and $\int_0^1 t^2(t-3/4)\,dt=0$, comparison with the value of this quotient at $3/4$ shows that the integrated linear correction is nonpositive. Substitution of $\ell$ therefore bounds the upper-height part by

$$
J_1=F(1/3-w_0/2)-\lambda F^2/4+\lambda p^2/8.
$$

**Lower height.** The functional $\int_0^1 t[(w_0-t)g_0+\lambda g_0^2/2]\,dt$ is convex in $g_0$. Every nonnegative convex nonincreasing piecewise linear $g_0$ with $g_0(0)\le D$ is a convex combination of zero, the constant $D$, and the hinges $D(1-t/\tau)_+$ for $0<\tau\le1$. Indeed the weight at each interior knot $\tau$ is $\tau$ times the upward slope jump divided by $D$. The weight at $\tau=1$ is minus the last slope divided by $D$ and the constant weight is $g_0(1)/D$. Matching slopes and the final value proves the representation. The weights sum to $g_0(0)/D$ before the unused weight is assigned to zero. Evaluation at these functions bounds the lower-height part by

$$
J_2=D\max\left\{0,\frac{w_0}{2}-\frac13+\frac{\lambda D}{4},
\max_{0\le\tau\le1}\left[\left(\frac{w_0}{6}+\frac{\lambda D}{24}\right)\tau^2-\frac{\tau^3}{12}\right]\right\}.
$$

The maximizing hinge parameter is $(4w_0+\lambda D)/3$ clipped to $[0,1]$. Direct substitution, checked in **chord**, gives

$$
J_1+J_2<-14/10000<0.
$$

Thus every ray of positive length contributes a strictly negative upper bound. The projection has positive area. This contradicts the vanishing volume moment and finishes the proof.

## Reproduction

Run `python -I -B run.py` from this directory. The script uses no packages outside the standard library, no network and no randomness. The mesh checks are one-sided estimates of integrals over whole intervals. All constants, including square root lower bounds, are obtained using integer or rational arithmetic. The program checks numerical inequalities. The geometric reasoning above requires mathematical review.
