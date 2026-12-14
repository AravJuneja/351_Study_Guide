# Practice Final E — key
1. b  2. a  3. b  4. b  5. b  6. b  7. c  8. b
9. Base n=1: 2×2 minus a square = one L. Step: split into four 2^{n−1} quadrants; the hole is in one. Place one L at the center covering one square of each of the other three. Now every quadrant has exactly one missing square → tile each by induction.
10. (a) T(n+1) − T(n) = T(n) → T(n+1) = 2T(n) for n ≥ 2; T(2) = 2 → **T(n) = 2^{n−1}**. (b) a = 7 > 2² → **Θ(n^{log₂7}) ≈ n^{2.81}**.
11. Repeatedly remove elements nothing maps to: 6 → then 5 → then 2. **S = {0, 1, 3, 4}**. An element with no preimage can't be in S (|S| elements onto ≤ |S|−1); the reduced problem is the same problem.
12. After 30: rotate left at 10 → 20(10, 30). After 50: rotate left at 30 → 20(10, 40(30, 50)). After 25: RL double rotation at 20 → **30(20(10, 25), 40(−, 50))**.
13. Ones: 720, 355, 436, 457, 657, 329, 839. Tens: 720, 329, 436, 839, 355, 457, 657. Hundreds: 329, 355, 436, 457, 657, 720, 839. Stability keeps the order from the lower digits for equal current digits.
14. Rows Q | A | X | F, columns Q A X F:
    - start: 0 3 ∞ 8 | ∞ 0 2 ∞ | 1 ∞ 0 4 | ∞ 1 ∞ 0
    - m=Q: X→A becomes 4
    - m=A: Q→X 5, F→X 3
    - m=X: A→Q 3, A→F 6, F→Q 4
    - m=F: no change. Final: 0 3 5 8 | 3 0 2 6 | 1 4 0 4 | 4 1 3 0
15. Topological order; c[s] = 1, others 0; in order, for each edge (u, v): c[v] += c[u]. Answer c[t]. O(V+E).
16. Bins: [0.5, 0.5], [0.7, 0.2, 0.1], [0.4, 0.2], [0.5], [0.6] → **5 bins**. Proof: no two bins are ≤ half full (the later one's items would have fit in the earlier one), so pairing bins gives (b−1)/2 ≤ Σxᵢ ≤ OPT → b ≤ 2·OPT + 1.
17. IS(v) = max(Σ IS(children), 1 + Σ IS(grandchildren)) (or in/out values per node); each node used O(1) times → O(n). Run → **6**, e.g. {3, 4, 7, 8, 9, 10}.
18. Columns C1: x, y, z̄; C2: x̄, ȳ, z; C3: x, ȳ, z̄. Edges between different columns except complementary pairs (x–x̄, y–ȳ, z–z̄). k = 3. Clique: x (C1), ȳ (C2), x (C3) → x = 1, y = 0 (z arbitrary) satisfies all three clauses.
