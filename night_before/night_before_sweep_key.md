# p022 key: Night-before sweep
Traces were checked with Python. Indices are 0-based.

## A. Induction
1. Base: P(1). Step: P(n−1) ⇒ P(n). Strong: assume P(k) for **all** k < n.
2. P holds on an infinite subset, and P(n) ⇒ P(n−1). Used for AM–GM, on the powers of 2.
3. True at the start; preserved by each iteration; at termination it implies correctness.
4. P(n) = P(n−1) + n, so P(n) = n(n+1)/2 + 1.
5. $x^n-1 = x(x^{n-1}-1) + (x-1)$.
6. Adding $1/2^{n+1}$ to something < 1 might exceed 1. Trick: apply the IH to the **last** n terms, $\frac14+\dots+\frac1{2^{n+1}} = \frac12(\frac12+\dots+\frac1{2^n}) < \frac12$, then add ½.
7. Flip the colors of every region on one side of the new line.
8. $(P\wedge Q)(<n) \Rightarrow (P\wedge Q)(n)$: you must prove Q(n) too.

## B. Asymptotics
9. O: ∃c,N with g ≤ cf for n ≥ N. Ω: ≥ c·g. Θ: both. o: lim f/g = 0. ω: g = o(f).
10. Allowed: constant multiple, add, multiply. Not allowed: subtract, divide.
11. 1 < log n < (log n)³ < $2^{\sqrt{\log n}}$ < √n < n log n < n² < 2ⁿ < 3ⁿ < n! < nⁿ.
12. n(n+1)/2 · n(n+1)(2n+1)/6 · $2^{n+1}-1$ · $(n-1)2^{n+1}+2$ · ln n + 0.577 + O(1/n) · Θ(n log n) · Θ(n log n) · Θ(n^{k+1}).
13. $1/\log_a b$ · $\log_b x/\log_b a$ · $x^{\log_a b}$.
14. (a) Θ (they are equal) (b) Ω (it is n2ⁿ) (c) Ω (d) Θ (e) O.
15. Time = number of major steps. Space = extra storage, not counting input and output.

## C. Design by induction
16. Remove an element with no element mapped to it: if it were in S, |S| elements would map onto ≤ |S|−1. O(n) with in-degree counts and a queue.
17. Each question eliminates one person (yes ⇒ the asker is out; no ⇒ the person asked is out). ≤ 3(n−1).
18. Remove a₀: $p_n = x\,p'_{n-1} + a_0$. n multiplications, n additions. p: 2 → 3 → 9 → **23**.
19. Know the global max and the max suffix. (suffix, global): (3,3) (0,3) (4,4) (3,4) (5,5) (0,5) (5,5). Answer **5**.
20. Cancel pairs of different elements: keep a candidate and a counter (+1 if equal, −1 if different). The majority survives.
21. Two pointers (slow 1 step, fast 2). They meet ⇒ YES; fast reaches NIL ⇒ NO.

## D. Recurrences
22. $r^n k$.
23. Roots 2, 3: $a_n = 2\cdot3^n - 2^n$. Equal root r: $Cr^n + Dnr^n$.
24. $k + n(n+1)/2$.
25. n log n (substitute n = 2ᵏ, $b_k = 2b_{k-1}+2^k$).
26. a > bᵏ: $n^{\log_b a}$; a = bᵏ: $n^k\log n$; a < bᵏ: $n^k$.
27. (a) n³ (b) n² log n (c) n² (d) n log n (e) $n^{\log_2 7}$.
28. m = log n: S(m) = 2S(m/2) + m ⇒ Θ(log n · log log n).
29. T(2) = 2, and T(n+1) = 2T(n) for n ≥ 2 ⇒ $T(n) = 2^{n-1}$.
30. Average-case quicksort. Multiply by n, subtract the shifted equation (eliminate the history) ⇒ ≤ 2(n+1)(H_{n+1} − 3/2) = O(n log n).

