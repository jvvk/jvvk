<p align="center"><img src="assets/banner.svg" width="100%" alt="Vamshi Jandhyala"></p>

I'm an amateur mathematician. By day I work in financial services and data; in my own time I work on problems in geometry, probability and combinatorics, many of them posed by others on MathOverflow and Mathematics Stack Exchange. Answers come with the code that checks them, and many are formalised in Lean. Every paper is in [mathematics](https://github.com/jvvk/mathematics).

### Open problems settled, formally verified

Each result is checked end to end in Lean 4.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/bellman-forest-right-triangles"><img src="assets/bellman-forest-right-triangles.svg" width="100%" alt="The shortest sure way out of a right-triangular forest"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/bellman-forest-right-triangles">The shortest sure way out of a right-triangular forest</a></b><br>
You are lost in a forest whose shape and size you know, but not where you stand or which way you face. Bellman asked in 1956 for the shortest path certain to reach the edge. For right-triangular forests the answer is now known for every shape, both when you may be mirrored and when you may not. With mirroring this is the first exact answer for any lopsided triangle; without it, a manuscript posted the day before claims every triangle one shape at a time, and the two agree to 40 digits on the 3-4-5 triangle. The answers are explicit formulas on ranges of shapes, certified twice by independent code; the 30-60-90 triangle needs (3√2 − √6)/2 at hypotenuse one.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/bellman-forest-right-triangles/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/bellman-forest-right-triangles/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/bellman-forest-right-triangles/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/connect-four-minimal-trees"><img src="assets/connect-four-minimal-trees.svg" width="100%" alt="Minimal winning trees for Connect Four have degree at most four"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/connect-four-minimal-trees">Minimal winning trees for Connect Four have degree at most four</a></b><br>
Two players take turns claiming vertices of a tree, and whoever first owns a path of four vertices wins. Beeler and Keaton conjectured in 2026 that if the first player wins on a tree of maximum degree five, she already wins on a smaller part of it. True, and more: in a minimal winning tree every vertex has degree at most four. The key step is that on a tree with no smaller winning part, the weaker Maker-Breaker win is already a real win, so the two games have the same minimal trees. Every step is proved in Lean.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/connect-four-minimal-trees/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/connect-four-minimal-trees/lean">Lean</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/recolouring-radius-grows"><img src="assets/recolouring-radius-grows.svg" width="100%" alt="Can an extra colour make recolouring slower from every start?"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/recolouring-radius-grows">Can an extra colour make recolouring slower from every start?</a></b><br>
Recolour a graph one vertex at a time, keeping it properly coloured. With more colours one expects every colouring to be closer to every other. Cambie, Cames van Batenburg and Cranston asked in 2026 whether the radius of the recolouring graph can grow when a colour is added. It can: a path of 20 vertices with two extra vertices, one joined to each parity class, has radius at most 33 with three colours and at least 38 with four. The graph is Goel's; heights on the path show a fourth colour locks the path into three colours, and every colouring is then far from some other. Joined to cliques, the ratio is unbounded for every number of colours.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/recolouring-radius-grows/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/recolouring-radius-grows/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/q-fano-alpha-points"><img src="assets/q-fano-alpha-points.svg" width="100%" alt="At most four α-points in a binary q-Fano plane"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/q-fano-alpha-points">At most four α-points in a binary q-Fano plane</a></b><br>
Does a set of planes in a 7-dimensional space over two elements exist that contains every line exactly once? This q-analogue of the Fano plane is open. A point is an α-point if the planes through it look like the projective plane over four elements. Earlier bounds were 42 and 21 (15 given a computer search); there are at most four, and at most two if the design has a symmetry. The 35,739 cases left after symmetry are each ruled out by an integer certificate, found and checked twice by programs that share no code.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/q-fano-alpha-points/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/q-fano-alpha-points/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/q-fano-alpha-points/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/q-middle-levels"><img src="assets/q-middle-levels.svg" width="100%" alt="A Hamilton cycle through the middle subspaces of a 7-dimensional space"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/q-middle-levels">A Hamilton cycle through the middle subspaces of a 7-dimensional space</a></b><br>
List all 3- and 4-dimensional subspaces of a 7-dimensional space over a finite field in one cycle, each contained in or containing the next. Etzion conjectured in 2013 that this can always be done, the q-analogue of the middle levels theorem. It is true for every field size, and in every dimension 2k + 1 once the field has at least 16k² elements. The two-element case is checked in Lean.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/q-middle-levels/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/q-middle-levels/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/q-middle-levels/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/alternating-sorts-log-star"><img src="assets/alternating-sorts-log-star.svg" width="100%" alt="How many sorts a random binary matrix needs"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/alternating-sorts-log-star">How many sorts a random binary matrix needs</a></b><br>
Sort the rows of an n × n matrix of random bits into dictionary order, then the columns, then the rows again, until both are sorted. How many sorts does that take on average? Asked on MathOverflow in 2026. The answer is 2 log* n plus a bounded error, where log* n counts how many times the logarithm must be taken to bring n below 1. Each sort leaves a smaller random block inside the matrix that runs its own sorting process two steps behind.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/alternating-sorts-log-star/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/alternating-sorts-log-star/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/alternating-sorts-log-star/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/lindelof-centroid-hexahedra"><img src="assets/lindelof-hexahedra.svg" width="100%" alt="Which six-faced solids hold a sphere touching every face at its centre?"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/lindelof-centroid-hexahedra">Which six-faced solids hold a sphere touching every face at its centre?</a></b><br>
In 1894 Lindelöf asked which convex solids with six faces circumscribe a sphere touching every face at the face's centroid. He knew three: the cube, a regular pentagonal pyramid and a triangular bipyramid, and in 1899 ruled out five of the seven face types. Schoen conjectured in 1986 that one of the last two has no example. Neither has, so Lindelöf's three are the only ones. One type falls to four polynomial equations whose elimination is checked in Lean; the other to an interval-arithmetic certificate in five unknowns.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/lindelof-centroid-hexahedra/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/lindelof-centroid-hexahedra/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/lindelof-centroid-hexahedra/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/quadratic-reciprocal-sum-rationality"><img src="assets/quadratic-reciprocal.svg" width="100%" alt="When is the sum of 1/(an² + bn + c) rational?"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/quadratic-reciprocal-sum-rationality">When is the sum of 1/(an² + bn + c) rational?</a></b><br>
Asked on MathOverflow in 2025. For integers a, b, c the sum telescopes, and is rational, when b² − 4ac = k²a². Whenever a divides b, or the discriminant is a positive square, that is the only way: otherwise the sum is transcendental. The new case, a positive nonsquare discriminant, follows from Schanuel's theorem. The case where a does not divide b stays open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/quadratic-reciprocal-sum-rationality/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/quadratic-reciprocal-sum-rationality/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/quadratic-reciprocal-sum-rationality/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/two-graph-ramsey-f5"><img src="assets/two-graph-ramsey.svg" width="100%" alt="A Ramsey number for two-graphs"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/two-graph-ramsey-f5">A Ramsey number for two-graphs</a></b><br>
How many points force five whose triples form a two-graph, in any triple system? Asked on MathOverflow in 2018. Four is forced by five points; for five, between 25 and 29. The upper bound is a counting argument on even four-sets; the lower bound is a 24-point system built from the squares mod 23.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/two-graph-ramsey-f5/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/two-graph-ramsey-f5/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/sixteen-words"><img src="assets/sixteen-words.svg" width="100%" alt="The exact growth rate of binary subsequence covers"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/sixteen-words">The exact growth rate of binary subsequence covers</a></b><br>
Delete a third of the bits of a binary string and keep what is left. How few strings of length 2k are needed so that every string of length 3k contains one of them? The growth rate was asked on MathOverflow in 2013. It is 2^(5/3)/3 ≈ 1.0583 per bit, the value of the counting lower bound, and the same proof gives the rate for deleting any fraction below one half. For length 15, sixteen strings suffice and fourteen do not.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/sixteen-words/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/sixteen-words/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/sixteen-words/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/cubed-degree-differences"><img src="assets/cubed-degree-differences.svg" width="100%" alt="Graphs with the largest sum of cubed degree differences"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/cubed-degree-differences">Graphs with the largest sum of cubed degree differences</a></b><br>
The degree of a vertex is the number of edges at it. Take every ordered pair of vertices of a graph, cube the difference of their degrees, ignoring sign, and add up. Which graph on n vertices makes the sum largest? For every n ≥ 4 it is the graph in which k = ⌊(n + 1)/5⌋ vertices are joined to everything and there are no other edges, together with its complement, and no other graph does as well. Aaron Meyerowitz guessed this on MathOverflow in 2020.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/cubed-degree-differences/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/cubed-degree-differences/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/cubed-degree-differences/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/two-valued-matrix-groups"><img src="assets/two-valued-matrix-groups.svg" width="100%" alt="A group of two-valued matrices that needs more letters than rows"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/two-valued-matrix-groups">A group of two-valued matrices that needs more letters than rows</a></b><br>
Take a group of real n × n matrices under multiplication whose entries take only two values; its identity may be a singular matrix. Must it be a group of permutations of n letters? Philip Weiss asked this on MathOverflow in 2026. The answer is no: there is a group of 64 × 64 matrices with all entries ±1/4 that is a permutation group on 96 letters and on no fewer. The answer is yes when n is prime and when n is between 2 and 8.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/two-valued-matrix-groups/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/two-valued-matrix-groups/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/two-valued-matrix-groups/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/delicate-words"><img src="assets/delicate-words.svg" width="100%" alt="Words that stay delicate under many changes"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/delicate-words">Words that stay delicate under many changes</a></b><br>
Some long words never repeat themselves: with three letters one can avoid every square, a block written twice in a row. Call such a word delicate if every small change to it creates a repetition. In 2022 Przybocki asked whether words can be this fragile for changes of up to k letters, for every k, in three families. For words of two letters without overlaps they can: the nearest other word to a Thue–Morse block of length 2^r differs in exactly a quarter of the letters. Without cubes or without squares they cannot. Every such word has another one close by, with changes inside 480 consecutive letters for cubes and in at most 1082 letters for squares.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/delicate-words/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/delicate-words/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/delicate-words/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/feldman-bandit-myopic"><img src="assets/feldman-bandit-myopic.svg" width="100%" alt="Myopic play is optimal in Feldman's bandit with any number of arms"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/feldman-bandit-myopic">Myopic play is optimal in Feldman's bandit with any number of arms</a></b><br>
One slot machine among several wins with a different probability from all the others, and you do not know which it is. Is it best always to play a machine that is most likely to win right now? For the expected number of wins this has long been known. Nouiehed and Ross conjectured in 2018 that it also gives the best chance of at least k wins in n plays, for every k and n, and in 2022 Chen, Lin and Zhang proved it for two machines. It holds for any number of machines. The key is that the loss from playing a machine first does not depend on the machines ranked below it.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/feldman-bandit-myopic/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/feldman-bandit-myopic/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/feldman-bandit-myopic/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/star-critical-groups"><img src="assets/star-critical-groups.svg" width="100%" alt="The largest cyclic critical group on a star or a complete graph"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/star-critical-groups">The largest cyclic critical group on a star or a complete graph</a></b><br>
Put positive integers d and r on every vertex of a graph so that d times r is the sum of the values r at the neighbours. Such a labelling has a finite abelian group attached to it, its critical group. On a star with n leaves the labellings are the ways to write a whole number as a sum of n unit fractions. Archer, Diaz-Lopez, Glass and Louwsma found one whose group is cyclic of order 1, 2, 6, 42, 1806, … (each term is the last one squared plus itself), and conjectured in 2024 that no cyclic group is larger once n ≥ 4. This is true, for stars and for complete graphs.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/star-critical-groups/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/star-critical-groups/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/star-critical-groups/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/triangle-free-eternal-domination"><img src="assets/triangle-free-eternal-domination.svg" width="100%" alt="Triangle-free graphs that need few guards but many cliques"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/triangle-free-eternal-domination">Triangle-free graphs that need few guards but many cliques</a></b><br>
Guards stand on some vertices of a graph. An attacker keeps naming unguarded vertices, and each time a neighbouring guard must move there. The least number of guards that can answer for ever is at least the size of the largest independent set, and at most the number of cliques needed to cover the graph. Klostermeyer and Mynhardt asked in 2015 whether a graph without triangles can meet the first bound but not the second. It can: every Hadamard matrix of order t ≥ 28 gives such a graph on 4t − 1 vertices. A computer finds one on 27 vertices. The least possible number of vertices, between 15 and 27, stays open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/triangle-free-eternal-domination/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/triangle-free-eternal-domination/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/triangle-free-eternal-domination/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/weak-odd-coverings"><img src="assets/weak-odd-coverings.svg" width="100%" alt="Every digraph has a weak-odd covering with two colours"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/weak-odd-coverings">Every digraph has a weak-odd covering with two colours</a></b><br>
Colour the arcs of a digraph so that every vertex has a colour that occurs an odd number of times among the arcs coming in, if there are any, and an odd number of times among the arcs going out, if there are any. Three colours always suffice, and two do not. In 2022 Hernández-Cruz, Petruševski and Škrekovski asked whether two are enough when an arc may carry both. They are, for every finite digraph, with loops and parallel arcs allowed; before, this was known for tournaments. The proof labels a spanning tree from the leaves to the root and repairs the root by one exchange. How few arcs need both colours stays open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/weak-odd-coverings/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/weak-odd-coverings/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/weak-odd-coverings/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/critical-graphs-overlap"><img src="assets/critical-graphs-overlap.svg" width="100%" alt="Critical graphs in which all maximum independent sets overlap"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/critical-graphs-overlap">Critical graphs in which all maximum independent sets overlap</a></b><br>
Call a graph critical if removing any edge makes room for a larger independent set. After a question of Krüger (2015), Deniz, Levit and Mandrescu conjectured in 2023 that such a graph, if it has no isolated vertices, always has two maximum independent sets with no vertex in common. It is false: there is a connected counterexample on n vertices for every n ≥ 18. Glued copies of the one with 18 vertices give graphs in which any two maximum independent sets share at least k vertices, for every k. Whether a counterexample with 13 to 17 vertices exists stays open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/critical-graphs-overlap/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/critical-graphs-overlap/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/critical-graphs-overlap/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/t-tone-cycles-and-trees"><img src="assets/t-tone-cycles-and-trees.svg" width="100%" alt="t-tone colourings of long cycles, and 3-tone colourings of trees"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/t-tone-cycles-and-trees">t-tone colourings of long cycles, and 3-tone colourings of trees</a></b><br>
Give every vertex of a graph t colours so that two vertices at distance d share fewer than d of them. Cranston and LaFayette conjectured in 2023 that a long cycle needs no more colours than a long path, and proved it for t = 3, 4 and 5. It holds for every t ≥ 2. For t = 3, every tree needs exactly as many colours as the star of the same maximum degree Δ ≥ 2, the first open case of a conjecture of Bennett and Nichols (2025), who checked Δ ≤ 7; t ≥ 4 stays open. Both proofs repair a good local pattern by exchanging pairs of colours.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/t-tone-cycles-and-trees/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/t-tone-cycles-and-trees/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/t-tone-cycles-and-trees/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/maker-breaker-prime-squares"><img src="assets/maker-breaker-prime-squares.svg" width="100%" alt="A Maker-Breaker game with unit fractions: Maker can win on {1, …, p²}"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/maker-breaker-prime-squares">A Maker-Breaker game with unit fractions: Maker can win on {1, …, p²}</a></b><br>
Two players take turns to claim numbers from 1 to n. Maker, who moves first, wins on owning numbers whose reciprocals, k of them with repeats allowed, add up to another unit fraction in Maker's hands. Gaiser and Horn conjectured in 2024 that n = k + 2 is the least board on which Maker can win when k + 1 is the square of an odd prime. Maker already wins on k + 1 = 43² = 1849 numbers, and for infinitely many other primes: the fourth move completes one of two threats made by the third. Which other primes allow this stays open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/maker-breaker-prime-squares/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/maker-breaker-prime-squares/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/maker-breaker-prime-squares/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/albus-two-heaps"><img src="assets/albus-two-heaps.svg" width="100%" alt="The P-positions of two-heap ALBUS"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/albus-two-heaps">The P-positions of two-heap ALBUS</a></b><br>
ALBUS is Nim in which a player may not remove as many counters as any current heap holds. Nowakowski's list of unsolved problems in combinatorial games (Games of No Chance 6, 2025, A19) records two heaps as unsolved; a solution claimed at Games-at-Dal 2014 was never written down. Write s(k) for the total exponent of 2, 3 and 5 in k. The P-positions are {k, k} and {k, 2k} with s(k) even, and {2k, 3k} and {3k, 5k} with k odd and the exponents of 3 and 5 in k both even. Every heap size is the larger heap of exactly one P-position.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/albus-two-heaps/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/albus-two-heaps/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/albus-two-heaps/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/sequential-spectrum"><img src="assets/sequential-spectrum.svg" width="100%" alt="Every finite set is the sequential spectrum of a connected graph"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/sequential-spectrum">Every finite set is the sequential spectrum of a connected graph</a></b><br>
Place the numbers k, k+1, …, k+n−1 on the n vertices and edges of a graph, one on each, so that every edge carries the difference of the numbers at its ends. A graph may allow this for some k and not for others: a path with three vertices allows only k = 1 and k = 2. Slater conjectured that every finite set of positive integers is the set of allowed k for some graph (Graph Theory: Favorite Conjectures and Open Problems 1, 2016). It is, and the graph can be connected. In a sparse random bipartite graph every such numbering is affine apart from a few vertices, and pendant edges let one vertex move by exactly the amounts that S asks for. The proof shows that such a graph exists and does not name one. Lean checks the statement above; the paper's bound on the size of the graph is proved on paper only.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/sequential-spectrum/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/sequential-spectrum/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/sequential-spectrum/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/corner-biased-exponents"><img src="assets/corner-biased.svg" width="100%" alt="Universal exponents for corner percolation with biased line labels"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/corner-biased-exponents">Universal exponents for corner percolation with biased line labels</a></b><br>
Keep every other edge on each line of the square grid, choosing the phase of each vertical line with probability p and of each horizontal line with probability q; every vertex has degree two, so the picture is a union of loops. Pete found the exponents (5 − √17)/4 and (1 + √17)/4 for fair choices and asked whether bias could change them. It cannot: for all fixed 0 < p, q < 1, almost surely every component is finite, and the diameter tail and the mean loop length keep Pete's exponents. For a common bias other than 1/2, a since-removed preprint of Zixuan He reported the key nonvanishing first; unequal biases and the exponents at exact diameter are new here. Vanishing of the leading mode would force a rectifiable path inside a level set of additive Brownian motion.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/corner-biased-exponents/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/corner-biased-exponents/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/corner-biased-exponents/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/ordered-partitions-sperner"><img src="assets/ordered-sperner.svg" width="100%" alt="The Sperner property of ordered set partitions"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/ordered-partitions-sperner">The Sperner property of ordered set partitions</a></b><br>
Order the ordered partitions of {1, …, n} by merging two neighbouring blocks; the level with b blocks has b! S(n, b) elements. Giovanni Rossi asked on MathOverflow whether this poset, the face poset of the permutohedron, is Sperner. It is: every pair of adjacent levels has a matching saturating the smaller one, so no antichain beats the largest level. The proof uses a matching on one range of pairs of levels and a coupling of the two uniform laws on covers on the other.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/ordered-partitions-sperner/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/ordered-partitions-sperner/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/ordered-partitions-sperner/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/stanley-averaging-moves"><img src="assets/averaging.svg" width="100%" alt="Stanley's averaging procedure: the least and the most moves"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/stanley-averaging-moves">Stanley's averaging procedure: the least and the most moves</a></b><br>
Replace two numbers of the same parity by two copies of their average until no move is left. Stanley asked for the least and the most numbers of moves from {1, …, n}. The most is (n³−n)/24 for odd n and (n³−4n)/24 for even n: the variance drops by at least 2 per move, and the bound is reached because averaging x−1 and x+1 is a chip-firing move run backwards, so the longest run is a pile of chips spreading out, read in reverse. The least is (n−1)/2 for odd n and 2⌊n/4⌋ for even n, from counting distinct values and a parity argument when 4 divides n.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/stanley-averaging-moves/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/stanley-averaging-moves/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/stanley-averaging-moves/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/alignment-games-k"><img src="assets/alignment.svg" width="100%" alt="Alignment games with two fixed-size choices"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/alignment-games-k">Alignment games with two fixed-size choices</a></b><br>
A Hider and a Searcher each pick k of n weighted locations, and the Searcher pays the weight of the locations picked by exactly one of them. Gerum and Lidbetter solved k = 1 and left larger k open. Solved for every k: two levels s ≤ t decide everything. Above t both players use level probabilities, between s and t nobody goes, and below s the Searcher always searches. The levels are the saddle point of an explicit convex-concave function.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/alignment-games-k/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/alignment-games-k/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/alignment-games-k/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/pure-search-two-boxes"><img src="assets/pure-search.svg" width="100%" alt="The best way to search two boxes"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/pure-search-two-boxes">The best way to search two boxes</a></b><br>
An object is hidden in one of two boxes; each look into the right box finds it with probability (m−1)/m, and the searcher must fix the order of looks in advance. Bui, Lidbetter and Lin conjectured from computations for m = 3 that the best order is 1, 2, then m−1 looks at box 2 and m−1 at box 1, repeated forever. True for every m ≥ 3, and it is the only best order up to swapping the boxes: after the first two looks each box has a fixed budget, and every departure from the pattern costs one box more than the slack in its budget.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/pure-search-two-boxes/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/pure-search-two-boxes/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/pure-search-two-boxes/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/four-colours-prescribed-side"><img src="assets/four-colours.svg" width="100%" alt="Exactly four colours for unit-area parallelograms with a prescribed side"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/four-colours-prescribed-side">Exactly four colours for unit-area parallelograms with a prescribed side</a></b><br>
Erdős and Graham asked whether every finite colouring of the plane has a colour class with parallelograms of every area. Kovač showed that if the parallelogram must have a side parallel to one of finitely many given lines, a finite colouring avoids area 1; for the two axes he used five colours. The exact number for one or two directions is 4: the colouring ⌊2xy⌋ mod 4 works, and in every 3-colouring some class has parallelograms of every area with a side in the prescribed direction, by an invariant measure and a return-time form of Kneser's theorem.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/four-colours-prescribed-side/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/four-colours-prescribed-side/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/four-colours-prescribed-side/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/quiz-show-ratio"><img src="assets/quiz-show.svg" width="100%" alt="The quiz show bound only gets better"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/quiz-show-ratio">The quiz show bound only gets better</a></b><br>
A quiz show host splits a main pot and a consolation pot among the questions; the contestant picks the order and stops at her first wrong answer. Yao, Lidbetter and Baykal-Gürsoy gave an explicit bound vₖ on the value v and conjectured from numerical examples that v / vₖ never decreases as the main pot grows. True for every number of questions: the contestant's problem is planar, v and vₖ are support functions of two nested polygons, and the best point of the smaller one never lies steeper than the best corner of the larger.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/quiz-show-ratio/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/quiz-show-ratio/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/quiz-show-ratio/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/stick-breaking-uniqueness"><img src="assets/stick-breaking.svg" width="100%" alt="Breaking a stick evenly: the greedy assumption is not needed"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/stick-breaking-uniqueness">Breaking a stick evenly: the greedy assumption is not needed</a></b><br>
Break a stick again and again, keeping the pieces as even as possible at every step. De Bruijn and Erdős found the sharp constants and the sequence log₂(2n − 1) mod 1 that meets them strictly; Brethouwer, Buijsrogge and Fokkink proved it unique among eventually greedy sequences and asked whether that assumption can go. It can: the bounds pin the sticks present after N points to the N-th to (2N−1)-th to be broken, which forces the greedy tree from the first break.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/stick-breaking-uniqueness/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/stick-breaking-uniqueness/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/stick-breaking-uniqueness/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/backjumping-counterexample"><img src="assets/backjumping.svg" width="100%" alt="Searching the easy place last: backjumping in search and rescue games"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/backjumping-counterexample">Searching the easy place last: backjumping in search and rescue games</a></b><br>
A Searcher visits locations one at a time, every visit must succeed, and a Hider picks the target. Brethouwer and Fokkink conjectured that with negatively correlated visits some optimal search backjumps, always moving to an unvisited part of the tree. False: on five locations no optimal search ever backjumps, because the easy location is best visited late and backjumping forces it into the first two visits.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/backjumping-counterexample/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/backjumping-counterexample/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/backjumping-counterexample/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/triangular-pentagonal-chains"><img src="assets/trichains.svg" width="100%" alt="Triangular chains, for every n"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/triangular-pentagonal-chains">Triangular chains, for every n</a></b><br>
1, 2, …, n can be lined up so that neighbours sum to triangular numbers for n = 2 and every n ≥ 9, and closed into a loop for n ≥ 12 except 14; the pentagonal analogue too. Berlekamp and Guy asked for proofs.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/triangular-pentagonal-chains/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/triangular-pentagonal-chains/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/triangular-pentagonal-chains/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/almost-square-tilings"><img src="assets/almost-squares.svg" width="100%" alt="Almost-squares in almost-squares"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/almost-square-tilings">Almost-squares in almost-squares</a></b><br>
Which k × (k+1) rectangles split into smaller distinct ones: exactly 4, 10, 12, 14, 15, 18 and every k ≥ 20. Friedman's conjecture.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/almost-square-tilings/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/almost-square-tilings/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/almost-square-tilings/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/two-triangulations-hull"><img src="assets/triangulations.svg" width="100%" alt="Two triangulations, one outline"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/two-triangulations-hull">Two triangulations, one outline</a></b><br>
From nine points on, two triangulations can share nothing but the five outline edges, answering Rote.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/two-triangulations-hull/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/two-triangulations-hull/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/two-triangulations-hull/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/smallest-enclosing-copy"><img src="assets/enclosing.svg" width="100%" alt="Does the smallest copy fit?"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/smallest-enclosing-copy">Does the smallest copy fit?</a></b><br>
For many random points in an equilateral triangle, the smallest enclosing copy fits inside with probability tending to 13/48, not 1/2.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/smallest-enclosing-copy/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/smallest-enclosing-copy/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/smallest-enclosing-copy/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/random-chords-two-circles"><img src="assets/chords.svg" width="100%" alt="Random lines past three circles"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/random-chords-two-circles">Random lines past three circles</a></b><br>
Lines AB and BC hit the third circle equally often, for every ratio of radii in geometric progression.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/random-chords-two-circles/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/random-chords-two-circles/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/random-chords-two-circles/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/hamiltonian-cubic-graph"><img src="assets/cubic.svg" width="100%" alt="A cubic graph with no (n−1)-cycle"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/hamiltonian-cubic-graph">A cubic graph with no (n−1)-cycle</a></b><br>
Hamiltonian, not bipartite, and no cycle of length 19: an answer to Gordon Royle's question.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/hamiltonian-cubic-graph/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/hamiltonian-cubic-graph/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/hamiltonian-cubic-graph/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/shuffle-anti-squares"><img src="assets/necklace.svg" width="100%" alt="Necklaces no cut can split"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/shuffle-anti-squares">Necklaces no cut can split</a></b><br>
Shuffle anti-squares exist in every even length from 24, as Grytczuk, Pawlik and Pleszczyński conjectured.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/shuffle-anti-squares/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/shuffle-anti-squares/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/shuffle-anti-squares/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/mex-sequence-not-periodic"><img src="assets/mex.svg" width="100%" alt="A mex sequence that never repeats"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/mex-sequence-not-periodic">A mex sequence that never repeats</a></b><br>
Guy's question E27: the sequence from 1,1,1,0,1,0,1,1 is unbounded, so not ultimately periodic.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/mex-sequence-not-periodic/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/mex-sequence-not-periodic/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/mex-sequence-not-periodic/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/hofstadter-conway-comparison"><img src="assets/conway.svg" width="100%" alt="Newman-Conway and its cousin"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/hofstadter-conway-comparison">Newman-Conway and its cousin</a></b><br>
Alkan's alternating variant never strays further from n/2 than the Newman-Conway sequence.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/hofstadter-conway-comparison/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/hofstadter-conway-comparison/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/hofstadter-conway-comparison/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/polynomial-lemniscates"><img src="assets/lemniscates.svg" width="100%" alt="Two figures of eight"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/polynomial-lemniscates">Two figures of eight</a></b><br>
Polynomial lemniscates meet in at most 2n₁n₂ − 2 points; two lemniscates of Bernoulli in at most six.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/polynomial-lemniscates/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/polynomial-lemniscates/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/polynomial-lemniscates/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/balanced-ternary-quotients"><img src="assets/balanced-ternary.svg" width="100%" alt="Quotients of balanced ternary numbers"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/balanced-ternary-quotients">Quotients of balanced ternary numbers</a></b><br>
Guy's question F31: infinitely many integers are not a ratio of two numbers whose balanced-ternary digits are all 1 or −1.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/balanced-ternary-quotients/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/balanced-ternary-quotients/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/balanced-ternary-quotients/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/descent-sets-inverse"><img src="assets/descent-sets.svg" width="100%" alt="Descent sets of a permutation and its inverse"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/descent-sets-inverse">Descent sets of a permutation and its inverse</a></b><br>
Almost every pair of subsets occurs, so Stanley's growth rate is L = 4.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/descent-sets-inverse/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/descent-sets-inverse/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/descent-sets-inverse/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/alternating-sum-positivity"><img src="assets/alternating-sum.svg" width="100%" alt="An alternating sum that is never negative"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/alternating-sum-positivity">An alternating sum that is never negative</a></b><br>
Abdesselam's sum L(u,a,b,n) is nonnegative, and Taylor's and Hucht's conjectures follow.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/alternating-sum-positivity/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/alternating-sum-positivity/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/alternating-sum-positivity/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/symmetric-polynomial-ratio"><img src="assets/symmetric-ratio.svg" width="100%" alt="A ratio of symmetric polynomials"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/symmetric-polynomial-ratio">A ratio of symmetric polynomials</a></b><br>
Ait-Haddou's ratio of complete homogeneous symmetric polynomials increases, for every degree and position.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/symmetric-polynomial-ratio/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/symmetric-polynomial-ratio/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/symmetric-polynomial-ratio/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/even-and-odd-dyck-paths"><img src="assets/dyck-signs.svg" width="100%" alt="Even and odd Dyck paths"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/even-and-odd-dyck-paths">Even and odd Dyck paths</a></b><br>
Weight a Dyck path by its valley positions: even minus odd is the number of symmetric paths. Cigler's question, a combinatorial proof.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/even-and-odd-dyck-paths/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/even-and-odd-dyck-paths/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/even-and-odd-dyck-paths/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/sylow-cycle-polynomials"><img src="assets/sylow.svg" width="100%" alt="Counting cycles in a Sylow 2-subgroup"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/sylow-cycle-polynomials">Counting cycles in a Sylow 2-subgroup</a></b><br>
The two factors Stanley observed are irreducible over the rationals at every level.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/sylow-cycle-polynomials/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/sylow-cycle-polynomials/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/sylow-cycle-polynomials/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/half-window-sequence"><img src="assets/half-window.svg" width="100%" alt="A sequence that looks back half way"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/half-window-sequence">A sequence that looks back half way</a></b><br>
If a(n) drops by a(⌊n/2⌋)/n at each odd step, then n a(n) tends to 1/(1 − ln 2), as a commenter guessed from the digits.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/half-window-sequence/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/half-window-sequence/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/half-window-sequence/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/precarious-necklaces"><img src="assets/precarious.svg" width="100%" alt="Precarious necklaces"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/precarious-necklaces">Precarious necklaces</a></b><br>
The shortest necklace with no rotational symmetry that gains one whenever a colour is removed has 2m·Pₘ beads for 2m colours and Pₘ(2m·pₘ₊₁ + 1) for 2m + 1, Pₘ the product of the first m primes; Weiss's question.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/precarious-necklaces/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/precarious-necklaces/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/precarious-necklaces/verify">code</a></sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/dao-cyclic-frobenius"><img src="assets/dao-frobenius.svg" width="100%" alt="The Frobenius number of Dao's cyclic semigroups"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/dao-cyclic-frobenius">The Frobenius number of Dao's cyclic semigroups</a></b><br>
With xᵢ = 1 + aᵢ + aᵢaᵢ₊₁ + ⋯ (indices cyclic), the semigroup ⟨x₁, …, xₙ⟩ misses exactly up to (n − 1)(a₁⋯aₙ − 1), extending ab − 1 for two generators; Hailong Dao's question.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/dao-cyclic-frobenius/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/dao-cyclic-frobenius/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/dao-cyclic-frobenius/verify">code</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/cigler-hankel-paths"><img src="assets/cigler-paths.svg" width="100%" alt="Hankel determinants of weighted paths"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/cigler-hankel-paths">Hankel determinants of weighted paths</a></b><br>
Cigler's Hankel determinants of Motzkin path counts equal the determinant of an explicit band matrix, for all k and n, and do not depend on the horizontal weight c.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/cigler-hankel-paths/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/cigler-hankel-paths/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/cigler-hankel-paths/verify">code</a></sub></p>
</td>
<td width="50%"></td>
</tr>
</table>

