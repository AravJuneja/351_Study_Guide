# Practice Final D — key
1. c  2. b  3. a  4. c  5. b  6. c  7. d  8. b
9. Invariant: p · b^e = xⁿ. Start: 1 · xⁿ ✓. One pass: e even → b², e/2: (b²)^{e/2} = b^e ✓; e odd → p·b, b², (e−1)/2: p·b·b^{e−1} ✓. Exit e = 0 → p = xⁿ. Terminates since e halves.
10. Keep global max and max suffix: suffix = max(suffix + x, 0), global = max(global, suffix). O(n). Run → **5** (4, −1, 2 or just 5).
11. Binary search: M = mid. A[M] = M → yes. A[M] < M → go right (distinct integers drop by ≥ 1 per step left, so A[i] < i for all i < M). A[M] > M → go left. O(log n).
12. Pivot 7; L moves while ≤ 7, R moves while > 7. Swaps: [7,3,2,1,8,4,9,10], [7,3,2,1,4,8,9,10]; then pivot swapped with X[R]: **[4,3,2,1,7,8,9,10]**, pivot at **index 4**.
13. (a) [28, −, −, −, −, 15, 25, 35, 8, 18]. (b) slots 5, 6, 7, 8, 9, 0, 1 → **7 probes**.
14. Round 1: C4 J6 Y∞ N∞. Round 2: C4 J1 Y8 N5. Round 3: C4 J1 Y3 N5. Round 4: C4 J1 Y3 N2. Final S0 C4 J1 Y3 N2. An extra round changes nothing → no negative cycle (HW5 Q4).
15. Suppose MST T doesn't contain e = (u,v). Add e → a cycle. The cycle has another edge f ≠ e, and w(f) > w(e) (distinct weights). T + e − f is a spanning tree that is lighter → contradiction.
16. Subset-sum table over sums 0..S (O(nS)); answer = min |S − 2s| over reachable s. Run → **1** ({9, 2} = 11 vs {6, 4} = 10).
17. In NP (check cover, O(V+E)). Clique ≤ VC: (G, k) → (Ḡ, n − k). C clique in G ⇔ V∖C is a vertex cover of Ḡ. O(V²).