## E. Data structures
31. Array: O(1) access, O(n) insert in the middle. List: O(n) access, O(1) insert/delete, +1 pointer per element.
32. Stack LIFO, queue FIFO; all operations O(1). Tail wraps to the start.
33. Every prefix has #P ≥ #O, and the totals are equal. PPOPOOPO valid; PPOOOPPO invalid (after PPOOO).
34. Θ(|U|). Universal: ∀x ≠ y, Pr[h(x) = h(y)] ≤ 1/m.
35. Insert O(1); search/delete O(1 + n/m) average; α = n/m.
36. Slots 0–6: [–, 15, 22, 8, 29, 3, –]. Deleting leaves a gap that would cut later probes short, so mark the slot "deleted".
37. List: O(V+E) space, edge check O(deg), sparse. Matrix: Θ(V²) space, O(1) check, dense.
38. 2|E|; n(n−1)/2; ab; connected+acyclic ⇔ connected+(|E| = |V|−1) ⇔ acyclic+(|E| = |V|−1); no odd cycle.
39. 0; −1; depth = length of the root-to-node path.
40. Delete 50 → replaced by its predecessor **45**. Final: 45 [L: 30 [L: 20 [R: 25], R: 40 [L: 35]], R: 70 [L: 60]]. Worst case O(height) = O(n), on sorted inserts.
41. At every node, the subtree heights differ by ≤ 1; height O(log n); restored with rotations. BST of 1..7 = a right path, height 6. AVL: 4 [2 [1, 3], 6 [5, 7]], height 2.
42. Subtree size. If k ≤ size(left): go left; if k = size(left)+1: this node; else go right with k − size(left) − 1. O(log n) on an AVL tree.
43. Key ≥ its children's keys. Children 2i+1, 2i+2; parent ⌊(i−1)/2⌋.
44. [4] → [9,4] → [9,4,2] → [9,7,2,4] → [11,9,2,4,7] → [11,9,5,4,7,2] → [11,9,8,4,7,2,5]; after remove-max: **[9,7,8,4,5,2]**.
45. ⌈log n⌉; 2⌈log n⌉; Θ(n log n).
46. Explore from the root, only through nodes > x, stopping after k such nodes are found. ≥ k found ⇒ k-th largest > x. O(k).

## F. Searching
47. (0,8,4)=29 → (4,8,6)=44 → (4,5,5)=37 found at **index 5**.
48. Compare x[M] with x[R]. (0,6,3) → (0,3,1) → (2,3,2) → L = R = **3** (value 7).
49. Distinct integers ⇒ $a_i - i$ is non-decreasing. If $a_m < m$, everything left of m also has $a_j < j$.
50. Compare z with x₁, x₂, x₄, x₈, … until ≥ z, then binary search: O(log i). Better when 2 log i < log n, i.e. i = O(√n).
51. $L + \frac{(z - X[L])(R-L)}{X[R]-X[L]}$; O(log log n) on average; e.g. 1, 2, …, n−1, 10⁹ searching for n−1 (moves one slot per guess).
52. Binary search on the answer t: check Σ⌊t/aᵢ⌋ ≥ K, with t in [1, K·min aᵢ]. O(n log(K min aᵢ)).

