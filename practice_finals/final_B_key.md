# Practice Final B — key
1. c — a=2, b=2, k=2: 2 < 4 → Θ(n²)
2. d — LSD radix sort, O(nk)
3. b — sift up the height, ⌈log n⌉
4. c — O(|V|·|E|)
5. b — B is NP-hard (not necessarily in NP)
6. b — linearity: 3.5 + 3.5 = 7
7. Order: func4 √n < func1 2^{log₂n} = n < func2 n log n = func3 log(n!) < func5 3ⁿ < func0 n!.
   Θ on the diagonal **and for func2 vs func3**; otherwise O if row is below column, Ω if above.
8. (a) [18, 12, 15, 5, 7, 3, 9]   (b) [15, 12, 9, 5, 7, 3]  (last leaf 9 moves to the root, swaps with the larger child 15, then its only child 3 is smaller → stop)
9. D[i][j] = G[i][j] + min(D[i−1][j], D[i][j−1]) (only existing neighbors); D[0][0] = G[0][0]. Fill row by row, O(rc). Correct: the last step into (i,j) comes from above or from the left (induction).
   Table: [3 4 8 10] / [5 11 9 17] / [10 12 15 16] → **16**.
10. BFS (or DFS) from each unvisited vertex, coloring by level parity (2 colors). If some edge joins two same-colored vertices → not bipartite (that edge plus the two tree paths form an odd cycle; HW4 Q8: bipartite ⇔ no odd cycle). Otherwise the coloring is the bipartition. O(V+E).
11. In NP: certificate = the ≤ k chosen sets; check their union is U, poly time. Reduce Vertex Cover ≤ Set Cover: (G, k) → U = E, one set S_v = {edges incident to v} per vertex, same k. A vertex cover of size ≤ k ⇔ ≤ k sets covering all edges. Poly-time construction. VC is NPC ⇒ Set Cover is NPC.
12. Base n=5: 32 > 25. Step: assume 2ⁿ > n² (n ≥ 5). Then 2^{n+1} = 2·2ⁿ > 2n² = n² + n² ≥ n² + 5n > n² + 2n + 1 = (n+1)² (since n² ≥ 5n for n ≥ 5, and 5n > 2n + 1).