### Open problems settled, verified by computation

Proved by exhaustive search with independent cross-checks, or by hand with independent machine checks and at most parts in Lean.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/dgs-irreducible-trees"><img src="assets/dgs-irreducible-trees.svg" width="100%" alt="Trees with irreducible characteristic polynomial are not determined by their generalized spectrum"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/dgs-irreducible-trees">Trees with irreducible characteristic polynomial are not determined by their generalized spectrum</a></b><br>
Call two graphs generalized cospectral when they have the same characteristic polynomial and so do their complements. Ji, Wang and Zhang asked in 2023 whether a tree whose characteristic polynomial is irreducible over the rationals is always pinned down, up to isomorphism, by these two polynomials. It is not: two different trees on 32 vertices share an irreducible characteristic polynomial, and their complements share one too. Attaching a leaf to every vertex, again and again, gives such pairs on 32·2^j vertices for every j, and an exhaustive search shows that 32 is the smallest order and that this pair is the only one there.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/dgs-irreducible-trees/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/dgs-irreducible-trees/verify">code</a> · Proofs by hand, checked by two models and a referee; every number recomputed by two independent programs; minimality by two exhaustive searches; no Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/bellman-forest-rhombi"><img src="assets/bellman-forest-rhombi.svg" width="100%" alt="The shortest sure way out of a rhombus-shaped forest"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/bellman-forest-rhombi">The shortest sure way out of a rhombus-shaped forest</a></b><br>
You are lost in a forest whose shape and size you know, but not where you stand or which way you face. Bellman asked in 1956 for the shortest path certain to reach the edge. For rhombus-shaped forests the answer was known only for fat rhombi and, since December 2026, for the 30° one; it is now known for every rhombus. Seven explicit path shapes cover acute angles from 4.823° to 60°, among them a path of two equal links; for thinner rhombi the best path is found from a bounded list of explicit candidates, and its number of links grows without bound. Divided by the width, the length tends to Zalgaller's constant for the strip. Every range is certified twice by independent code.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/bellman-forest-rhombi/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/bellman-forest-rhombi/verify">code</a> · Computer-assisted proof: every range certified in interval arithmetic, then recertified by independent code; planted errors rejected; no Lean</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/icosahedral-fullerene-diameters"><img src="assets/icosahedral-fullerene-diameters.svg" width="100%" alt="What is the diameter of every icosahedral fullerene?"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/icosahedral-fullerene-diameters">What is the diameter of every icosahedral fullerene?</a></b><br>
The icosahedral fullerenes, buckminsterfullerene C60 among them, come one for each pair 0 ≤ i ≤ j from the Goldberg–Coxeter construction. How far apart can two carbon atoms be, counting bonds? It was known on a few lines of pairs, and a 2026 table left 59 of its 140 cases blank. The diameter is 10i − 1 when i = j, 2i + 6j − 1 when j ≥ 3i, and the largest of three linear terms in between. So the Andova–Škrekovski lower bound holds exactly when j ≤ i + 1 or 2j ≥ 11i − 6. The surface is cut into 50 lattice pieces, and an exact program refutes finitely many systems of inequalities in unbounded i and j.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/icosahedral-fullerene-diameters/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/icosahedral-fullerene-diameters/verify">code</a> · Computer-assisted proof: an exact-arithmetic verifier, breadth-first search on all 594 graphs with j ≤ 33, 16 planted errors rejected; no Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/cubic-chains"><img src="assets/cubic-chains.svg" width="100%" alt="Which numbers 1 to n can be lined up so neighbours sum to cubes?"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/cubic-chains">Which numbers 1 to n can be lined up so neighbours sum to cubes?</a></b><br>
Write 1, 2, ..., n in a row so that every two neighbours add up to a perfect cube. Berlekamp and Guy, after Nob Yoshigahara, expected this to work for all large n; computations had settled every n up to 500. It works exactly when n is 305, 333 or at least 385, and in a closed circle exactly when n is at least 473. Since 8t³ = (2t)³, the residue classes modulo 8, singly or in pairs, carry smaller copies of the problem, and a finite certificate of forty joining patterns, checked by two programs, ties the copies together.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/cubic-chains/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/cubic-chains/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/cubic-chains/verify">code</a> · Certificate checked by two programs sharing no code; the induction's arithmetic and the degree facts in Lean 4</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/ngon-half-disc"><img src="assets/ngon-half-disc.svg" width="100%" alt="When does a random inscribed polygon cover half the disc?"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/ngon-half-disc">When does a random inscribed polygon cover half the disc?</a></b><br>
Join n random points on a circle in order. How likely is the polygon to cover more than half of the disc? Asked on Mathematics Stack Exchange in 2017, where only n = 4 had been computed. The chance of failure is exactly n/2^(n−1) times the average of an explicit quantity R^(n−1) with R ≥ 1, so it is close to the chance that all the points lie in a semicircle, with a relative correction of π²/(2(n − 1)) at the next order. Certified values cover n ≤ 25, and the four-point case is known to 48 digits.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/ngon-half-disc/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/ngon-half-disc/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/ngon-half-disc/verify">code</a> · Lean 4 for the identity, the asymptotics and the bound for n ≥ 26; certified computation for the table and the 48 digits</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/trefethen-five-disks"><img src="assets/trefethen-five-disks.svg" width="100%" alt="Trefethen's five-disk probability to twelve digits"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/trefethen-five-disks">Trefethen's five-disk probability to twelve digits</a></b><br>
Drop unit disks at random into a disk of radius 3, each where it fits, until no more fit. How likely is it that exactly five fit? One of Trefethen's ten-digit problems (2011), asked on MathOverflow in 2025, where only uncertified estimates existed. A certified computation pins it down: 0.053156456539, to twelve decimals.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/trefethen-five-disks/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/trefethen-five-disks/verify">code</a> · Computer-assisted proof: Gauss–Legendre rules with interval Taylor error bounds; checked by an independent simulation; no Lean</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/pentagram-petal-probability"><img src="assets/pentagram-petal-probability.svg" width="100%" alt="The random pentagram petal probability is not one half"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/pentagram-petal-probability">The random pentagram petal probability is not one half</a></b><br>
Join five random points on a circle as a pentagram and take three consecutive petals, with areas a, b and c. Is a² < bc exactly as likely as not? Asked on MathOverflow and Math Stack Exchange in 2024, where 140 billion simulated trials pointed just below one half. A computer-assisted proof settles it: the probability lies between 0.49994616 and 0.49994635.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/pentagram-petal-probability/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/pentagram-petal-probability/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/pentagram-petal-probability/verify">code</a> · Computer-assisted proof; the area formula, factorisation, slice structure and root enclosure in Lean 4, the density reduction, error bounds and interval sum not</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/three-spheres-plane"><img src="assets/three-spheres-plane.svg" width="100%" alt="Three spheres and a plane: a probability of one half"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/three-spheres-plane">Three spheres and a plane: a probability of one half</a></b><br>
Three unit spheres are centred one unit apart on a line. Pick a random point on each. How likely is the plane through the three points to cut the segment joining the outer centres? Asked on Math Stack Exchange in 2025. Exactly one half: the middle point sees that segment at a right angle, so one reflection swaps cutting with missing.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/three-spheres-plane/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/three-spheres-plane/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/three-spheres-plane/verify">code</a> · The equality for each fixed middle point in Lean 4; the null-set step on paper; checked by exact enumeration and simulation</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/pointwise-local-hamiltonians"><img src="assets/pointwise-local-hamiltonians.svg" width="100%" alt="A Hamiltonian that acts locally on every state of a qubit subspace acts locally on the whole subspace"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/pointwise-local-hamiltonians">A Hamiltonian that acts locally on every state of a qubit subspace acts locally on the whole subspace</a></b><br>
Suppose a Hamiltonian moves each state of a set of qubits the way some sum of single-qubit terms would, but the terms may change from state to state. Must one fixed sum work for all the states at once? A 2024 question on Physics Stack Exchange asked this for the states of a subspace that the Hamiltonian preserves. The answer is yes, for every number of qubits and every such subspace.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/pointwise-local-hamiltonians/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/pointwise-local-hamiltonians/verify">code</a> · Proved on paper, not in Lean; compared with a numerical test in 399 cases</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/contact-tracing-reproduction-number"><img src="assets/contact-tracing-reproduction-number.svg" width="100%" alt="Does more contact tracing always lower the reproduction number?"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/contact-tracing-reproduction-number">Does more contact tracing always lower the reproduction number?</a></b><br>
Some infected people are found by testing, and their contacts are then traced at once, each with a fixed probability. Zhang and Britton defined an individual reproduction number for this epidemic and conjectured in 2022 that it falls when more contacts are traced and when more people are tested. It does; the proof uses a formula that follows from their paper of 2025, and the formula printed in 2022 has a slip. They also said that this number is not the average over the people infected while the epidemic grows. That average, now with a formula, is larger as long as the epidemic grows, and it falls with more tracing too. Whether it always falls with more testing is open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/contact-tracing-reproduction-number/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/contact-tracing-reproduction-number/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/contact-tracing-reproduction-number/verify">code</a> · The conjecture in Lean 4; for the average, the inequalities in Lean and the limit formulas argued on paper; numbers recomputed by a separate program and compared with simulations</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/tournament-capture-time"><img src="assets/tournament-capture-time.svg" width="100%" alt="Cops can need a long time to win on a tournament"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/tournament-capture-time">Cops can need a long time to win on a tournament</a></b><br>
In a tournament every two vertices are joined by one arrow. Cops and a robber move along the arrows in turn, and the smallest team of cops that can always win does so in some number of rounds. Slívová asked in 2015 whether one constant bounds that number for every tournament. No constant does: for each fixed k ≥ 2 there are tournaments on n vertices where k cops need about n^(k+1) rounds, the largest order possible on any graph. The cops hold the digits of a counter that no round can lower by more than one.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/tournament-capture-time/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/tournament-capture-time/verify">code</a> · Proof on paper for every k, checked by a second model; two-cop capture times on six tournaments by an exact solver; no Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/catching-the-centroid"><img src="assets/centroid-circle.svg" width="100%" alt="Catching the centroid"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/catching-the-centroid">Catching the centroid</a></b><br>
A circle on a random diameter of a convex region surrounds a given interior point with probability at most 1/3 + (ln 3)/6 ≈ 0.5164, and only the centre of an equilateral triangle attains this. Ethan Bolker conjectured it on Mathematics Stack Exchange.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/catching-the-centroid/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/catching-the-centroid/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/catching-the-centroid/verify">code</a> · Reduction to triangles by hand; triangles by an exhaustive search in interval arithmetic; only the weaker bound 14/27 in Lean</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/touching-pairs-of-curves"><img src="assets/touching-pairs-of-curves.svg" width="100%" alt="Curves that pairwise meet exactly once can have superlinearly many touching pairs"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/touching-pairs-of-curves">Curves that pairwise meet exactly once can have superlinearly many touching pairs</a></b><br>
Take n arcs in the plane, every two meeting in exactly one point, no three through a point, and count the pairs that touch rather than cross. Pach conjectured that there are O(n) of them; it was known for x-monotone arcs and when the endpoints lie in boundedly many faces. It is false. For every d there are 2^d such arcs, all starting on a common circle, whose touching graph is the d-dimensional cube: ½ n log₂ n touching pairs, every arc touching log₂ n others, and at least ¼ n log₂ n for every n. The arcs come from a rotation system with explicit local rules; a four-label lemma reduces its sphericity to diagrams on four labels, and a finite closure checks every such restriction in every dimension at once. When all the arcs start on one closed curve and stay on one side of it, as here, n log n is the true order: a matching upper bound is new in version 2. For arbitrary arcs the best upper bound stays O(n^(3/2)).<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/touching-pairs-of-curves/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/touching-pairs-of-curves/verify">code</a> · Proofs on paper, refereed by a second model with a fix check; the finite closure computed by two programs with no shared code (445 and 533 states, the same 246 four-label diagrams); full diagrams to d = 8; the finite search behind the upper bound done by two programs with no shared code; 122 altered rule sets and 23 planted errors rejected; no Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/heron-primitive-area-perimeter"><img src="assets/heron-primitive-area-perimeter.svg" width="100%" alt="Primitive Heron triangles with a common perimeter and area"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/heron-primitive-area-perimeter">Primitive Heron triangles with a common perimeter and area</a></b><br>
The triangles (24, 37, 37), (29, 29, 40) and (25, 34, 39) have coprime sides, perimeter 98 and area 420. Without coprimality any number of integer triangles can share a perimeter and an area; Bremner (2006) asked how many primitive ones can, and knew no four. Infinitely many pairs (P, A) carry at least five: five rows of quadratic forms in six linear factors share one square condition, an elliptic quartic, and a rational point of infinite order on it, approximated at the real place and finitely many primes, keeps all five triangles primitive after one division. Each of the counts 1, 2 and 3 also occurs exactly, infinitely often, by moving six primes of a finite example with Green, Tao and Ziegler's theorem. On any ray A = rP²/4 the count is eventually at most 2^(ρ−1), so unbounded counts, if they exist, must use infinitely many rays.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/heron-primitive-area-perimeter/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/heron-primitive-area-perimeter/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/heron-primitive-area-perimeter/verify">code</a> · Proofs on paper, refereed by a second model with a fix check; in Lean 4: every identity, the seed's square condition and gcds, the certificates' data and the curve model (31 theorems, 12 mutants rejected); exact counts and the seed by two programs with no shared code; infinite order and ranks in PARI/GP; 24 planted errors in the programs rejected</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/n-times-divisor-count"><img src="assets/n-times-divisor-count.svg" width="100%" alt="Primitive solutions of m d(m) = n d(n) and symmetric primes"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/n-times-divisor-count">Primitive solutions of m d(m) = n d(n) and symmetric primes</a></b><br>
18 d(18) = 27 d(27) = 108, where d counts divisors. Multiplying both sides by a coprime number gives more solutions, so Guy asked (Unsolved Problems in Number Theory, B12) whether there are infinitely many primitive ones. There are. For primes p &lt; q, a solution with m/n = p/q exists exactly when {p, q} is a symmetric pair, gcd(p − 1, q − 1) = q − p, or {2, 3}, and then m = p^x q^(qx−1), n = p^(x−1) q^(qx) with x = (p − 1)/(q − p) is the only primitive one. Banks, Pollack and Pomerance (2019) give infinitely many symmetric pairs.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/n-times-divisor-count/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/n-times-divisor-count/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/n-times-divisor-count/verify">code</a> · Proof on paper, refereed by a second model; in Lean 4: the reduction, existence and uniqueness, and the theorem from the Banks–Pollack–Pomerance lemma taken as a stated hypothesis; an independent Python recount to n = 300,000 against OEIS A338385; 11 planted errors in the programs and 16 in Lean rejected</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/right-triangle-area-plus-perimeter"><img src="assets/right-triangle-area-plus-perimeter.svg" width="100%" alt="Right triangles with a given area plus perimeter"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/right-triangle-area-plus-perimeter">Right triangles with a given area plus perimeter</a></b><br>
The right triangles (18, 80, 82) and (25, 60, 65) both have area plus perimeter 900. An early Greek manuscript, printed with Heron's Geometrica, asks for the right triangle whose area plus perimeter is a given number and solves it by writing the number as the semiperimeter times the inradius plus two. Almost every attained value belongs to exactly one triangle: the triangles up to X whose value is shared number O(√X (log X)^(1−1/500)), against about 0.2657 √X log X in all. A square sieve with the Weil bound and the multiplicative large sieve does the work. Shared values are still not rare: an explicit polynomial family gives at least (X/7776)^(1/10) − 2 of them up to X, and a census of all 260,500,604 triangles to 10¹⁵ finds 98 values shared by three and none by four.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/right-triangle-area-plus-perimeter/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/right-triangle-area-plus-perimeter/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/right-triangle-area-plus-perimeter/verify">code</a> · Density theorem on paper, refereed by a second model; in Lean 4: the collision identity and the polynomial family; census in C with an independent Python recheck to 10⁹; 15 planted errors in the programs and 11 in Lean rejected</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/consecutive-squares-jonquieres"><img src="assets/consecutive-squares-jonquieres.svg" width="100%" alt="A number and its square as sums of two consecutive squares, and de Jonquières' generalisation"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/consecutive-squares-jonquieres">A number and its square as sums of two consecutive squares, and de Jonquières' generalisation</a></b><br>
5 = 1² + 2² and 25 = 3² + 4². In 1878 de Jonquières claimed that 5 is the only number larger than 1 with this property, and that a number and its square can both be x² + t(x+1)² only for t in {1, 2, 4, 5, 7, 9}, with one number each; Dickson records that his proof covers only prime y. The first claim is true. The second fails twice over: 21 = (−2)² + 17·1² and 21² = 4² + 17·5², 309 = 1² + 77·2² and 309² = 34² + 77·35², and t = 7 has two numbers, 11 and 781. For every t ≤ 150 the solutions are found exactly: a gcd argument leaves finitely many conics, and their parametrisations lead to quartic Thue equations.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/consecutive-squares-jonquieres/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/consecutive-squares-jonquieres/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/consecutive-squares-jonquieres/verify">code</a> · Proof on paper, refereed by a second model; in Lean 4: the reduction, the square case, the counterexamples and the identities of the t = 1 proof; conics and quartic Thue equations solved by PARI/GP's unconditional solver, with and without congruence filters; an independent Python search; 14 planted errors in the programs and 11 in Lean rejected</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/catalan-three-prime-squares"><img src="assets/catalan-three-prime-squares.svg" width="100%" alt="Almost-prime points on Catalan's spheres x² + y² + z² = 3m²"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/catalan-three-prime-squares">Almost-prime points on Catalan's spheres x² + y² + z² = 3m²</a></b><br>
Catalan claimed in 1877 that three times any odd square prime to 5 is a sum of the squares of three primes other than 2 and 3: 3·9² = 5² + 7² + 13². It fails for m = 1 and 3 and holds up to 60 000; for large m it is a thin case of Hua's open conjecture. With primes replaced by almost-primes it is now proved: for every large odd m prime to 5 there are ≫ m^(1−ε) points with at most 8 prime factors in each coordinate and 16 in all, and for a positive proportion of m at most 5 in each and 8 in all, against 27 and 67 for general n. The points are a(i+j+k)ā for quaternions a of norm m, so their distribution modulo d comes from weight-two modular forms and the Ramanujan bound.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/catalan-three-prime-squares/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/catalan-three-prime-squares/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/catalan-three-prime-squares/verify">code</a> · Proof on paper, refereed by a second model with three fix checks; the sieve constants certified in exact arithmetic and recomputed in floating point; the search to 60 000 confirmed to 10 000 by a second program; in Lean 4: the elementary layer; 28 planted errors rejected</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/square-plus-cube-exact-k"><img src="assets/square-plus-cube-exact-k.svg" width="100%" alt="Integers that are a square plus a cube in exactly k ways"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/square-plus-cube-exact-k">Integers that are a square plus a cube in exactly k ways</a></b><br>
The number 2·553350⁶ is x² + y³ with x, y ≥ 1 in exactly two ways. The number of such representations is known to be unbounded; exact counts need more. For every k ≥ 0 infinitely many N have exactly k. On Y² = X³ + 2 let D_n be the square root of the denominator of X(nP), P = (−1, 1): then 2D_n⁶ has exactly as many representations as n has divisors m with X(mP) < 0. Those points fill the middle third of the real curve, between its two real points of order 3, so the divisors that count are read off from ternary digits, and Vinogradov's theorem on primes p with pθ mod 1 in a given interval produces every count.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/square-plus-cube-exact-k/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/square-plus-cube-exact-k/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/square-plus-cube-exact-k/verify">code</a> · Proof on paper, refereed by a second model; in Lean 4: the reduction to the curve, the count formula and the main theorems, from the cited inputs (Mordell–Weil group, strong divisibility, growth, the middle-third lemma, Vinogradov, Siegel) taken as hypotheses; the curve data and height constants certified in PARI/GP and the counts for k ≤ 4 by two programs with no shared code; 15 planted errors in the programs and 12 in Lean rejected</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/heron-equal-area-perimeter-exact-k"><img src="assets/heron-equal-area-perimeter-exact-k.svg" width="100%" alt="Exactly k Heron triangles with the same perimeter and area"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/heron-equal-area-perimeter-exact-k">Exactly k Heron triangles with the same perimeter and area</a></b><br>
The triangles (315, 420, 525) and (287, 468, 505) share perimeter 1260 and area 66150, and no other integer triangle does. Schinzel (1996) and van Luijk (2007) showed that arbitrarily many integer triangles can share a perimeter and an area; exact counts need more. For every k ≥ 0 infinitely many pairs (P, A) are shared by exactly k of them. On y² = x³ − 189x − 999 let D_n be the square root of the denominator of x(nG′), G′ = (−8, 1): for odd n, perimeter 12D_n and area 6D_n² belong to exactly as many triangles as n has divisors. The triangles live on a bounded oval, so strong divisibility and a height estimate suffice, with no primitive divisor theorem.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/heron-equal-area-perimeter-exact-k/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/heron-equal-area-perimeter-exact-k/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/heron-equal-area-perimeter-exact-k/verify">code</a> · Proof on paper, refereed by a second model; in Lean 4: the model, the isogeny algebra, the count formula and the main theorems, from the cited inputs (Mordell–Weil group, the odd-multiples lemma, Vélu, strong divisibility, growth) taken as hypotheses; the curve data and height constants certified in PARI/GP and the counts for odd n ≤ 9 by two programs with no shared code; 15 planted errors in the programs and 15 in Lean rejected</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/graceful-spectrum"><img src="assets/graceful-spectrum.svg" width="100%" alt="Every finite set is the graceful spectrum of a connected graph"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/graceful-spectrum">Every finite set is the graceful spectrum of a connected graph</a></b><br>
Label the vertices of a graph with m edges by distinct numbers from 0 to k+m−1 so that the differences along the edges are exactly k, k+1, …, k+m−1. A graph may allow this for some k and not for others: the triangle allows only k = 1. Slater conjectured that every finite set of positive integers is the set of allowed k for some graph (Graph Theory: Favorite Conjectures and Open Problems 1, 2016). It is, and the graph can be connected. A sparse random bipartite graph is so rigid that, for each k, it has essentially one candidate labelling; planted vertices make two labels collide for each unwanted k, and a triangle excludes all larger k. The proof shows that such a graph exists and does not name one.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/graceful-spectrum/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/graceful-spectrum/verify">code</a> · Proof on paper, not formalised, checked line by line and refereed by a second model; the intended labelling tested by computer on 40 random sets, 480 planted errors rejected; the rigidity of the random graph is not computer-checked</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/taxicab-exact-k"><img src="assets/taxicab-exact-k.svg" width="100%" alt="Integers that are sums of two positive cubes in exactly k ways"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/taxicab-exact-k">Integers that are sums of two positive cubes in exactly k ways</a></b><br>
1729 is a sum of two positive cubes in two ways, and it is classical that some integer is such a sum in at least r ways, for every r. The usual construction clears denominators and may create representations nobody asked for, so it does not give exact counts. For every k ≥ 0 infinitely many integers have exactly k representations. For k ≥ 1 take the first k multiples of (2, 1) with positive coordinates on u³ + v³ = 9, let D be the least common multiple of their denominators, and use 9D³. Every later multiple has a new prime in its denominator (Everest, Ingram and Stevens), so it cannot contribute.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/taxicab-exact-k/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/taxicab-exact-k/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/taxicab-exact-k/verify">code</a> · Proof on paper, with the primitive divisor theorem cited, refereed by a second model; in Lean 4: the coordinate change, the counting lemmas and the main theorems for sums and differences, from the cited inputs (Mordell–Weil group, Everest–Ingram–Stevens, infinitely many positive and mixed indices) taken as hypotheses; the curve data checked in PARI/GP and the counts for k ≤ 3 by two programs with no shared code; 26 planted errors in the programs and 15 in Lean rejected</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/fermat-equal-area-exact-k"><img src="assets/fermat-equal-area-exact-k.svg" width="100%" alt="Areas shared by exactly k Pythagorean triangles"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/fermat-equal-area-exact-k">Areas shared by exactly k Pythagorean triangles</a></b><br>
Fermat wrote to Mersenne in 1643 that as many right triangles with integer sides and one common area can be found as one pleases. Exact counts need more, since scaling rational triangles to integers can create extra ones. For every k ≥ 0 infinitely many integers are the area of exactly k such triangles. On y² = x³ − 36x take the multiples nQ of Q = (25/4, −35/8), and let eₙ be half the square root of the denominator of x(nQ): the area 6eₙ² belongs to exactly as many triangles as n has divisors. For n = 2 this is 29400, the area of (210, 280, 350) and (49, 1200, 1201) only.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/fermat-equal-area-exact-k/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/fermat-equal-area-exact-k/verify">code</a> · Proof on paper, with two theorems on elliptic divisibility sequences cited, refereed by a second model; the curve data checked in PARI/GP and the counts for n ≤ 6 by a separate Python program; 26 planted errors rejected; not formalised</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/restricted-overpartitions"><img src="assets/overpartition-blocks.svg" width="100%" alt="Two conjectures of Alanazi and Saikia on restricted overpartitions"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/restricted-overpartitions">Two conjectures of Alanazi and Saikia on restricted overpartitions</a></b><br>
In an overpartition the first copy of each part may be overlined. Count those of n with no part divisible by ℓ and no overlined part divisible by μ. Alanazi and Saikia conjectured in December 2026 that for (13, 2) the count at 4·13ᵏm − 1 is divisible by 13ᵏ, and that for (7, 4) the count at 4·7ᵏm − 1 is divisible by 7 to the power 1 + ⌊k/2⌋, for all k and m. Both hold, and neither exponent can be raised. Keeping every p-th coefficient acts as an infinite matrix on a family of modular functions; a trace bound and a recurrence reduce it to a finite computation, after which one small block decides how many factors of p each step gains.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/restricted-overpartitions/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/restricted-overpartitions/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/restricted-overpartitions/verify">code</a> · Lean 4 for the last part of the congruence proof only; two programs for the congruences, one for the exactness, tested on 200 direct values; 14 planted errors rejected; refereed by a second model</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/round-robin-borda"><img src="assets/round-robin-borda.svg" width="100%" alt="Round robin is the optimal draft for any number of agents"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/round-robin-borda">Round robin is the optimal draft for any number of agents</a></b><br>
Agents pick their favourite remaining item in a fixed order, before anyone's rankings are known. Which order maximises the expected total Borda score? Bouveret and Lang asked in 2011 whether strict alternation is optimal for every number of agents and items; Kalinowski, Narodytska and Walsh proved it for two agents in 2013 and asked again. It is, for sincere play: the optimal orders are exactly the prefixes of a repeated permutation. Give each agent a state that shrinks by r/(r + 1) when it picks; expected welfare is m + 1 times the sum of the states. If an optimal order passes over the largest state, either swapping the first two turns or renaming two agents throughout gains, so the largest state always picks next, and that is round robin.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/round-robin-borda/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/round-robin-borda/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/round-robin-borda/verify">code</a> · Lean 4 for the Borda theorem, average over all profiles and both directions, standard axioms, 8 planted errors rejected; Section 4 extensions on paper; exact enumeration and two independent rechecks</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/simple-22gon-invisible-points"><img src="assets/simple-22gon-invisible-points.svg" width="100%" alt="A simple 22-gon with two mutually invisible points"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/simple-22gon-invisible-points">A simple 22-gon with two mutually invisible points</a></b><br>
In a room whose walls are mirrors, with light absorbed at the corners, can two points fail to light each other? Tokarsky built a 26-sided room in 1995 and asked how few sides it can take; Castro found a simple 24-gon, and de Winter and Tokarsky asked in 2026 whether fewer than 24 is possible. It is: a simple 22-gon of 15 unit squares. The room is three mirror copies of a five-square tile, but light passes through four corners of the tile; a five-letter colouring that every light path must respect, with a half-turn at those corners, keeps P and Q apart. Whether fewer than 22 sides is possible stays open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/simple-22gon-invisible-points/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/simple-22gon-invisible-points/verify">code</a> · No Lean; proof by hand, checked line by line by a second model and refereed; every finite datum of the note checked exactly from its TeX source, 18 planted errors all rejected</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/ivrii-period-five"><img src="assets/ivrii-period-five.svg" width="100%" alt="Ivrii's conjecture for period five: no five-reflective complex billiards"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/ivrii-period-five">Ivrii's conjecture for period five: no five-reflective complex billiards</a></b><br>
Ivrii conjectured that in a billiard table with smooth boundary the periodic orbits form a set of measure zero. Glutsyuk reduced tables bounded by analytic arcs to complex billiards and conjectured that no complex analytic planar billiard has an open set of k-periodic orbits for odd k, proving k = 3 and the algebraic case away from the isotropic points. This settles k = 5 for all analytic mirrors, circles included. Pushing one edge of an orbit to an isotropic line sends the other vertices to infinity at rates that would have to satisfy u² = u + 1, which has no rational root; for transcendental mirrors a signed perimeter places the billiard in an algebraic family and a weight on meromorphic differentials replaces degrees. So five-periodic orbits have measure zero on every planar table bounded by finitely many analytic arcs, and, with Fierobe's smooth-to-analytic reduction, smooth arcs.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/ivrii-period-five/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/ivrii-period-five/verify">code</a> · No Lean (the analytic geometry is not in Mathlib); proofs by hand, each re-derived by a second model, cold-checked and refereed; symbolic checks that assert their conclusions</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/stembridge-two-row-tp2-all-n"><img src="assets/stembridge-alln.svg" width="100%" alt="Two-row monomial immanants are nonnegative on TP₂ matrices"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/stembridge-two-row-tp2-all-n">Two-row monomial immanants are nonnegative on TP₂ matrices</a></b><br>
Stembridge asked in 1992 whether nonnegative 2 × 2 minors are enough to make a monomial immanant φ^λ[A] of a two-row shape nonnegative; for λ = (a,b) it says that ab times the total weight of permutations of cycle type (a,b) is at least n times that of the n-cycles. They are enough, for every two-row shape and every n. In a multiplicative parametrisation each n-cycle with a marked vertex splits its weight into portions along two trajectories, the switch-and-rewind map of Ganesh and Nguyen sends each portion to a permutation of type (a,b), and a nesting property of the rectangles swept by the switches shows that no recipient is overpaid.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/stembridge-two-row-tp2-all-n/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/stembridge-two-row-tp2-all-n/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/stembridge-two-row-tp2-all-n/verify">code</a> · The case a > b ≥ 2 in Lean 4, character identity cited; two independently written exhaustive audits</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/sun-series-one-over-pi"><img src="assets/sun-series.svg" width="100%" alt="Four of Zhi-Wei Sun's series for 1/π"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/sun-series-one-over-pi">Four of Zhi-Wei Sun's series for 1/π</a></b><br>
Let Fₙ(x) = Σₖ C(n,k)C(n+2k,2k)C(2k,k)xⁿ⁻ᵏ. Sun conjectured four series Σ(αn+β)C(2n,n)Fₙ(x)tⁿ for 1/π, two in 2011–12 and two in 2020, such as Σ (357n+103)C(2n,n)Fₙ(−324)/2160ⁿ = 90/π; van Hoeij, Tsai and Ye listed them as open in 2024. All four hold. At fixed x the generating function satisfies an equation of order four, and a search finds none of order three; but along rational curves through Sun's points, with x and t moving together, it satisfies a symmetric square parametrised by an eta quotient of level 30 or 10. His points become complex multiplication points, modular equations of degrees 2, 5 and 7 give the constants, and one more identity turns his weight n into the derivative along the curve.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/sun-series-one-over-pi/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/sun-series-one-over-pi/verify">code</a> · No Lean; computer-assisted: exact certificates (SymPy, PARI/GP) past valence and polar bounds, a separate recheck sharing no code (partly numerical), 28 mutants; proof found by Codex, checked by two models</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/three-paths-bijection"><img src="assets/three-paths.svg" width="100%" alt="A bijection for three dominated lattice paths"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/three-paths-bijection">A bijection for three dominated lattice paths</a></b><br>
Count triples of lattice paths from (0,0) to (m,n) in which the second and third stay weakly below the first. Kreweras and Niederhausen found (m+n+1)!(2m+2n+1)!/((m+1)!(2m+1)!(n+1)!(2n+1)!) by algebra, and Stanley's Bijective Proof Problem 235 asks for a bijection. Here is one: write a short binary word twice around a circle above a long one, cut where the walk first reaches its lowest point, swap two bits, and the walk now has exactly two places to start that stay positive. When those two starts are opposite, the circle is a triple of paths.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/three-paths-bijection/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/three-paths-bijection/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/three-paths-bijection/verify">code</a> · Fully formalised in Lean 4: the bijection, identity (2) and formula (1) for all m, n; a program written from the text and an independent bit-string check</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/gaussian-tetrahedron-quantiser"><img src="assets/tarpey.svg" width="100%" alt="The best four points for a three-dimensional Gaussian"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/gaussian-tetrahedron-quantiser">The best four points for a three-dimensional Gaussian</a></b><br>
Which four points best quantise a standard Gaussian vector in three dimensions, sending each sample to its nearest point so as to keep the mean squared error smallest? Tarpey conjectured a regular tetrahedron centred at the origin (the planar case is Gou and Long's), and it is. The problem reduces to one inequality: for four unit vectors uᵢ and any shift y, the expected maximum of ⟨G + y, uᵢ⟩ is at most √(|y|² + w²). At y = 0 this is the simplex mean width inequality. For small shifts a Lorentz boost of the sphere lets the four-cap theorem of Fejes Tóth apply at every cap height; for larger shifts soft covers are certified in interval arithmetic, and beyond |y| = 5.5 one rational evaluation suffices. Equality holds only for the centred regular tetrahedron.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/gaussian-tetrahedron-quantiser/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/gaussian-tetrahedron-quantiser/verify">code</a> · No Lean; computer-assisted: interval-arithmetic covers (Arb at 100 bits and 600-digit intervals) and exact rational checks, each with an independent recheck sharing no code; checked by two models</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/happy-edge-redrawing"><img src="assets/happy-edge.svg" width="100%" alt="A happy edge is never redrawn"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/happy-edge-redrawing">A happy edge is never redrawn</a></b><br>
Two plane drawings of a graph with the same vertices can sometimes be joined by redrawing one edge at a time, keeping the drawing plane at every step. Goetze, Sommer and Ueckerdt asked whether a shortest such sequence ever moves an edge drawn the same way at both ends. It never does. Unroll the sphere around the edge into a strip: every edge not touching its endpoints winds around them with zero net turn, so its lift starts and ends in the central band, and one map squeezing the whole strip into that band carries every curve of the sequence across at once. Each step on the happy edge becomes a repetition, so the sequence gets exactly that many steps shorter.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/happy-edge-redrawing/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/happy-edge-redrawing/lean">Lean</a> · In Lean 4 for the analytic and combinatorial core (standard axioms, 12 mutants); the topological frame cited or argued in the paper; checked step by step by two models</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/involution-grothendieck-transition"><img src="assets/inv-groth.svg" width="100%" alt="Transition equations for involution Grothendieck polynomials"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/involution-grothendieck-transition">Transition equations for involution Grothendieck polynomials</a></b><br>
Schubert and Grothendieck polynomials obey transition equations, and these drive the proofs of their pipe dream formulas. For the involution Grothendieck polynomials, the K-theory analogues indexed by involutions, Marberg, Morales and Yu and Hamaker and Weigandt note that no such equations had been written down. They hold for every involution and every orbit: multiplying by 1 + βx_{j⊕k} carries a weighted sum below the orbit to a weighted sum above it. The index sets are not closures of the Monk covers, which are too large, but the involutions whose rank matrix changes only where the covers raise it. Version 2 uses them to prove the bumpless pipe dream formula conjectured by Marberg, Morales and Yu.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/involution-grothendieck-transition/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/involution-grothendieck-transition/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/involution-grothendieck-transition/verify">code</a> · The transition formula in Lean 4, with only the cited results as hypotheses (standard axioms, 9 mutants); the pipe dream formula by hand; exact polynomial identities (up to size 8, and size 7 for the pipe dream formula) in two programs sharing no code</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/pang-bpd-bijection"><img src="assets/pang-bpd.svg" width="100%" alt="Pang's map on symmetric bumpless pipe dreams is a bijection"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/pang-bpd-bijection">Pang's map on symmetric bumpless pipe dreams is a bijection</a></b><br>
Two expansions of the fpf-involution Schubert polynomial run over two families: reduced bumpless pipe dreams fixed by transposition, and the fpf-involution pipe dreams of Hamaker, Marberg and Pawlowski. Pang conjectured in 2022 that his symmetric version of the Gao–Huang bijection matches them one to one; Hamaker and Weigandt list it as the reduced case of their Problem 7.2. True for every fixed-point-free involution. The two mirrored column moves of each shift always stop in the same row, even when the moved rectangle crosses the diagonal, and consecutive steps from the same row pop smaller and smaller columns, by an invariant on the vertical runs the previous step left behind.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/pang-bpd-bijection/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/pang-bpd-bijection/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/pang-bpd-bijection/verify">code</a> · In Lean 4 except two cited results (Hamaker–Marberg–Pawlowski Thm. 3.12 and the equal counts); two implementations sharing no code agree for n ≤ 10</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/hall-littlewood-three-rows"><img src="assets/hl-three-rows.svg" width="100%" alt="Changing the Hall–Littlewood parameter from t to t+1 is positive"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/hall-littlewood-three-rows">Changing the Hall–Littlewood parameter from t to t+1 is positive</a></b><br>
Bhattacharya conjectured that the transition coefficients from modified Hall–Littlewood functions at parameter t+1 to those at t lie in Z≥0[t]; Bhattacharya, Dai, Hou and Tong proved hooks, two columns and a few column families. True for all partitions. Insert rows one at a time with Jing's operator corrected by deleting boxes first: inserting a long row and then deleting is positive by a Pieri rule, and the price of the correction is the series (1 − x)(1 − tx)/(1 − qx), whose x-coefficient q − 1 − t vanishes exactly at q = t+1. Version 3 adds unimodality for hooks, via a criterion: if W has nonnegative coefficients and all roots on the unit circle, then W(1+t) is log-concave.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/hall-littlewood-three-rows/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/hall-littlewood-three-rows/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/hall-littlewood-three-rows/verify">code</a> · Lemma 7.4, Theorem 7.2 and Corollary 7.3 in Lean 4; the rest proved by hand and checked step by step by two models; the recursion matches exact charge-statistic data for every pair with |μ| ≤ 15, and the finite cases of the hook theorem are checked exactly by two programs sharing no code</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/three-row-pawns"><img src="assets/pawns.svg" width="100%" alt="Removing pawns on three rows: only 3 × 3 is a second-player win"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/three-row-pawns">Removing pawns on three rows: only 3 × 3 is a second-player win</a></b><br>
Pawns stand on a 3 × n grid; a move removes any pawns from one row or one column, and whoever cannot move loses. This is the two-dimensional Nim of Eggleton, Fraenkel and Rothschild; boards with an even side were settled by symmetry, and odd boards only by computer for small n. For every odd n ≥ 5 the first player wins by clearing the top row from n − 3 columns. The proof describes the second-player wins exactly when at most three columns hold a top-row pawn, by an eventually periodic rule, and checks it for every size with a Presburger certificate in Z3.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/three-row-pawns/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/three-row-pawns/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/three-row-pawns/verify">code</a> · Lean 4 for the key step and odd n ≥ 5; Z3 certificate for all sizes, exact solver and independent audit on 93.5 million positions, move-elimination check</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/narrow-misere-dots-and-boxes"><img src="assets/dots-boxes.svg" width="100%" alt="In misère Dots-and-Boxes on a strip, the first player needs only a quarter"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/narrow-misere-dots-and-boxes">In misère Dots-and-Boxes on a strip, the first player needs only a quarter</a></b><br>
In misère Dots-and-Boxes the player who completes fewer boxes wins. On a 1 × n strip the first player wins, and Collette, Demaine, Demaine and Langerman's 2015 strategy completes at most ⌊(n−1)/3⌋ boxes; they asked whether the second player can force that many. No: the same strategy, with its free choices fixed (answer an attack on the side set by its parity in the run, spend free moves defusing half-built traps), never completes more than ⌊(n−1)/4⌋. A potential counting the second player's threats falls with every box taken. Exact search: ⌊(n−1)/4⌋ is optimal up to n = 12.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/narrow-misere-dots-and-boxes/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/narrow-misere-dots-and-boxes/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/narrow-misere-dots-and-boxes/verify">code</a> · Theorem and corollary in Lean 4, the game itself included; exact solver to n = 12, strategy and potential checked on every turn, independent programs</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/all-in-matching-stacks"><img src="assets/all-in.svg" width="100%" alt="Matching a richer stack lowers the risk of going out first"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/all-in-matching-stacks">Matching a richer stack lowers the risk of going out first</a></b><br>
Three players bet all-in in random pairs: the poorer of the two stakes everything on a fair coin. Angel and Holmes conjectured that raising your stack to match a richer opponent always lowers your chance of being the first one out, although more money in general does not. True. Small and large third stacks follow from a game against an immortal opponent; the middle band is covered by an exact certificate of 70,373 convex cells, each certified by a truncated recursion with a proved tail bound, and re-checked by an independent program.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/all-in-matching-stacks/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/all-in-matching-stacks/verify">code</a> · Computer-assisted, no Lean; exact integer certificate and an independent checker sharing no code</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/digraph-placement-two-questions"><img src="assets/digraph-hub.svg" width="100%" alt="Every value is a strongly connected Digraph placement game"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/digraph-placement-two-questions">Every value is a strongly connected Digraph placement game</a></b><br>
Clow and McKay asked whether some game values have no connected Digraph placement realisation. None: add a blue vertex joined both ways to everything. Moving there clears the board, a move Left never needs when Left already wins moving first, so the value is unchanged and the digraph becomes strongly connected, at the cost of one vertex for nonzero values (tight for integers 2 and above). The same note lists every value with exactly one blue vertex, answering Clow, Davies and McKay's Open Problem 5.3: a few families of numbers and one family of switches, with the least number of red vertices for each.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/digraph-placement-two-questions/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/digraph-placement-two-questions/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/digraph-placement-two-questions/verify">code</a> · Lemma 1, Theorem 2 and Theorem 3 in Lean 4; exact canonical-form checks and an independent exhaustive search of every position up to 5 vertices</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/digraph-placement-nimbers"><img src="assets/nimbers.svg" width="100%" alt="The nimber *n needs 2n vertices"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/digraph-placement-nimbers">The nimber *n needs 2n vertices</a></b><br>
In Digraph placement each player deletes a vertex of their colour and everything it points to. Clow and McKay built the nimber *n on 2n vertices and conjectured that nothing smaller works. True: in any Digraph placement game equal to *n, Left can make n moves in a row, each on its own blue vertex, and by colour symmetry Right can too. The engine is one tempo lemma: a position no better than *m for Left, but not at most *j for some j < m, gives Left j + 1 consecutive moves.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/digraph-placement-nimbers/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/digraph-placement-nimbers/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/digraph-placement-nimbers/verify">code</a> · Main results in Lean 4; three exact programs, two sharing no code with the first, every digraph up to 5 vertices</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/booby-trap-stars"><img src="assets/booby-trap.svg" width="100%" alt="The partition strategy is optimal on every star"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/booby-trap-stars">The partition strategy is optimal on every star</a></b><br>
A defender hides one booby trap on a network; an attacker takes a connected piece and gains its length unless the trap is inside. Lidbetter and Lin solved symmetric and three-armed stars and conjectured that the attacker's partition strategy is optimal on every star and every tree. True for every star: a defender who spreads the trap near the centre with density W/(a − y)² makes every tail of a long arc starting inside its support pay exactly W, and then no connected piece beats the best partition of the star. Salim Rostami has since reported a proof for every tree (arXiv 2612.38048).<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/booby-trap-stars/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/booby-trap-stars/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/booby-trap-stars/verify">code</a> · The two guarantees of the theorem in Lean 4; two exact programs sharing no code, every star with arcs of denominator up to 24</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/patrol-equal-visits"><img src="assets/patrol.svg" width="100%" alt="Equal visits are best"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/patrol-equal-visits">Equal visits are best</a></b><br>
A patroller visits a location m times per cycle; an attacker arrives at random and is caught at a constant rate while the patroller is present. Mellor, Glazebrook, Lin and Shone proved for two visits that equal search times and equal gaps are best, and conjectured it for every m. True for every m: the attacker's expected time is a quadratic form in the gaps whose kernel is a Green's function on a circle, which turns the problem into a sum of tanh terms, one per visit, maximised when the visits are equal.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/patrol-equal-visits/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/patrol-equal-visits/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/patrol-equal-visits/verify">code</a> · Theorem 1 in Lean 4, with the attacker model as definitions; two programs sharing no code, one exact on 227,800 patterns</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/prism-colourings-orientations"><img src="assets/prism-colourings.svg" width="100%" alt="Colouring and orienting the prism"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/prism-colourings-orientations">Colouring and orienting the prism</a></b><br>
The prism Cₙ × K₂ has (q² − 3q + 3)ⁿ + (q − 1)(3 − q)ⁿ + (q − 1)(1 − q)ⁿ + q² − 3q + 1 proper colourings and 7ⁿ − 2·4ⁿ − 2ⁿ⁺¹ + 5 acyclic orientations, classical formulas from a recurrence. Stanley asks for direct proofs. Here are both: an orientation is acyclic exactly when it has no directed square and no winding cycle, counted through rings and blocks; colourings by inclusion-exclusion at each gap.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/prism-colourings-orientations/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/prism-colourings-orientations/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/prism-colourings-orientations/verify">code</a> · The whole note in Lean 4; two programs sharing no code, all orientations to n = 7</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/factorial-tree-digraphs"><img src="assets/factorial-tree.svg" width="100%" alt="The factorial tree and digraphs of paths and cycles"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/factorial-tree-digraphs">The factorial tree and digraphs of paths and cycles</a></b><br>
In the factorial tree each child adds q times an ancestor's label to its parent's. Stanley's exercise: the labels at height n sum to the digraphs on n vertices made of paths and cycles, q per path, and he asks for a direct proof. Here is a bijection: read each label as walks down the tree, and each jump starts a path; the cycles come along too.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/factorial-tree-digraphs/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/factorial-tree-digraphs/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/factorial-tree-digraphs/verify">code</a> · The whole proof in Lean 4; two programs sharing no code, every object to n = 8</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/q-catalan-eventual-unimodality"><img src="assets/q-catalan.svg" width="100%" alt="The Carlitz–Riordan q-Catalan coefficients are eventually unimodal"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/q-catalan-eventual-unimodality">The Carlitz–Riordan q-Catalan coefficients are eventually unimodal</a></b><br>
Count Dyck paths of semilength n by the area under them. Winston and Kleitman (1983) and Stanton (1990) conjectured that every such row rises and then falls. Proved for all large n: six area ranges, each read through a tilted law (double counting, a saddle point, Airy asymptotics, a local limit theorem, a three-lines argument, an injection), all driven by one uniform bound on the characteristic function of the area. The threshold has no effective bound, so 400 < n < n₀ stays open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/q-catalan-eventual-unimodality/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/q-catalan-eventual-unimodality/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/q-catalan-eventual-unimodality/verify">code</a> · The characteristic-function bound and the large-area lemmas in Lean 4; exact rows to n = 400 by two programs sharing no code</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/slit-plane-catalan"><img src="assets/slit-plane-catalan.svg" width="100%" alt="Catalan numbers on the slit plane"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/slit-plane-catalan">Catalan numbers on the slit plane</a></b><br>
Walks on the square lattice that never return to the half-line left of the origin are counted by Catalan numbers: 4ⁿCₙ of length 2n + 1 end at (0, 1). Stanley asks for combinatorial proofs of these formulas. Here are six: cut each walk at the axis, sort the pieces into cycles, and match loops with signed pairs of Dyck paths by a sign-reversing involution.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/slit-plane-catalan/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/slit-plane-catalan/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/slit-plane-catalan/verify">code</a> · The whole note in Lean 4, Shapiro's identity included; two programs sharing no code</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/wilf-identity-involutions"><img src="assets/wilf.svg" width="100%" alt="A direct proof of Wilf's identity for permutations without long increasing subsequences"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/wilf-identity-involutions">A direct proof of Wilf's identity for permutations without long increasing subsequences</a></b><br>
For even k, Wilf proved in 1992 that C(2n, n) times the permutations of n with no increasing subsequence longer than k equals an alternating sum of products of involution counts, using Bessel determinants, and asked for a combinatorial proof. Here is one: the involutions become two teams of walkers beside a wall, the singly occupied sites trace closed curves, and a parity rule makes every wall bounce on one curve the same colour, so swapping colours along a curve pairs off all the negative terms.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/wilf-identity-involutions/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/wilf-identity-involutions/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/wilf-identity-involutions/verify">code</a> · The whole argument in Lean 4, Robinson–Schensted included; every history to k = 8, n = 5 checked, and an independent check sharing no code</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/long-cycle-commutators"><img src="assets/long-cycle-commutators.svg" width="100%" alt="A combinatorial count of the commutators equal to a long cycle"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/long-cycle-commutators">A combinatorial count of the commutators equal to a long cycle</a></b><br>
For odd n, the cycle (1 2 … n) is a commutator u v u⁻¹ v⁻¹ in exactly 2n·n!/(n+1) ways. The classical proof uses characters; Stanley's Bijective Proof Problem 84 asks for a combinatorial one. Here it is: from the Goupil–Schaeffer formula for unicellular maps, sign-reversing involutions cancel the count down to marked words, and a flagged telescope finishes it.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/long-cycle-commutators/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/long-cycle-commutators/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/long-cycle-commutators/verify">code</a> · The whole argument after the cited Goupil–Schaeffer formula in Lean 4, and the count itself proved in Lean with no hypothesis (by the classical character route); two programs sharing no code, to n = 9</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/description-tree-refinement"><img src="assets/description-trees.svg" width="100%" alt="The description-tree refinement of the Gross–Witten–Wadia numerators"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/description-tree-refinement">The description-tree refinement of the Gross–Witten–Wadia numerators</a></b><br>
A lattice gauge theory expansion produces integer rows 1; 2, −2; 5, −14, 5; … whose sizes add up to the number of rooted bridgeless cubic maps. Voloshyn conjectured that each row counts Cori and Schaeffer's description trees by leaves plus maximal labels. Proved for every row: keep the root label as a catalytic variable, solve by the quadratic method, and match a hypergeometric differential equation.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/description-tree-refinement/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/description-tree-refinement/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/description-tree-refinement/verify">code</a> · Recurrence, uniqueness, Lemma 2 and the quartic identity in Lean 4; exact SymPy certificates; brute force and an independent recheck</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/nonnested-matchings"><img src="assets/nonnested.svg" width="100%" alt="Non-nested matchings in ordered graphs"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/nonnested-matchings">Non-nested matchings in ordered graphs</a></b><br>
Draw arcs between points on a line. How many can you draw with no k disjoint arcs, none inside another? Barát, Freschi and Tóth conjectured (k − 1)n; it fails from k = 5. Proved for k = 3 (2n, in both forms) and for k = 4 (3n) via the star polygons of 2- and 3-triangulations, and the strong form disproved for k = 4 by a 9-vertex graph: the conjecture is now decided for every k.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/nonnested-matchings/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/nonnested-matchings/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/nonnested-matchings/verify">code</a> · Theorems 1 and 2 and the star lemmas of Theorem 3 in Lean 4 (Capoyleas–Pach and Pilaud–Santos as stated hypotheses); every computation by two programs sharing no code</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/mahonian-superdiagonals"><img src="assets/mahonian.svg" width="100%" alt="The superdiagonals of the Mahonian triangle"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/mahonian-superdiagonals">The superdiagonals of the Mahonian triangle</a></b><br>
Count permutations of n with n + i inversions and collect them as n varies. Claesson, Franklín and Steingrímsson conjectured that these superdiagonals are the main diagonal divided by a power of xC(x), up to a rational correction Pᵢ/(1 − x)^i of degree 3i − 2. Proved, with Pᵢ explicit: a three-term recurrence across the diagonals, pinned down by the subdiagonals, plus the first two-part partition (n+1)+(n+1), which gives the leading term.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/mahonian-superdiagonals/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/mahonian-superdiagonals/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/mahonian-superdiagonals/verify">code</a> · Fully formalised in Lean 4: the identity, the explicit Pᵢ and its degree, no hypotheses; P₁ to P₄ checked against the published values</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/simmons-left-loaded"><img src="assets/simmons-left-loaded.svg" width="100%" alt="Binomial distributions with integer mean are left-loaded"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/simmons-left-loaded">Binomial distributions with integer mean are left-loaded</a></b><br>
Compare the two tails of Bin(n, m/n) at each distance i from the mean: the lower tail wins near the mean and loses further out, yet for n > 2m every partial sum up to k = m stays positive, as Fokkink, Papavassiliou and Pelekis conjectured (first proved by Y. Zhang, November 2026). The trick is to keep summing past i = m, where the total is exactly zero.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/simmons-left-loaded/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/simmons-left-loaded/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/simmons-left-loaded/verify">code</a> · Binomial theorem in Lean 4; exact checks to n = 400 by two independent programs</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/renyi-ulam-two-lies"><img src="assets/renyi-ulam-two-lies.svg" width="100%" alt="Even splitting in the Rényi–Ulam game: optimal with two lies, not with three or more"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/renyi-ulam-two-lies">Even splitting in the Rényi–Ulam game: optimal with two lies, not with three or more</a></b><br>
Find a hidden candidate with yes-or-no questions when up to two answers may be lies. Pálvölgyi conjectured in 2014 that, from a position where every class is even, asking about exactly half of each class is never beaten. True for two lies, by a congruence no other first question can avoid; false for three or more, where a congruence two questions deep makes halving cost one extra question.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/renyi-ulam-two-lies/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/renyi-ulam-two-lies/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/renyi-ulam-two-lies/verify">code</a> · Two-lie argument and three-lie obstruction in Lean 4; certificates checked by two independent programs</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/frank-copula-inflation"><img src="assets/frank-inflation.svg" width="100%" alt="Discretising a Frank copula can inflate correlation"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/frank-copula-inflation">Discretising a Frank copula can inflate correlation</a></b><br>
Cut a Frank-copula pair into ordinal categories and the scores can be more correlated than the latent pair: fifteen categories already give 0.8604 against Spearman's rho 0.8602, refuting Barbiero's attenuation conjecture, and it fails for every nonzero parameter.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/frank-copula-inflation/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/frank-copula-inflation/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/frank-copula-inflation/verify">code</a> · Closed-form regression, non-affinity and first variation in Lean 4; example certified by two interval-arithmetic programs</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/remoteness-three-branch-trees"><img src="assets/remoteness.svg" width="100%" alt="Remoteness minimisers with three branch vertices"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/remoteness-three-branch-trees">Remoteness minimisers with three branch vertices</a></b><br>
Glue paths of lengths 53, 23, 21, 9, 9, 9 and six 1s into a tree with the smallest remoteness: every best tree has three branch vertices, refuting Conjecture 4.4 of Allie, du Preez, Hefty and Mafunda. The conjecture does hold for lengths (L, p, h, …, h).<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/remoteness-three-branch-trees/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/remoteness-three-branch-trees/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/remoteness-three-branch-trees/verify">code</a> · Comparison with every starlike and two-branch tree in Lean 4; minimality by two independent programs</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/biased-hitomezashi-loops"><img src="assets/hitomezashi-biased.svg" width="100%" alt="Loop density of biased hitomezashi patterns"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/biased-hitomezashi-loops">Loop density of biased hitomezashi patterns</a></b><br>
Label every grid line 0 with probability p and stitch alternate segments. The expected number of closed loops per cell has a closed form for every p (Defant and Kravitz did p = 1/2); the fair coin is the unique minimum, and two different biases also have a closed form.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/biased-hitomezashi-loops/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/biased-hitomezashi-loops/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/biased-hitomezashi-loops/verify">code</a> · Label lemmas and series evaluation in Lean; remaining steps by paper proof and exact checks</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/magic-squares-genus-one"><img src="assets/msos-genus1.svg" width="100%" alt="Genus-one curves on the magic-square-of-squares surface"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/magic-squares-genus-one">Genus-one curves on the magic-square-of-squares surface</a></b><br>
Magic squares of nine squares are rational points of the Auel-Singer surface in P⁸. Its only curves of geometric genus one and degree at most six are the sixteen known quartics where the centre entry vanishes; in degree seven, 110 of 8280 configurations remain open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/magic-squares-genus-one/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/magic-squares-genus-one/verify">code</a> · Certified exclusions recomputed by independent code; no Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/fibonacci-cycle-eigenvalues"><img src="assets/fibonacci-cycle.svg" width="100%" alt="Double eigenvalues of Fibonacci-weighted cycles"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/fibonacci-cycle-eigenvalues">Double eigenvalues of Fibonacci-weighted cycles</a></b><br>
Weight the edges of an n-cycle along the Fibonacci word. At n = 4F(k) exactly F(k) Laplacian eigenvalues are double, for any two positive weights a ≠ b (k ≥ 4); for weights 1 and 2 the eigenvalue 1 is double only at n = 20, 33, 53, 106. Foltz's conjecture, OEIS A401899.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/fibonacci-cycle-eigenvalues/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/fibonacci-cycle-eigenvalues/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/fibonacci-cycle-eigenvalues/verify">code</a> · Exact computation over Q[λ] with an independent recheck; transfer-matrix steps in Lean 4</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/moment-of-capture"><img src="assets/finch-capture.svg" width="100%" alt="The moment of capture"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/moment-of-capture">The moment of capture</a></b><br>
In xₙ = xₙ₋₁ + xₙ₋ₖ² mod 3, the pre-period ends exactly six steps before the zero run that forces the 4-cycle, for every k ≥ 3; it fails for k = 2. Finch's Conjecture 23 (first proved by A. Shostka, November 2026).<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/moment-of-capture/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/moment-of-capture/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/moment-of-capture/verify">code</a> · Lean 4 for k ≥ 6 and k = 2; k = 3 by computation</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/spectre-twelve-fold"><img src="assets/spectre.svg" width="100%" alt="A periodic twelve-fold tiling by the Spectre"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/spectre-twelve-fold">A periodic twelve-fold tiling by the Spectre</a></b><br>
The Spectre tiles the plane only non-periodically, but 54 rotated and translated copies, repeated by a lattice, cover almost every point exactly 12 times. Andrew Bayly's question.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/spectre-twelve-fold/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/spectre-twelve-fold/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/spectre-twelve-fold/verify">code</a> · Straight Spectre in Lean; curved Spectres by the same certificate</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/phyllotaxis-irregularity"><img src="assets/phyllotaxis.svg" width="100%" alt="Irregularity versus growth rate in phyllotaxis"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/phyllotaxis-irregularity">Irregularity versus growth rate in phyllotaxis</a></b><br>
In disk-stacking phyllotaxis, separate bounds on irregularity, notch angle and growth rate cannot guarantee a Fibonacci transition: near every hexagonal front, an explicit cone of perturbed fronts makes a pentagon on the very first disk.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/phyllotaxis-irregularity/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/phyllotaxis-irregularity/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/phyllotaxis-irregularity/verify">code</a> · First-order lemmas in Lean; first-disk theorem by hand</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/steady-state-dichotomy"><img src="assets/steady-states.svg" width="100%" alt="One determinant decides the steady states"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/steady-state-dichotomy">One determinant decides the steady states</a></b><br>
For three-species quadratic zero-one networks, the sign of one 3 × 3 determinant of rate constants separates an absorbing box with 1, 3 or 5 steady states from finite-time escape with 0, 2 or 4; four and five are attained.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/steady-state-dichotomy/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/steady-state-dichotomy/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/steady-state-dichotomy/verify">code</a> · Both extreme examples in Lean; dichotomy by hand</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/product-state-trajectories"><img src="assets/product-state.svg" width="100%" alt="When a product state stays a product state"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/product-state-trajectories">When a product state stays a product state</a></b><br>
If a Hamiltonian keeps one product state a product state at all times, a constant local Hamiltonian generates the same trajectory, whatever the spectrum; constant entanglement alone is not enough. A Physics Stack Exchange question.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/product-state-trajectories/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/product-state-trajectories/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/product-state-trajectories/verify">code</a> · Core and Section 6 in Lean; final assembly by hand</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/common-quartets"><img src="assets/quartets.svg" width="100%" alt="Common quartets of three trees"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/common-quartets">Common quartets of three trees</a></b><br>
Any three phylogenetic trees on 14 species agree on some four-species subtree, and 13 is not enough; for k trees the threshold is between 2ᵏ + 2 and 2·3ᵏ⁻¹ + 1. Snir and Yuster's question.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/common-quartets/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/common-quartets/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/common-quartets/verify">code</a> · Bounds and examples in Lean; h(3) ≤ 14 by checked SAT proofs</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/critical-discs-cover"><img src="assets/critical-discs-cover.svg" width="100%" alt="Critical random discs cover the disc"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/critical-discs-cover">Critical random discs cover the disc</a></b><br>
Discs of areas π, π/2, π/3, … with uniform centres cover the unit disc almost surely, assuming Zhou's new criterion for the interior; the rim follows from Shepp's theorem.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/critical-discs-cover/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/critical-discs-cover/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/critical-discs-cover/verify">code</a> · Conditional on Zhou; analytic core in Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/zeta-along-a-semicircle"><img src="assets/zeta-along-a-semicircle.svg" width="100%" alt="Zeta along a semicircle"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/zeta-along-a-semicircle">Zeta along a semicircle</a></b><br>
|ζ(z)| rises strictly along the semicircle from the trivial zero −4 to 6, and along the one from −2; along the semicircles through −6, −8, …, −40 it dips. Computer assisted in ball arithmetic.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/zeta-along-a-semicircle/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/zeta-along-a-semicircle/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/zeta-along-a-semicircle/verify">code</a> · Computer assisted; reductions in Lean</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/every-path-count-but-three"><img src="assets/every-path-count-but-three.svg" width="100%" alt="Every path count except three"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/every-path-count-but-three">Every path count except three</a></b><br>
The largest number of simple paths between two vertices of a graph can be every positive integer except 3: four families where a path can use only one added vertex give 2a, 6a + 1, 6a + 9, 6a + 11.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/every-path-count-but-three/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/every-path-count-but-three/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/every-path-count-but-three/verify">code</a> · Construction in Lean; 3 impossible by hand</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/debruijn-cycles-two-short"><img src="assets/debruijn-cycles-two-short.svg" width="100%" alt="De Bruijn cycles two short"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/debruijn-cycles-two-short">De Bruijn cycles two short</a></b><br>
B(n) has (2ⁿ − (−1)ⁿ)/3 · 2^(2ⁿ⁻¹ − 2n + 2) cycles of length 2ⁿ − 2, proving a 1972 count and correcting the formula printed in 1982: a rank-one Laplacian change, inverted exactly because the walk mixes in n − 1 steps.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/debruijn-cycles-two-short/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/debruijn-cycles-two-short/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/debruijn-cycles-two-short/verify">code</a> · Determinant algebra in Lean; BEST and matrix-tree cited</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/polygon-cells-are-small"><img src="assets/polygon-cells-are-small.svg" width="100%" alt="The cells of a regular polygon are small"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/polygon-cells-are-small">The cells of a regular polygon are small</a></b><br>
Draw every diagonal of a regular n-gon with side 1: every cell has area at most C/n, except the odd central cell (area → π/16); the side triangles are usually not the largest.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/polygon-cells-are-small/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/polygon-cells-are-small/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/polygon-cells-are-small/verify">code</a> · Partial answer; arithmetic core in Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/strange-operator-twist"><img src="assets/strange-operator-twist.svg" width="100%" alt="Bogner's strange operator carries a √2 twist"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/strange-operator-twist">Bogner's strange operator carries a √2 twist</a></b><br>
A Calabi-Yau operator with integral period and mirror map but fractional instanton numbers: read through a multicover formula twisted by √2, they become integers, as the cusp predicts; proved at each p ≥ 5 given a Frobenius structure.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/strange-operator-twist/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/strange-operator-twist/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/strange-operator-twist/verify">code</a> · Conditional theorem; elementary algebra in Lean</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/incomplete-open-solids"><img src="assets/incomplete-open-solids.svg" width="100%" alt="Incomplete open solids by hand"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/incomplete-open-solids">Incomplete open solids by hand</a></b><br>
LeWitt's 122 incomplete open cubes counted with pencil and paper, and the same for the tetrahedron (6) and the octahedron (185): Burnside for many edges, spanning trees after deleting unused vertices for few.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/incomplete-open-solids/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/incomplete-open-solids/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/incomplete-open-solids/verify">code</a> · Finite counts in Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/four-acute-faces"><img src="assets/four-acute-faces.svg" width="100%" alt="Four acute faces"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/four-acute-faces">Four acute faces</a></b><br>
Four random points on a sphere span a tetrahedron with four acute faces with probability exactly 1/12: flipping signs gives eight tetrahedra, and on average 2/3 of them succeed.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/four-acute-faces/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/four-acute-faces/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/four-acute-faces/verify">code</a> · In Lean, including the probability</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/every-other-residue"><img src="assets/every-other-residue.svg" width="100%" alt="Every other residue"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/every-other-residue">Every other residue</a></b><br>
Two sets that each hit every residue mod 2^k once can be matched inside Z/2^(k+1) so that the sums are exactly the even or exactly the odd residues; a case of Snevily's even-order conjecture.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/every-other-residue/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/every-other-residue/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/every-other-residue/verify">code</a> · In Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/equal-perimeter-rectangles"><img src="assets/equal-perimeter.svg" width="100%" alt="Equal perimeters, no two alike"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/equal-perimeter-rectangles">Equal perimeters, no two alike</a></b><br>
A square splits into nine rectangles of equal perimeter, no two congruent; nine is the fewest, with exactly five solutions.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/equal-perimeter-rectangles/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/equal-perimeter-rectangles/verify">code</a> · Exhaustive search, two independent programs</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/squared-rectangle-697x611"><img src="assets/squaring.svg" width="100%" alt="697 × 611 in fourteen squares"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/squared-rectangle-697x611">697 × 611 in fourteen squares</a></b><br>
The rectangle needs exactly fourteen squares, not seventeen, so it is not a counterexample to the minimal squaring conjecture.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/squared-rectangle-697x611/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/squared-rectangle-697x611/verify">code</a> · Complete enumeration, checked against OEIS</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems"><img src="assets/bishops.svg" width="100%" alt="Three armies of bishops"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems">Three armies of bishops</a></b><br>
Three armies of five bishops fit on a 5 × 5 board and three of eight on 6 × 6, and no more: Friedman's two values.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/verify">code</a> · Exhaustive count of diagonal labellings</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems"><img src="assets/capture.svg" width="100%" alt="Chess capture patterns"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems">Chess capture patterns</a></b><br>
Friedman's capture digraphs q, r and s are not made by any chess position, on any board.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/verify">code</a> · Two independent solvers</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems"><img src="assets/kings.svg" width="100%" alt="Kings that touch in a cycle"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems">Kings that touch in a cycle</a></b><br>
Kings with touch counts (1,3,6), (1,6,3) or (2,3,4) admit no finite arrangement: Friedman's unsolved problem 24.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/verify">code</a> · DRUP certificates, independent Z3 check</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems"><img src="assets/heptomino.svg" width="100%" alt="A heptomino that never balances"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems">A heptomino that never balances</a></b><br>
This heptomino never fills a square with equal row and column counts, in any size: one shape of Friedman's problem 15.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/verify">code</a> · Proof by hand, exact checker</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems"><img src="assets/tournament.svg" width="100%" alt="A tournament schedule that beats the table"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems">A tournament schedule that beats the table</a></b><br>
Friedman's optimal tournaments: exact best schedules over all adaptive plans, two of them better than the published values.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/verify">code</a> · Exact recursion, two programs</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems"><img src="assets/prime-signature.svg" width="100%" alt="A misfiled prime signature"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems">A misfiled prime signature</a></b><br>
In Friedman's prime-signature table, 1022303⁴ belongs in cell (4, 411), where it is the smallest; cell (4, 41) is empty.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/verify">code</a> · Proof by hand, computer search</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/powers-of-four-representations"><img src="assets/powers-of-four.svg" width="100%" alt="Deleting the powers of four"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/powers-of-four-representations">Deleting the powers of four</a></b><br>
Remove 16, 64, 256, … and the ordered ways to write n as a sum of three survivors still rise at every n: Sándor and Yang's Remark 1.3.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/powers-of-four-representations/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/powers-of-four-representations/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/powers-of-four-representations/verify">code</a> · Proposition 1 in Lean; Problem 1.4 facts by hand</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/tangent-circles-incentre"><img src="assets/tangent-circles.svg" width="100%" alt="Three circles and a fair coin"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/tangent-circles-incentre">Three circles and a fair coin</a></b><br>
A triangle through random points on three touching circles contains the incentre with probability exactly 1/2, for all radii.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/tangent-circles-incentre/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/tangent-circles-incentre/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/tangent-circles-incentre/verify">code</a> · Partly in Lean; geometry by hand</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/zero-sum-selection-game"><img src="assets/zero-sum.svg" width="100%" alt="A zero-sum selection game"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/zero-sum-selection-game">A zero-sum selection game</a></b><br>
Lev's question: the winning matrices form a union of subspaces of dimension n(n+1)/2 − 1, and recognising them is Π₂ᵖ-complete.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/zero-sum-selection-game/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/zero-sum-selection-game/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/zero-sum-selection-game/verify">code</a> · Partly in Lean; reduction by hand</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/inverse-pairs-five"><img src="assets/inverse-pairs.svg" width="100%" alt="Five from inverse pairs"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/inverse-pairs-five">Five from inverse pairs</a></b><br>
Summing 1/√(a·ā) over a and its inverse mod p gives 5 + O(p^(−1/8+ε)): the inverse pairs behave like all pairs, and those sum to (∑ 1/√a)²/p → 4.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/inverse-pairs-five/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/inverse-pairs-five/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/inverse-pairs-five/verify">code</a> · In Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/easiest-dice"><img src="assets/easiest-dice.svg" width="100%" alt="The easiest dice to tell apart"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/easiest-dice">The easiest dice to tell apart</a></b><br>
Among loaded dice whose faces are capped at probability r, a staircase against its own reversal is the easiest pair to tell apart, for any number of faces and rolls; this answers an open Math.SE question with its equality cases.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/easiest-dice/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/easiest-dice/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/easiest-dice/verify">code</a> · In Lean; equality cases for two rolls partly open</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/tanh-product-integral"><img src="assets/tanh-product.svg" width="100%" alt="An integral of hyperbolic tangents"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/tanh-product-integral">An integral of hyperbolic tangents</a></b><br>
The integral of tanh(x)tanh(2x)⋯tanh(nx)/x² reduces, for odd n, to logarithms and L′(−1) values with explicit coefficients; a cotangent symmetry explains which conductors appear, answering an open Math.SE question.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/tanh-product-integral/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/tanh-product-integral/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/tanh-product-integral/verify">code</a> · Residue steps in Lean; analytic steps cited</sub></p>
</td>
<td width="50%"></td>
</tr>
</table>

### Partial progress

Part of the question answered; the rest is still open.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/chern-one-sided"><img src="assets/chern-one-sided.svg" width="100%" alt="Closed affine manifolds whose geodesics run forever in one direction"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/chern-one-sided">Closed affine manifolds whose geodesics run forever in one direction</a></b><br>
Chern conjectured in 1955 that every closed affine manifold has Euler characteristic zero. Kostant and Sullivan proved it for complete manifolds and Klingler for special affine ones; the general case is open. On a Hopf manifold a geodesic aimed at the missing origin stops, but run backwards it goes on forever. Call a closed affine manifold one-sided if every geodesic runs forever in at least one direction. If such a manifold is not complete, its developing map misses a nonempty convex set preserved by the holonomy, and every closed one-sided affine manifold of positive dimension has Euler characteristic zero. So a counterexample to Chern's conjecture must have a geodesic that stops in both directions.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/chern-one-sided/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/chern-one-sided/verify">code</a> · Proofs by hand, checked line by line by two models, a referee review and a fix check; no Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/cubic-cayley-two-three"><img src="assets/cubic-cayley-two-three.svg" width="100%" alt="Hamilton cycles in Cayley graphs of (2,3)-generated groups"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/cubic-cayley-two-three">Hamilton cycles in Cayley graphs of (2,3)-generated groups</a></b><br>
Take a finite group generated by an involution a and an element b of order three, and join each element g to ga, gb and gb⁻¹. Lovász's 1969 question, in its Cayley form, asks whether every such graph has a cycle through all vertices; this cubic case has been called a hard family. Contracting the triangles g⟨b⟩ leaves a cubic graph on which the group acts regularly on arcs. For five infinite classes of groups, among them nonsolvable ones and ones with no quotient of order six, a Hamilton cycle is built in that graph from lifted cycles joined by local switches. The general question is open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/cubic-cayley-two-three/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/cubic-cayley-two-three/verify">code</a> · Computer-assisted: certificates checked by two independent programs, planted errors rejected; no Lean</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/euler-square-plus-twice-prime"><img src="assets/euler-square-plus-twice-prime.svg" width="100%" alt="Almost every 8n+3 is a square plus twice a prime"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/euler-square-plus-twice-prime">Almost every 8n+3 is a square plus twice a prime</a></b><br>
In 1747 Euler told Goldbach that every number three more than a multiple of eight seemed to be a square plus twice a prime: 11 = 1 + 2·5, 19 = 9 + 2·5, 27 = 1 + 2·13. Nobody has proved it. Up to X, at most about √X such numbers can fail, using the December 2026 proof of the generalised Riemann hypothesis, and at most X^(4/5) without it. Every such number from 11 on is a square plus twice a product of at most four primes, by a sieve with certified computation and a Lean-checked deduction. The only failure found up to 10^11 is 3.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/euler-square-plus-twice-prime/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/euler-square-plus-twice-prime/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/euler-square-plus-twice-prime/verify">code</a> · Proofs by hand, independently checked; the four-factor theorem by certified computation, its deduction in Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/two-almost-primes-every-n"><img src="assets/two-almost-primes-every-n.svg" width="100%" alt="Every number is a sum of two numbers with few prime factors"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/two-almost-primes-every-n">Every number is a sum of two numbers with few prime factors</a></b><br>
Write a number N as x + y and count the prime factors of the product xy with multiplicity: 20 = 7 + 13 gives 91 = 7·13, two factors. How few can always be reached, for every N? The best bound valid for all N was 32, until an AI-generated paper posted by Mike Lawler on 1 January 2027 reached four for even N and five for odd N. It is four: for even N without any unproved hypothesis, and for odd N by writing N = p + 2m with p prime and m a product of at most two primes, proved for every odd N other than 3, 5, 7, 9 and 15 using the December 2026 proof of the generalised Riemann hypothesis for Dirichlet L-functions and a computation to 8·10¹². Without that hypothesis the same holds for odd N above e^18106, an explicit form of a 2019 theorem of Huixi Li. For odd N, three would be a problem of Lemoine type, still open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/two-almost-primes-every-n/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/two-almost-primes-every-n/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/two-almost-primes-every-n/verify">code</a> · Proofs by hand, checked by a second model; sieves certified in integer arithmetic and reimplemented; the four/five deduction in Lean</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/symmetric-digraph-arc-colourings"><img src="assets/symmetric-digraph-arc-colourings.svg" width="100%" alt="Arc colourings that need as many colours as edge colourings"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/symmetric-digraph-arc-colourings">Arc colourings that need as many colours as edge colourings</a></b><br>
Colour both arcs of every edge of a graph so that the arcs leaving a vertex differ and no two-step path u → v → w keeps one colour. Kalinowski, Pilśniak and Prorok conjectured in 2023 that this always needs as many colours as a proper colouring of the edges. It does for every graph of maximum degree at most six, and whenever at most six colours fall on edges whose two arcs differ. Those edges group into blocks around each vertex; a Vizing fan argument shows that a smallest obstruction among the blocks is too sparse to exist with six colours. The conjecture is open from degree seven.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/symmetric-digraph-arc-colourings/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/symmetric-digraph-arc-colourings/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/symmetric-digraph-arc-colourings/verify">code</a> · Proofs by hand; the reductions and the lift in Lean; small graphs by two independent searches</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/moscow-cats-five-to-eight"><img src="assets/moscow-cats-five-to-eight.svg" width="100%" alt="Splitting the powers of q into five to eight equal parts"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/moscow-cats-five-to-eight">Splitting the powers of q into five to eight equal parts</a></b><br>
Can the numbers 1, q, q², …, qⁿ, for a real q between 0 and 1, be split into k groups with equal sums? A. Kushnir's olympiad problem and its solution in Kvant settle two to four groups, and Kvant called five or more open in 2025. Five to eight groups are possible: for five, take n = 779 and q = 0.8127…, a root of 1 − x³ − x⁵ − x⁷ + x¹⁰. The polynomials are known ones of small Mahler measure, one of them Lehmer's; the partitions are new. For nine or more groups q would need algebraic degree at least 15, the word must be longer than about k log k / log log k, and a minimal polynomial with boundedly many terms allows only finitely many k. Nine is still open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/moscow-cats-five-to-eight/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/moscow-cats-five-to-eight/verify">code</a> · Computer-assisted: the certificates and the degree-14 enumeration checked by independent code; the length and sparsity theorems by hand; no Lean</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/half-append-runs"><img src="assets/half-append-runs.svg" width="100%" alt="How late can seven ones in a row first appear?"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/half-append-runs">How late can seven ones in a row first appear?</a></b><br>
Start with 001 and keep appending the second half of the word: 00101, 00101101, and so on. Runs of one to six ones appear, the sixth at a position with 520 digits, and it has been open since 2014 whether runs of every length occur. A run of seven, if there is one, starts after position (3/2) to the power 2³⁰ + 2946, a number with more than 189 million digits; the earlier bound was 10⁴⁰⁶⁷⁷. The proof reduces runs to greedy expansions in the appended lengths and checks a billion steps of the orbit of 1 under x ↦ {3x/2} exactly. It is a lower bound only.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/half-append-runs/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/half-append-runs/verify">code</a> · An exact orbit certificate run by both models with the same checksum; the potential argument by hand and by exact rational checks; no Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/metric-graph-cop-numbers"><img src="assets/metric-graph-cop-numbers.svg" width="100%" alt="When catching the robber costs no extra cop"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/metric-graph-cop-numbers">When catching the robber costs no extra cop</a></b><br>
On a graph whose edges are real segments, cops can close in on a robber or actually land on him. Mohar asked in 2022 whether landing ever needs more cops, and how many cops a weighted complete graph can need. It never needs more when the lengths are commensurable or the graph has treewidth at most three. Three cops always suffice on at most eight vertices, and a weighting of K7 with lengths 100, 101 and 102 needs three, even to close in.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/metric-graph-cop-numbers/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/metric-graph-cop-numbers/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/metric-graph-cop-numbers/verify">code</a> · Lean 4 for the finite combinatorics and the inequalities; the continuous game is proved in the paper</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/thin-annuli-covering"><img src="assets/thin-annuli-covering.svg" width="100%" alt="Covering the plane by thin annuli"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/thin-annuli-covering">Covering the plane by thin annuli</a></b><br>
Cover the plane with copies of a very thin ring, all of the same size. How many times is a typical point covered? A 2021 construction on Mathematics Stack Exchange needs about 1.99542 in the limit of zero width, and its author asked whether that is best possible. It is not: moving the columns of rings slightly apart and filling the gaps with short vertical rows gives 46π/(44 + √483 + √43) ≈ 1.99233. In the other direction, every covering by thin enough rings needs at least 1.01. The exact limit stays open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/thin-annuli-covering/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/thin-annuli-covering/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/thin-annuli-covering/verify">code</a> · Construction in Lean 4; the lower bound is proved on paper</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/five-cell-animals"><img src="assets/five-cell-animals.svg" width="100%" alt="Most five-celled animals tile the plane"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/five-cell-animals">Most five-celled animals tile the plane</a></b><br>
Pick any five cells of the square grid, as far apart as you like. Can copies of that pattern, moved and turned, cover the whole grid without overlap? Klarner asked this in 1972 and Coppersmith proved it for four cells. For five cells, at least 98.36% of patterns tile, in the limit of large boxes. Copies that only slide give about 21%; the rest comes from turning some of them, with a parity rule that says which. No finite list of repeating patterns can settle every case, and whether every pattern of five cells tiles stays open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/five-cell-animals/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/five-cell-animals/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/five-cell-animals/verify">code</a> · Tiling rules in Lean 4; the counting is proved on paper and compared with random samples</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/cube-unfoldings-almost-all"><img src="assets/cube-unfoldings-almost-all.svg" width="100%" alt="Almost every unfolding of the high-dimensional cube tiles space"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/cube-unfoldings-almost-all">Almost every unfolding of the high-dimensional cube tiles space</a></b><br>
Cut the boundary of the d-dimensional cube along ridges and unfold it: the ordinary cube has 11 such nets, and each tiles the plane. O'Rourke asked in 2021 whether every unfolding tiles, for every d. As d grows, the proportion of unfoldings that do, together with their point reflections, tends to one. The proof numbers the cells so that each pair of opposite numbers is hit exactly once. Whether every unfolding tiles stays open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/cube-unfoldings-almost-all/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/cube-unfoldings-almost-all/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/cube-unfoldings-almost-all/verify">code</a> · Theorems in Lean, shapes counted up to cube symmetry</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/saari-all-but-one-collinear"><img src="assets/saari-all-but-one-collinear.svg" width="100%" alt="Saari's conjecture when all bodies but one stay on a moving line"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/saari-all-but-one-collinear">Saari's conjecture when all bodies but one stay on a moving line</a></b><br>
Saari conjectured in 1970 that bodies moving under gravity with constant moment of inertia turn as a rigid body. This holds for five or more bodies in the plane, with any masses, when all but one of them stay on a common line that may move freely. The last body must then lie on the line too. If it meets the line at some time, imaginary time gives the proof, which is formalised in Lean; if it never does, the proof is by hand. The general conjecture stays open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/saari-all-but-one-collinear/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/saari-all-but-one-collinear/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/saari-all-but-one-collinear/verify">code</a> · One case in Lean, the rest by hand</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/six-body-finiteness"><img src="assets/six-body-finiteness.svg" width="100%" alt="Finitely many central configurations for six bodies with comparable masses"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/six-body-finiteness">Finitely many central configurations for six bodies with comparable masses</a></b><br>
In a central configuration each body is pulled to the centre of mass with a force proportional to its distance. Smale's sixth problem asks whether given masses always have only finitely many such shapes, up to similarity. Six bodies do when the largest mass is at most four times the smallest, more generally when 1/√a + 1/√b ≥ 1/√c for the two largest masses a, b and the smallest c, and when five masses are equal, a case Dr.Jo had proved earlier with computer assistance. The proofs here are by hand. One day later Tomar posted a Lean proof for all six-body masses.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/six-body-finiteness/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/six-body-finiteness/verify">code</a> · Proof by hand, not formalised</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/genus-unimodality"><img src="assets/genus-unimodality.svg" width="100%" alt="Unimodal genus distributions for products of cubic outerplanar graphs and for planar graphs of bounded degree"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/genus-unimodality">Unimodal genus distributions for products of cubic outerplanar graphs and for planar graphs of bounded degree</a></b><br>
Count the rotation systems of a graph by the genus of the surface they embed it in. Gross, Robbins and Tucker conjectured the counts are log-concave; Mohar disproved that and conjectured they are always unimodal. For cubic outerplanar graphs Chen and Yang reduced the question to the matching number of a random edge subset of a tree, where log-concavity fails. Unimodality holds for every finite product of the tree polynomials of diameter at most four, through a coefficient test whose products are always unimodal; for every forest with expected matching deficit at most 1/2 or above an absolute constant, so for all but an exponentially small proportion of 2-connected cubic outerplanar multigraphs; and for large simple planar graphs of bounded degree, 2-connected and 3-edge-connected, with small cuts, including bounded treewidth. The general conjecture stays open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/genus-unimodality/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/genus-unimodality/verify">code</a> · Proofs on paper, refereed by a second model with a fix check; Proposition 11 by two exact certificates sharing no code; the product lemma, branch formula and rank formula checked by separate programs; 11 planted errors rejected; no Lean</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/random-stable-polynomials"><img src="assets/random-stable-polynomials.svg" width="100%" alt="The probability that a Gaussian random polynomial is Hurwitz or Schur stable"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/random-stable-polynomials">The probability that a Gaussian random polynomial is Hurwitz or Schur stable</a></b><br>
Give a polynomial of degree n independent standard normal coefficients. Gasull asked (Problem 21, 2021) how fast the probability p_n that all its roots lie in the left half-plane, and the probability q_n that they lie in the unit disc, tend to zero, and whether both strictly decrease. For the half-plane, monotonicity is settled: p_n &lt; √(n/2^(n−1)) p_(n−1), so p_n strictly decreases, and p_n ~ C·2^(−n(n+1)/2)(πn)^(n/4); the full asymptotic expansion Gasull asked for is not given. For the disc, q_n = ρ^(n+o(n)) with 1/2 ≤ ρ ≤ 0.6586, q_1 &gt; … &gt; q_21 by a certified computation, and q_n decreases on a set of degrees of lower density greater than 7/12; strict decrease for every n stays open. The tool is the Schur–Cohn recursion carried over to the half-plane.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/random-stable-polynomials/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/random-stable-polynomials/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/random-stable-polynomials/verify">code</a> · Proofs on paper, refereed by a second model with a fix check; in Lean 4: the two stability recursions, the Schur–Cohn determinant, the rate constants and the density argument of the adjacent-ratio theorem (20 mutants rejected); q_1 to q_8 by a certified computation and q_1 &gt; … &gt; q_21 by integer and rational certificates, each with an independent recheck sharing no code; 9 + 4 planted errors in the programs rejected</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/n-times-sigma"><img src="assets/n-times-sigma.svg" width="100%" alt="Primitive solutions of m σ(m) = n σ(n): counting and small supports"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/n-times-sigma">Primitive solutions of m σ(m) = n σ(n): counting and small supports</a></b><br>
12 σ(12) = 14 σ(14) = 336. Multiplying both entries by a coprime number gives more solutions, so Moser asked (Guy, Unsolved Problems in Number Theory, B11) whether there are infinitely many primitive ones, and Guy asked whether m/n is bounded. Both stay open. There are at most N^(4/17+o(1)) primitive solutions up to N, against Pollack and Pomerance's N^(1/2+o(1)) for friendly pairs, and the number of solutions with first entry at most X is κX + O(X^(4/17+ε)), the asymptotic Guy credits to Erdős, whose 1959 paper treats a different equation. Infinitely many primitive solutions exist exactly when the mean square of the error tends to infinity. No solution lives on two primes, and one family of three-prime shapes allows only the conditional Mersenne pairs.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/n-times-sigma/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/n-times-sigma/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/n-times-sigma/verify">code</a> · Counting theorems on paper, refereed by a second model with a fix check; in Lean 4: most of the small-support results (47 mutants rejected); computations to 1.5 million and a record pair of ratio 2.3623 by two programs with no shared code; 10 planted errors in the programs rejected</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/saw-three-crossing-seams"><img src="assets/saw-three-crossing-seams.svg" width="100%" alt="A lower bound for the square-lattice connective constant"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/saw-three-crossing-seams">A lower bound for the square-lattice connective constant</a></b><br>
Let cₙ count the n-step self-avoiding walks on the square lattice; their growth rate μ = lim cₙ^(1/n) is known only numerically, about 2.638159. The best refereed lower bound was 2.625622 (Jensen 2004). Now μ &gt; 2^64/7006564951765643774 &gt; 2.63278. Kesten's irreducible-bridge renewal is pushed past the widths that can be counted directly: a long bridge is cut at a uniquely chosen chain of seams, cuts crossed by exactly three edges, and the seam-to-seam weights form a positive operator on 2304 states. One positive integer vector then certifies the bound, with no spectral assumption. The bound is recorded in Tao's list of optimization constants (38a).<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/saw-three-crossing-seams/proof.md">proof</a> · <a href="https://github.com/jvvk/mathematics/tree/main/saw-three-crossing-seams/lean">Lean</a> · Lean 4: every step, conditional only on the raw interval outputs of the two strip programs; certificate reproduced by an independent uncached replay, an independent recomputation and a third-party replay; 10 planted errors in Lean rejected</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/self-packing-digraphs"><img src="assets/self-packing.svg" width="100%" alt="Every digraph of large order n with at most 2n−4 arcs packs with itself"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/self-packing-digraphs">Every digraph of large order n with at most 2n−4 arcs packs with itself</a></b><br>
A digraph packs with itself if some permutation of its vertices carries no arc onto an arc. Żak conjectured, crediting Benhocine and Wojda, that at most 2n−4 arcs always suffice, and the question was asked on MathOverflow in 2017; for every n ≥ 4 an example with 2n−3 arcs does not pack. This holds for every n ≥ 2^(20·10^2100), and an exhaustive computation confirms it for 4 ≤ n ≤ 9. A uniformly random permutation fails only at high-degree vertices: send each hub to a carefully chosen low-degree vertex, place the few vertices this constrains, and finish with the lopsided local lemma for random bijections. The hard digraphs are near-stars, where one vertex sees almost every other in one direction, and there the budget of 2n−4 arcs is counted exactly. The orders 10 ≤ n < 2^(20·10^2100) stay open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/self-packing-digraphs/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/self-packing-digraphs/verify">code</a> · Theorem 1 on paper, checked by hand and by two referee reviews; census for n ≤ 9 by two programs with no shared code; 16 planted errors rejected</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/rational-shears"><img src="assets/rational-shears.svg" width="100%" alt="Rational shears that do not generate free semigroups"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/rational-shears">Rational shears that do not generate free semigroups</a></b><br>
Take the shears A = [[1, λ], [0, 1]] and B = [[1, 0], [λ, 1]]. Guyot asked whether some rational λ strictly between −1 and 1, other than 0, makes the semigroup they generate free, and Brenner and Charnow asked in 1978 about λ = 3/n. It is not free at 3/q for every q > 3 prime to 3, and, with checked certificates, not free whenever the numerator of λ is at most 8. A word whose product equals that of its reversal gives a relation; with four runs this is one equation in four exponents, and for λ = p/q a divisor d > 1 of q² − 1 with d ≡ 1 modulo p² solves it, which covers almost every denominator. Short relations do not always exist: at (q − 1)/q with q ≥ 7 prime, no two distinct words of at most four runs are equal. Guyot's question stays open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/rational-shears/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/rational-shears/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/rational-shears/verify">code</a> · Lean 4 for Theorems A and D and the divisor criteria, standard axioms, 18 planted errors rejected; certificates for numerators up to 8 checked by two independent programs; the density theorem on paper; refereed by a second model</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/cubic-domatic-girth-336"><img src="assets/domatic336.svg" width="100%" alt="Cubic bipartite graphs of girth at least 336 split into three dominating sets"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/cubic-domatic-girth-336">Cubic bipartite graphs of girth at least 336 split into three dominating sets</a></b><br>
Kostochka asked whether every cubic bipartite graph splits into three dominating sets, and Henning posed it as a conjecture. It holds at girth at least 336, and for every cubic graph with a perfect matching at girth at least 337. Remove the matching, colour each cycle periodically from a random phase per slot, and recolour one of two random candidate windows per slot from the matching partners; the unchosen window offers its colours to other slots. The chance that a window cannot be completed is computed exactly by a dynamic programme, and the Lovász local lemma, with at most 29,242 dependencies per event, finishes.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/cubic-domatic-girth-336/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/cubic-domatic-girth-336/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/cubic-domatic-girth-336/verify">code</a> · Whole proof in Lean 4, including the exact computation checked by the kernel; 15 mutation tests; an independent exact recheck</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/genus-graph-arrangements"><img src="assets/genus-bundles.svg" width="100%" alt="A sharp genus bound for pairwise intersecting graph arrangements"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/genus-graph-arrangements">A sharp genus bound for pairwise intersecting graph arrangements</a></b><br>
Cover a graph with fixed rotations by connected pieces, any two of which meet. If the graph needs genus at least h, some 4h of the pieces already do, and 4h is sharp even for arcs crossing pairwise once. Colin de Verdière, Medina, Roldán-Pensado and Salazar proved 4g + 5 when one piece meets all the others; here no such piece is needed. The proof localizes alternating forms on the cycle space, and prescribed thrackle crossing data turn out to be realizable on the sphere exactly when every four edges are.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/genus-graph-arrangements/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/genus-graph-arrangements/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/genus-graph-arrangements/verify">code</a> · In Lean 4 in the finite rotation model (the sharp test and the single-crossing construction); the topological reading is on paper; 7 mutation tests</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/fokkink-rendezvous-k4"><img src="assets/rendezvous-k4.svg" width="100%" alt="Tighter bounds for symmetric rendezvous on four locations"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/fokkink-rendezvous-k4">Tighter bounds for symmetric rendezvous on four locations</a></b><br>
Two players each visit one of four places a day by the same random rule, with no common names for the places; M4 is the least expected meeting day, open since Anderson and Weber. Du proved 3.520020 ≤ M4 < 3.562128. Now 3.5211299 ≤ M4 < 3.5569284: a failed round of waiting or touring tells both players they chose alike, so they can switch rules together, and a refined certificate lifts the lower end. Any certificate of Du's form on his tree stops at 3.5543206.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/fokkink-rendezvous-k4/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/fokkink-rendezvous-k4/verify">code</a> · Every bound checked twice in exact arithmetic by programs sharing no code; 8 mutation tests</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/box-search-quadratic-support"><img src="assets/box-search.svg" width="100%" alt="Optimal Searcher strategies of quadratic support for two hidden objects among boxes with two search times"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/box-search-quadratic-support">Optimal Searcher strategies of quadratic support for two hidden objects among boxes with two search times</a></b><br>
In Lidbetter's box search game a Hider puts two objects in n boxes and the Searcher pays the time until both are found. Lidbetter's optimal Searcher mixes C(n, 2)(n − 2)! orders, and he asked for one using only O(n²). With two search times, each on m boxes: when m is a prime power, one random affine map labels both classes and a weighted mix of two couplings is optimal with at most 6m(m − 1) orders; when 2m + 1 is prime, folded multiplier maps give at most n², via a footrule identity of Wang, Xiao and Xu; explicit mixes also cover m = 10 and 12.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/box-search-quadratic-support/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/box-search-quadratic-support/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/box-search-quadratic-support/verify">code</a> · Both theorems in Lean 4, from the definition of the game; 20 mutation tests; an independent exact checker sharing no code</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/ruckle-accumulation-games"><img src="assets/ruckle.svg" width="100%" alt="Ruckle's accumulation game conjecture holds when n − k ≤ 6"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/ruckle-accumulation-games">Ruckle's accumulation game conjecture holds when n − k ≤ 6</a></b><br>
A hider spreads material over n locations and a searcher removes r of them; the hider wins if the k = n − r left hold at least one unit. Kikuta and Ruckle conjectured in 2002 that some uniform spread is always optimal, and Leong, Dimakis and Ho conjectured the same for symmetric storage allocations. It holds whenever at most six locations are removed: the Manickam–Miklós–Singhi inequality covers large n, and every step of the finite band below is closed by a classical argument or a branch-and-bound certificate.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/ruckle-accumulation-games/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/ruckle-accumulation-games/verify">code</a> · Computer-assisted, no Lean: 74 certificates, each accepted in exact arithmetic by two checkers sharing no code; 36 corrupted certificates rejected</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/sun-5k-irreducibility"><img src="assets/sun-5k-irreducibility.svg" width="100%" alt="Sun's conjecture for (5k)!/k!⁵: irreducible up to one million, no factor of degree at most 17"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/sun-5k-irreducibility">Sun's conjecture for (5k)!/k!⁵: irreducible up to one million, no factor of degree at most 17</a></b><br>
In 2013 Zhi-Wei Sun conjectured that the partial sums of Σ (mk)!/k!^m xᵏ are irreducible over Q for every m ≥ 2; Wei proved m = 2 in 2026. For m = 5 three partial results hold. P_N is irreducible for every N ≤ 10⁶, and for every N it has no factor of degree at most 17: modulo a prime p, Lucas's theorem makes P_N a product of powers of two fixed polynomials, every root lies just outside |x| = 1/3125, which bounds the leading coefficient of a factor, and the primes at which a degree fails must all divide it. The 5-adic and 2-adic Newton polygons follow the digits of N, so the degree of any factor obeys digit rules, and P_N is irreducible for N = 2^r, 5^r and 2·5^r. A split into two factors of degree at least 18 remains open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/sun-5k-irreducibility/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/sun-5k-irreducibility/verify">code</a> · No Lean; computer-assisted with exact integer arithmetic: degrees 1 to 17 by two programs sharing no code, N ≤ 140,236 rechecked independently, 140,237 ≤ N ≤ 10⁶ by one program; refereed by a second model</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/casas-alvero-degree-twenty"><img src="assets/casas-alvero-degree-twenty.svg" width="100%" alt="Casas-Alvero in degree 20: every root has multiplicity at most 6"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/casas-alvero-degree-twenty">Casas-Alvero in degree 20: every root has multiplicity at most 6</a></b><br>
Casas-Alvero conjectured in 2001 that a complex polynomial of degree d sharing a root with each of its first d − 1 derivatives is a power of a linear polynomial. It is known for prime powers, twice prime powers and a few more degrees, and 20 is the smallest open one; Massri showed a root of a counterexample there has multiplicity at most 10. It has at most 6. Reductions at 2, 5, 17 and 19 leave a finite case analysis, computed twice by programs sharing no code and mutation-tested. Along the way: M ≤ d − GQ for every prime power Q exactly dividing d, with an explicit G, and M ≤ d/2 in the degrees 8pᵃ outside fourteen primes.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/casas-alvero-degree-twenty/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/casas-alvero-degree-twenty/verify">code</a> · No Lean; computer-assisted, 26 Checks each computed by two implementations sharing no code, 36 planted errors all rejected; refereed</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/tuza-independent-transversal"><img src="assets/tuza-independent-transversal.svg" width="100%" alt="Tuza's conjecture when an independent set meets every triangle"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/tuza-independent-transversal">Tuza's conjecture when an independent set meets every triangle</a></b><br>
Tuza conjectured that the edges meeting all triangles of a graph can be chosen at most twice as numerous as a largest family of edge-disjoint triangles. When an independent set S meets every triangle, the rest of the graph is triangle-free and packing and covering become a list edge-colouring problem, each vertex listing its neighbours in S. The conjecture holds when every vertex has at most four neighbours in S, so whenever |S| ≤ 4, with no condition on the triangle-free part; recolouring fans and a parity argument carry the proof. A topological criterion through matching complexes, a refinement that handles the 13-vertex cubic-residue circulant, and a peeling rule for neighbourhoods overlapping along a forest extend it.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/tuza-independent-transversal/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/tuza-independent-transversal/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/tuza-independent-transversal/verify">code</a> · Theorem 1.1 and Corollary 1.2 in Lean 4, no hypotheses (Theorems 1.4, 1.5 and 4.8 not formalised); independent programs for every stated finite fact</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/inscribed-rectangles-distorted-spirals"><img src="assets/inscribed-rect.svg" width="100%" alt="Inscribed rectangles at the quadratic variation threshold and on distorted spirals"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/inscribed-rectangles-distorted-spirals">Inscribed rectangles at the quadratic variation threshold and on distorted spirals</a></b><br>
Toeplitz asked in 1911 whether every Jordan curve contains the corners of a square, and the rectangle version asks the same for every shape. Asano and Ike answered it for Liouville regular curves. Curves whose disjoint pieces span convex hulls of bounded total area are Liouville regular, which covers finite 2-variation, the endpoint of Li and Pan's range of p below 2, and so are curves whose short arcs obey diam ≤ C d^α with α above 1/3. On spirals a direct argument works instead: the squared distances from any point to opposite corners of a rectangle have equal sums, so a sign change in the drops of the squared radius gives a rectangle, and a blow-up and rigidity argument extends this to bi-Lipschitz images of spirals that are not Liouville regular. Version 2 shows the exponent 1/3 is sharp through an integral test, extends the distortion result to every radius with r(t+1)/r(t) → 1, and handles arcs whose winding reverses. Square cases of several results appeared earlier in research notes, which the paper credits.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/inscribed-rectangles-distorted-spirals/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/inscribed-rectangles-distorted-spirals/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/inscribed-rectangles-distorted-spirals/verify">code</a> · Algebraic and elementary steps in Lean 4 (23 results, standard axioms, 17 mutants); the analysis by hand, every proof checked by two models; Python and Wolfram rechecks sharing no code</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/phyllotaxis-lattice"><img src="assets/phyllotaxis-lattice.svg" width="100%" alt="Fibonacci transitions from lattice fronts"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/phyllotaxis-lattice">Fibonacci transitions from lattice fronts</a></b><br>
Disks are stacked on a cylinder, each at the lowest place touching two others, with diameters shrinking at a rate h. From the regular (1,2) lattice front the first N parastichy transitions are monotone Fibonacci transitions once h < 10⁻⁸/F₍N+4₎: contact between shrinking disks is a fixed hyperbolic distance, and a system of edge labels is preserved exactly by every move. The guarantee is not uniform at the rates tested: certified computations show the stages overlap within 230, 700 and 1430 transitions at h = 2/25, 1/20 and 1/50, and at a fixed stage the spread divided by h has several limits as h → 0.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/phyllotaxis-lattice/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/phyllotaxis-lattice/verify">code</a> · No Lean; finite theorem by hand, breakdown certified in MPFR with an automated checker, every check mutation-tested; checked by two models</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/stembridge-two-row-tp2"><img src="assets/stembridge-tp2.svg" width="100%" alt="Two-row monomial immanants on TP₂ matrices"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/stembridge-two-row-tp2">Two-row monomial immanants on TP₂ matrices</a></b><br>
Stembridge asked in 1992 whether nonnegative 2 × 2 minors are enough to make a two-row monomial immanant nonnegative; the totally nonnegative case was known since Wolfgang. Yes for every two-row shape with at most eight boxes, by exact certificates of coefficientwise positivity in a multiplicative parametrisation (up to 5.6 million nodes), each accepted by two independent checkers; yes for every matrix of rank at most two; and the lowest nonzero layer of the parametrisation is always nonnegative. The general case was settled later: see Two-row monomial immanants are nonnegative on TP₂ matrices.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/stembridge-two-row-tp2/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/stembridge-two-row-tp2/verify">code</a> · No Lean; certificates checked by two independent checkers sharing no code with the search, mutation-tested</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/odd-approximations-of-pi"><img src="assets/odd-pi.svg" width="100%" alt="An inequality governed by the odd approximations of π"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/odd-approximations-of-pi">An inequality governed by the odd approximations of π</a></b><br>
MathOverflow 354383 asks whether |Σ xₖeⁱᵏ|² ≤ (2 + n/4) Σ xₖ² for non-negative weights. The best constant is finite exactly when Σ qᵣ₊₁/qᵣ³ converges over the odd continued-fraction denominators of 1/(2π), for every irrational rotation: even denominators such as 710 (from 355/113) do no harm, because the matching Fourier mode vanishes. For π the maximum over n ≤ 10³⁰⁵⁰ lies in [1.0466327, 1.0466384]; the constant 2 holds for all n under an explicit condition on the expansion beyond 3000 certified terms, and settling it either way needs approximation results at exponent 4.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/odd-approximations-of-pi/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/odd-approximations-of-pi/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/odd-approximations-of-pi/verify">code</a> · Reformulation, Fourier expansion, upper and lower bounds in Lean; 3000-term interval certificate with an independent recheck</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/fences-orbit-maximisers"><img src="assets/fences-orbits.svg" width="100%" alt="Fences do not maximise orbits of linear extensions"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/fences-orbit-maximisers">Fences do not maximise orbits of linear extensions</a></b><br>
A disjoint union of fences has the most orbits of linear extensions exactly for n ≤ 7, n = 9 and n = 13; Richard Stanley's question.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/fences-orbit-maximisers/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/fences-orbit-maximisers/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/fences-orbit-maximisers/verify">code</a> · Theorem 2 for n ≥ 181 in Lean, and n = 13 in Lean from its enumerations; the other cases by exact computation</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/colour-the-points"><img src="assets/seven-colours.svg" width="100%" alt="Colour the points, not the plane"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/colour-the-points">Colour the points, not the plane</a></b><br>
Points pairwise ≥ 1 apart contain N/7 pairwise more than √3 apart, but no tiling with seven colours proves it: every tiling scheme needs (1 + √3)² ≈ 7.46 colours, and nine half-open hexagon classes suffice.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/colour-the-points/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/colour-the-points/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/colour-the-points/verify">code</a> · Lemma, bound arithmetic and counterexample in Lean; eight open</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/coins-in-a-tray"><img src="assets/coins-in-a-tray.svg" width="100%" alt="Coins in a tray"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/coins-in-a-tray">Coins in a tray</a></b><br>
Coins of radii 1/2, …, 1/n cannot be held rigidly around the rim of a unit tray for any 5 ≤ n ≤ 1000, nor in a triangulated arrangement for 5 ≤ n ≤ 16; angle relations are decided exactly by prime-ideal valuations.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/coins-in-a-tray/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/coins-in-a-tray/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/coins-in-a-tray/verify">code</a> · Key lemmas in Lean; searches exact</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/latin-squares-small-rank"><img src="assets/latin-rank.svg" width="100%" alt="Latin squares of small rank"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/latin-squares-small-rank">Latin squares of small rank</a></b><br>
Every Latin square of order n has rank at least 1 + 3(n−1)/(n+1), so at least 4 from n = 5 on; the least ranks up to order 8 are 1, 2, 3, 3, 5, 4, 6, 4.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/latin-squares-small-rank/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/latin-squares-small-rank/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/latin-squares-small-rank/verify">code</a> · Bound and r(6), r(8) in Lean; r(5), r(7) by exact search</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/good-permutations-mersenne"><img src="assets/good-perm.svg" width="100%" alt="Permutations with no whole-number averages"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/good-permutations-mersenne">Permutations with no whole-number averages</a></b><br>
The asker's permutation has no block with a whole-number average exactly when n is prime, and n = 15 and 63 have no such permutation at all; that n must be 2ᵐ − 1 is Bîsceanu's theorem.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/good-permutations-mersenne/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/good-permutations-mersenne/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/good-permutations-mersenne/verify">code</a> · Theorems in Lean; n ≤ 63 by two searches</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/broken-stick-feynman"><img src="assets/broken-stick.svg" width="100%" alt="A broken stick and a Feynman diagram"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/broken-stick-feynman">A broken stick and a Feynman diagram</a></b><br>
The chance that six random pieces of a stick, in a fixed order, make a tetrahedron is a three-loop Feynman diagram. An exact series gives it as 0.0125749944…, not 1/79. The chance when the pieces may go in any order is still open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/broken-stick-feynman/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/broken-stick-feynman/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/broken-stick-feynman/verify">code</a> · Series proved by hand; algebra of the Feynman identity in Lean; no finite closed form</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/prime-squares-half-turns"><img src="assets/prime-squares.svg" width="100%" alt="Prime squares and half-turns"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/prime-squares-half-turns">Prime squares and half-turns</a></b><br>
A p × p square, p prime, cut into p congruent pieces that are only translated or half-turned must be cut into bars; with quarter-turns too, the question is open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/prime-squares-half-turns/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/prime-squares-half-turns/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/prime-squares-half-turns/verify">code</a> · Algebra in Lean; full question open</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/five-numbers-many-averages"><img src="assets/five-numbers.svg" width="100%" alt="Five numbers, many averages"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/five-numbers-many-averages">Five numbers, many averages</a></b><br>
Replacing two numbers by their average, the five integers (5N, 0, 4N, 3N±5, 3N±5) with N = 2ᵏ⁺¹ need exactly k + 3 moves to become equal, so five numbers have no bound on the shortest solution.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/five-numbers-many-averages/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/five-numbers-many-averages/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/five-numbers-many-averages/verify">code</a> · In Lean; which lists are solvable is open</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/why-the-sphere-beats-the-ball"><img src="assets/sphere-ball.svg" width="100%" alt="Why the sphere beats the ball"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/why-the-sphere-beats-the-ball">Why the sphere beats the ball</a></b><br>
Three points on concentric spheres form an acute triangle with probability at most 1/2, equal only when the two outer radii agree; so the uniform sphere beats every rotationally invariant law in space, while in the plane moving mass inwards helps.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/why-the-sphere-beats-the-ball/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/why-the-sphere-beats-the-ball/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/why-the-sphere-beats-the-ball/verify">code</a> · Formula and bound in Lean; the disc's gain unexplained</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/raising-the-apex"><img src="assets/raising-apex.svg" width="100%" alt="Raising the apex raises the Gaussian centroid"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/raising-the-apex">Raising the apex raises the Gaussian centroid</a></b><br>
Raise a triangle's apex along the perpendicular through a point of its base and the Gaussian centre of mass rises, in every dimension and wherever the Gaussian is centred; whether it always pins down the moving vertex is open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/raising-the-apex/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/raising-the-apex/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/raising-the-apex/verify">code</a> · Steps after Prékopa's theorem in Lean; oblique case open</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/unit-hexagon-diameter"><img src="assets/hexagon.svg" width="100%" alt="Six matchsticks in a square"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/unit-hexagon-diameter">Six matchsticks in a square</a></b><br>
No simple loop of six unit sticks fits in a unit square: the six-stick case of an open parity question.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/unit-hexagon-diameter/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/unit-hexagon-diameter/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/unit-hexagon-diameter/verify">code</a> · Partly in Lean</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/randomized-pascal-triangle"><img src="assets/pascal.svg" width="100%" alt="A randomized Pascal triangle"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/randomized-pascal-triangle">A randomized Pascal triangle</a></b><br>
The expected average blows up whenever p ≥ 0.232; whether it does for every p > 0 is open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/randomized-pascal-triangle/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/randomized-pascal-triangle/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/randomized-pascal-triangle/verify">code</a> · In Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/power-two-tree-labels"><img src="assets/power-two-tree.svg" width="100%" alt="Labelling binary trees by powers of two"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/power-two-tree-labels">Labelling binary trees by powers of two</a></b><br>
Every tree with at most 24 vertices can be labelled 0 to n − 1 with power-of-two steps; five constructions and an exact rule for universal label sets narrow any counterexample.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/power-two-tree-labels/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/power-two-tree-labels/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/power-two-tree-labels/verify">code</a> · Constructions and lemmas in Lean; searches by two programs</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/wandering-over-divisors"><img src="assets/divisor-walk.svg" width="100%" alt="Wandering over the divisors of 10ⁿ"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/wandering-over-divisors">Wandering over the divisors of 10ⁿ</a></b><br>
Players multiply by 2 or 5 or divide by 10, never repeating a divisor. The tournament's natural answer fails from 10⁶ on, and the second player beats whole families of openings on every board.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/wandering-over-divisors/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/wandering-over-divisors/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/wandering-over-divisors/verify">code</a> · Theorems in Lean; tables by two programs</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/every-taxicab-distance-once"><img src="assets/taxicab.svg" width="100%" alt="Eleven points, distances 1 to 55"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/every-taxicab-distance-once">Eleven points, distances 1 to 55</a></b><br>
Eleven lattice points whose 55 taxicab distances are exactly 1 to 55; with the parity count (n or n − 2 a square), placements exist for every allowed n ≤ 15.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/every-taxicab-distance-once/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/every-taxicab-distance-once/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/every-taxicab-distance-once/verify">code</a> · Parity count and n = 11 in Lean; n ≥ 16 open</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/cube-unfoldings-tile-space"><img src="assets/cube-unfoldings.svg" width="100%" alt="Unfolded cubes that tile space"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/cube-unfoldings-tile-space">Unfolded cubes that tile space</a></b><br>
Every one of the 502,110 unfoldings of the six-dimensional cube tiles five-space with its point reflection, extending Firet's five-cube result.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/cube-unfoldings-tile-space/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/cube-unfoldings-tile-space/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/cube-unfoldings-tile-space/verify">code</a> · Certificates, two checkers; lemmas in Lean</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/balanced-tree-agreement-subtrees"><img src="assets/balanced-mast.svg" width="100%" alt="How much two balanced trees must share"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/balanced-tree-agreement-subtrees">How much two balanced trees must share</a></b><br>
Two balanced trees on n leaves always agree on at least n^0.243 leaves, and some on only n^(5/11); Martin and Thatte conjectured n^(1/2).<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/balanced-tree-agreement-subtrees/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/balanced-tree-agreement-subtrees/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/balanced-tree-agreement-subtrees/verify">code</a> · Lean, except one certified inequality</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems"><img src="assets/slabs.svg" width="100%" alt="Cubes cut into slabs"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems">Cubes cut into slabs</a></b><br>
A cube made of one k-slab for each k ≤ n has side at most n(n+1)/2, and none exists for n = 4, 5, 6; Friedman conjectures infinitely many.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/math-magic-problems/verify">code</a> · Bound by hand, n = 4 to 6 by two searches</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/span-maximising-chains"><img src="assets/chains.svg" width="100%" alt="The chain that reaches farthest"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/span-maximising-chains">The chain that reaches farthest</a></b><br>
Every best chain has lengths rising then falling; exactly three orders occur for four segments, and the general count is open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/span-maximising-chains/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/span-maximising-chains/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/span-maximising-chains/verify">code</a> · Shape theorem in Lean</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/polyomino-rectangle-parity"><img src="assets/polyomino-parity.svg" width="100%" alt="Polyomino rectangles: no for 8, 10, 16; yes for 9, 11"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/polyomino-rectangle-parity">Polyomino rectangles: no for 8, 10, 16; yes for 9, 11</a></b><br>
One copy of every hole-free n-omino tiles no rectangle for n = 8, 10 or 16, because the pieces' checkerboard imbalances add up to 2 mod 4. For n = 9 and 11 it does, and every possible rectangle is found: short side at least 8, and at least 11. Sizes 12 to 15 stay open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/polyomino-rectangle-parity/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/polyomino-rectangle-parity/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/polyomino-rectangle-parity/verify">code</a> · Parity argument in Lean; tilings and counts checked twice</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/boomerangs-polya-orchard"><img src="assets/boomerangs.svg" width="100%" alt="Boomerangs in Pólya's orchard"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/boomerangs-polya-orchard">Boomerangs in Pólya's orchard</a></b><br>
With trees of radius r at the lattice points, a circular arc from the origin can see farther than any straight line: between 4/r − 10 and 28/r². The true order of growth is open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/boomerangs-polya-orchard/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/boomerangs-polya-orchard/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/boomerangs-polya-orchard/verify">code</a> · Bounds in Lean; arcs certified exactly</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/binary-word-polynomials"><img src="assets/binary-words.svg" width="100%" alt="Binary words with the same polynomial"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/binary-word-polynomials">Binary words with the same polynomial</a></b><br>
When do two binary words give tridiagonal matrices with the same characteristic polynomial? One block-reversal lemma, with complementation, explains 805 of the 822 coincidences up to length 22; 17 sporadic ones are left open.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/binary-word-polynomials/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/binary-word-polynomials/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/binary-word-polynomials/verify">code</a> · Lemma and families in Lean; census by computation</sub></p>
</td>
<td width="50%"></td>
</tr>
</table>

### New proofs of known results

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/delannoy-double-swaps"><img src="assets/delannoy-double-swaps.svg" width="100%" alt="Which arrangements of a circle can double exchanges reach?"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/delannoy-double-swaps">Which arrangements of a circle can double exchanges reach?</a></b><br>
In 1898 Delannoy asked whether the numbers 1 to m round a circle can be brought into every arrangement of the same parity by moves that swap two neighbours and, at the same time, the two numbers p places to their right. He believed always. It is true except when p is half of m, where antipodal pairs stay together, and for m = 6 with p = 2 or 4, where only 60 arrangements are reachable. The group theory follows from Huffman's 1980 classification; the note gives a short direct proof, its algebraic core checked in Lean.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/delannoy-double-swaps/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/delannoy-double-swaps/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/delannoy-double-swaps/verify">code</a> · The algebraic core in Lean 4; group orders for 361 cases by two programs sharing no code</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/pairwise-averaging-classification"><img src="assets/pairwise-averaging.svg" width="100%" alt="Which lists can be made equal by pairwise averages"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/pairwise-averaging-classification">Which lists can be made equal by pairwise averages</a></b><br>
Replace two numbers in a list by two copies of their average, again and again. Which lists of rationals end up all equal? Asked on MathOverflow in 2022; Coviello Gonzalez and Chrobak had answered it in 2020, for mixing droplets on a microfluidic chip. Shift the list so its first entry is 0 and scale it to coprime integers: it can be done exactly when the odd part of the length divides the sum, except for three numbers, which must be in arithmetic progression. A new proof: for seven or more numbers it turns averages into subtractions and runs a Euclidean algorithm.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/pairwise-averaging-classification/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/pairwise-averaging-classification/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/pairwise-averaging-classification/verify">code</a> · The theorem is Coviello Gonzalez and Chrobak's (2020); this proof is checked end to end in Lean 4</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/arrow-32-1to3"><img src="assets/arrow-32.svg" width="100%" alt="A generating tree for the arrow pattern (32; 1→3)"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/arrow-32-1to3">A generating tree for the arrow pattern (32; 1→3)</a></b><br>
An arrow pattern asks for a classical pattern in a permutation and a value of its cycle form at the same time. Zhou and Yu asked how many permutations avoid (32; 1→3); the Omega Institute answered first, in Lean, by splitting off the last cycle. This note gives a different proof: deleting the entry 1 from an avoider leaves an avoider, and labelling each one by its right-to-left minima turns the count into walks on a stack, giving F = 1 + t − t³ with t = x(1 + t − t³)/(1 − t). For the companion question it observes that the two arrow-Wilf-equivalent classes match fixed point by fixed point, both counted by Rakotondrajao's numbers from Euler's difference table.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/arrow-32-1to3/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/arrow-32-1to3/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/arrow-32-1to3/verify">code</a> · The cubic and the refined equivalence in Lean 4 on the literal definition; every number rechecked</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/k-path-hamiltonian-graphs"><img src="assets/k-path-hamiltonian.svg" width="100%" alt="Every k-path Hamiltonian graph is (k−1)-path Hamiltonian: Parsons's theorem and a formal proof"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/k-path-hamiltonian-graphs">Every k-path Hamiltonian graph is (k−1)-path Hamiltonian: Parsons's theorem and a formal proof</a></b><br>
A Hamiltonian graph is k-path Hamiltonian if every path on exactly k vertices lies on a Hamiltonian cycle. Ping Zhang asked in 2016 whether that forces the same for paths on k − 1 vertices; Parsons had already proved it in 1978. This note gives a self-contained proof: if every path on m + 1 vertices can be lengthened at both ends, a stretch of a shorter path inside a longer one can be slid along and grown, by appending a vertex or by a Pósa rotation, until the whole path lies inside.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/k-path-hamiltonian-graphs/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/k-path-hamiltonian-graphs/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/k-path-hamiltonian-graphs/verify">code</a> · Lean 4 for 3 ≤ k ≤ n − 1; exhaustive check of every connected graph to 10 vertices</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/six-circles-rectangle"><img src="assets/six-circles.svg" width="100%" alt="Six circles in a rectangle"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/six-circles-rectangle">Six circles in a rectangle</a></b><br>
The red segment is exactly as long as the rectangle is tall: a proof by classical geometry alone.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/six-circles-rectangle/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/six-circles-rectangle/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/six-circles-rectangle/verify">code</a> · In Lean, step by step</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/mirror-inverse-trees"><img src="assets/mirror-inverse.svg" width="100%" alt="Why some tree series invert to their own mirror image"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/mirror-inverse-trees">Why some tree series invert to their own mirror image</a></b><br>
Count plane trees in which an only child is a leaf: F = x + x² + x³ + 3x⁴ + ⋯. Stanley observed that F inverts to −F(−x) and asked why. The general answer is Parker's Inversion Theorem (1993), specialised, written out here as one sign-reversing involution for every F = x + φ(xF). New: a bijection showing Stanley's trees are the large Schröder case, a combinatorial proof of Somos's identity.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/mirror-inverse-trees/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/mirror-inverse-trees/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/mirror-inverse-trees/verify">code</a> · The involution and the Schröder records in Lean 4; two programs sharing no code, all objects to size 11</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jvvk/mathematics/tree/main/internal-triangles-bijection"><img src="assets/internal-triangles.svg" width="100%" alt="Internal triangles in triangulations of a polygon"></a>
<p><b><a href="https://github.com/jvvk/mathematics/tree/main/internal-triangles-bijection">Internal triangles in triangulations of a polygon</a></b><br>
A triangle is internal if no side lies on the boundary. Over all triangulations of the (n + 2)-gon there are 2·C(2n − 3, n − 4) of them, and Stanley asks for a direct bijective proof. One is implicit in Dershowitz and Zaks (1989), specialised here for the first time; this note gives a different one on the polygon itself, matching each marked triangulation with a word of n − 4 U's and n + 1 D's.<br>
<sub><a href="https://github.com/jvvk/mathematics/tree/main/internal-triangles-bijection/paper">paper</a> · <a href="https://github.com/jvvk/mathematics/tree/main/internal-triangles-bijection/lean">Lean</a> · <a href="https://github.com/jvvk/mathematics/tree/main/internal-triangles-bijection/verify">code</a> · The bijection on binary trees in Lean 4; two programs sharing no code, every triangulation to n = 12</sub></p>
</td>
<td width="50%"></td>
</tr>
</table>

<sub>Papers and figures CC BY 4.0, code MIT.</sub>