## G. Sorting
53.
| | worst / avg | in place | stable | comparison | key fact |
|---|---|---|---|---|---|
| Insertion | n² / n² | yes | yes | yes | ≤ n(n−1)/2 comparisons, O(n²) moves |
| Selection | n² / n² | yes | no | yes | only n−1 swaps |
| Bubble | n² / n² | yes | yes | yes | adjacent swaps |
| Merge | n log n | **no** | yes | yes | T = 2T(n/2) + n, extra array |
| Quick | n² / n log n | yes | no | yes | random pivot, fastest in practice |
| Heap | n log n | yes | no | yes | build heap + n remove-max |
| BST / AVL | n² / n log n (AVL: n log n) | no | – | yes | insert all, n delete-min |
| Bucket | n + m | no (O(m) space) | yes | no | bad when m ≫ n |
| Radix LSD | nk | no | yes (required) | no | least-significant digit first |
| MSD | nk | no | yes | no | recurse into buckets, strings |
54. n(n−1)/2 comparisons, O(n²) moves; with binary search Θ(n log n) comparisons, moves still O(n²).
55. **5** comparisons; T(n) = 2T(n/2) + O(n) = O(n log n).
56. Left of L ≤ pivot, right of R > pivot. Already sorted (pivot always min/max) → n(n−1)/2. Probability 1/n.
57. Left {2, 5, 1, 5}; right {8, 10, 9, 12, 15}.
58. Ω(n log n): a decision tree with n! leaves has height ≥ log n! = Θ(n log n).
59. ~3n/2: compare a pair, then the larger vs Max and the smaller vs Min.
60. [720,355,436,457,657,329,839] → [720,329,436,839,355,457,657] → [329,355,436,457,657,720,839]. Stability keeps the order from the lower digits.
61. Write each number in base n (2 digits), radix sort with n buckets: O(n).
62. a, ab, bb, c, cab, cd, cda.
63. O(n) average, O(n²) worst. Sorting wins when k = Ω(log n).
64. Sort, then scan neighbors · sort one set + binary search x − s (or two pointers) · hash S₁, look up x − s · sort the smaller set, binary search each element of the larger: O((m+n) log m).

## H. Probability
65. 0 ≤ Pr ≤ 1; Pr(S) = 1, Pr(∅) = 0; Pr(A∪B) = Pr(A) + Pr(B) − Pr(AB); Pr(Ā) = 1 − Pr(A).
66. Pr(AB) = Pr(A)Pr(B); Pr(B|A) = Pr(AB)/Pr(A). Disjoint ⇏ independent (usually dependent).
67. 0.5, 0.5, 9/20, 0.9. Not independent (9/20 ≠ 1/4).
68. 6/216 = 1/36; 10.5; 3.5³ = 42.875.
69. E[(X−E[X])²] = E[X²] − E[X]². E[X+Y] = E[X] + E[Y] always.

## I. Design techniques
70. D&C: split, recurse, combine (Master theorem). Backtracking: try all, prune (exponential). Greedy: best local choice, never revisit. DP: reuse overlapping subproblems via a table.
71. Greedy 25+10+4 = 39, stuck (fails); optimal 25+4+4+4+4.
72. K = 13, sizes 6, 5, 4, 3: greedy 6+5 is stuck, 6+4+3 works. Ω(2ⁿ). n×K table, O(nK).
73. Rows (k = 0..9): `TFFFFFFFFF` / `TFTFFFFFFF` / `TFTFTFTFFF` / `TFTFTTTTFT`. 9 = 4 + 5.
74. Subset sum with K = S/2 (S odd ⇒ impossible).
75. 0 if i or j = 0; LCS(i−1,j−1)+1 if aᵢ = bⱼ; else max(LCS(i,j−1), LCS(i−1,j)). O(nm). Length **3**, e.g. BCB.
76. IS(i) = max(Σ IS(children), 1 + Σ IS(grandchildren)); leaf = 1. **5**, e.g. {c, d, b, f, g}.
77. {0.5,0.5} {0.7,0.2,0.1} {0.4,0.2} {0.5} {0.6} = 5 bins. ≤ 2·OPT + 1, since no two bins are ≤ half full.
78. Sort by pᵢ/wᵢ increasing; exchange argument on adjacent jobs.

