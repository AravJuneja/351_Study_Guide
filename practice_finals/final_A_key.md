# Practice Final A — key
1. b — a=9, b=3, k=2: 9 = 3² → Θ(n² log n)
2. c — Θ(n²) (pivot always the min/max)
3. d — 2-SAT is in P (implication graph, HW5 Q6)
4. b — O(1 + n/m)
5. c — Σdeg = 2|E| = 2(n−1)
6. b — need second die = 4 → 1/6
7. Order: func0 log(n³)=Θ(log n) < func4 (log n)^20 < func1 n/log n < func3 = func5 (both Θ(n³)) < func2 n³2ⁿ.
   Row i vs column j: O if i is below j, Ω if above, Θ on the diagonal **and for func3 vs func5**.
8. (a) Dijkstra from M: order M, D, K, W, B, H; distances M0, D1, K3, W5, B7, H8.
   (b) Prim from H: order H, B, W, K, D, M (edges H–B 1, B–W 2, W–K 3, K–D 2, D–M 1); total 9.
9. R(0)=0; R(j) = max over 1≤i≤j of (pᵢ + R(j−i)). n entries × ≤ n choices → O(n²). Correctness: the first piece has some length i, the rest is an optimal cut of j−i (induction on j).
   Run: R = 0, 2, 5, 8, 10, 13, 16 → **16** (cut into 3 + 3: 8 + 8).
10. Binary search on the slope: check mid M. If A[M] < both neighbors → done. Else move toward a smaller neighbor (if A[M+1] < A[M], go right half M+1..R; else left half L..M−1). Invariant: the current range contains a local minimum, because the side you move to starts lower than its outside neighbor and the array must turn up somewhere (or hit the end). O(log n).
11. Topological sort (O(V+E)); L[s]=0, others −∞; process vertices in topo order, for each edge (u,v): L[v] = max(L[v], L[u] + w(u,v)). Correct because every path into v comes from vertices earlier in topo order (induction on order, like L19 DAG shortest paths). Works because no cycles. O(V+E).
12. In NP: certificate = the set, check no edge inside and size ≥ k, O(V+E). Reduce Clique ≤ IS: (G, k) → (Ḡ, k). C is a clique in G ⇔ C is independent in the complement Ḡ. O(V²) to build Ḡ. Clique is NPC ⇒ IS is NPC.