## J. Graphs
79. R D H B A W K M; tree edges RD DH HB BA AW WK KM. O(V+E). Cross edges.
80. R D K W H M A B; levels R0 · D,K,W 1 · H,M,A 2 · B 3. Shortest paths by number of edges. Levels differ by ≤ 1.
81. G P F N T A. Walking backward forever without repeating a vertex is impossible ⇒ some vertex has in-degree 0 (otherwise there is a cycle). O(V+E).
82. G0, N3, F6, T7, A8, P ∞. O(V+E).
83. S E J V C L; S0 E1 J4 V5 C7 L8; tree S–E, S–J, J–V, V–C, S–L (C–L ties at 8). O((V+E) log V). A marked vertex could later get shorter through a negative edge.
84. S E J V C L; S–E 1, S–J 4, J–V 1, V–C 2, C–L 1 = **9**. O((V+E) log V). There is an optimal MST containing the first k edges chosen (exchange).
85. (U,X,Y): (4,5,9) → (2,5,6) → (2,5,4). |V|−1 = 3 rounds, O(VE). A negative cycle exists iff something still relaxes in an extra round.
86. Rows P,Q,R / columns P,Q,R. Start [0 4 7; 9 0 1; 2 ∞ 0] → m=P: R→Q = 6 → m=Q: P→R = 5 → m=R: Q→P = 3. Final [0 4 5; 3 0 1; 2 6 0]. O(V³); the m loop is outermost.
87. Topo sort, check each consecutive pair has an edge · implication graph (¬a→b, ¬b→a); unsatisfiable iff x and ¬x are in the same SCC · greedy: smallest color unused by neighbors · 4 cases (in T and cheaper / not in T and pricier: unchanged; in T and pricier: drop it, cheapest edge across the cut; not in T and cheaper: add it, drop the max edge on the cycle) · bipartite: each domino covers 1 black + 1 white; opposite corners have the same color ⇒ 30 vs 32.

## K. NP
88. YES/NO problem; P = poly-time solvable; NP = poly-time verifiable; EXP = O(2^{poly}); certificate = proof to verify. P ⊆ NP.
89. Poly-time map a → b with a YES ⇔ b YES. NP-hard: every NP problem ≤ₚ X. NPC: in NP + NP-hard.
90. X ∈ NP (certificate) + a known NPC Y ≤ₚ X. Known → new.
91. SAT is NP-complete. O(2ⁿ n).
92. (x₁+y+z)(x₁+y+¬z)(x₁+¬y+z)(x₁+¬y+¬z) · (x₁+x₂+z)(x₁+x₂+¬z) · (x₁+x₂+y₁)(¬y₁+x₃+y₂)(¬y₂+x₄+x₅).
93. One vertex per literal in each clause (a column per clause); edges between different columns except x/¬x; k = m. x and ¬x are never adjacent.
94. Complement graph, k' = n − k. C is a clique in G ⇔ V∖C is a vertex cover of the complement.
95. IS ← Clique; Dominating Set ← VC; Ham. cycle/path ← VC; Set Cover ← VC; k-coloring ← 3-coloring.
96. P: shortest path, MST, 2SAT, Ham. path in a DAG, 2-coloring. NPC: 3SAT, Ham. path, 3-coloring, VC, bin packing.

## L. Parallel and MapReduce
97. T(n,p) = time with p processors; S = T(n,1)/T(n,p); perfect S(p) = p. With p/k processors: kX.
98. Shared memory: any processor reads/writes any variable at unit cost. Network: graph of links, local memory, messages.
99. ⌈log n⌉ rounds, ⌊n/2⌋ processors, T = ⌈log n⌉, S = O(n/log n).
100. Solve both halves, then multiply PR(1, n/2) into every right prefix. Left 3,4,8,9; right 5,14,16,22; +9 → **3,4,8,9,14,23,25,31**. T(n,n) = O(log n), S = O(n/log n). Associativity.
101. map: input → (key, value) pairs; shuffle: group by key; reduce: (key, list) → output. Combine: pre-aggregate on the mapper side (less network I/O). Partition: split the key space among reducers.
102. Map: (red,1)(fish,1)(blue,1)(fish,1)(blue,1)(sky,1). Shuffle: red[1], fish[1,1], blue[1,1], sky[1]. Reduce: red 1, fish 2, blue 2, sky 1.
103. Monotone: x ≤ y ⇒ h(x) ≤ h(y), range = number of reducers. One BFS round: map emits (neighbor, D+1), reduce takes the min, so distances grow by one level.
