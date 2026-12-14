# Practice Final C — key
1. c — Σ log i = log n! = Θ(n log n)
2. b — 3n/2 (compare in pairs)
3. c — Θ(log n)
4. e — Θ(n) (e.g. 1, 2, …, n−1, huge value)
5. c — heapsort
6. b — Θ(log n)
7. b — mark "deleted"
8. c — 0.5 + 0.4 − 0.2 = 0.7
9. Base n=1: 1·1! = 1 = 2! − 1. Step: Σ_{i≤n+1} = (n+1)! − 1 + (n+1)(n+1)! = (n+1)!(n+2) − 1 = (n+2)! − 1.
10. (a) r² = 5r − 6 → r = 2, 3; C + D = 2, 2C + 3D = 5 → C = D = 1 → **aₙ = 2ⁿ + 3ⁿ**.
    (b) n = 2^k, S(k) = T(2^k): S(k) = 2S(k/2) + k → Θ(k log k) → **Θ(log n · log log n)**.
11. Ask A "do you know B?": yes → A is out, no → B is out. n−1 questions leave one candidate; check it against everyone (≤ 2(n−1)). Total **≤ 3(n−1)**. Correct: an eliminated person can't be the celebrity; the final check confirms or rejects the candidate.
12. Merges: [3,7] [1,9] [2,6] [4,8] (1 each) → [1,3,7,9] (3), [2,4,6,8] (3) → [1,2,3,4,6,7,8,9] (7). **17 comparisons**.
13. (a) 50 → (30: 20, 40: (35, 45)), (70: 60, 80). **Height 3**.
    (b) 30 has two children: predecessor = left once (20), then right as far as possible → 20. Replace 30 by 20: 50 → (20: −, 40: (35, 45)), (70: 60, 80).
14. (a) DFS: **R, F, Q, T, L, N, A**; tree edges R–F, F–Q, Q–T, T–L, L–N, F–A.
    (b) BFS: **R, F, N, T, Q, A, L**; levels R0; F, N, T 1; Q, A, L 2.
15. **G, P, B, K, H, Z, D, M**.
16. K(i, c) = max(K(i−1, c), K(i−1, c − wᵢ) + vᵢ if wᵢ ≤ c); K(0, ·) = 0. O(nW). Run → **13** with items 2 and 4 (weights 4 + 5, values 5 + 8).
17. (a) (x₁+x₂+y₁)(ȳ₁+x₃+y₂)(ȳ₂+x₄+x₅); (x₆+y+z)(x₆+y+z̄)(x₆+ȳ+z)(x₆+ȳ+z̄).
    (b) If some xᵢ is true, set the y's so each small clause has a true literal (y's before i true, after false). Conversely, if all xᵢ false, the y-chain forces a contradiction (y₁ true, …, last clause false). The 4 clauses with x₆ are all satisfied only when x₆ = 1. Poly-time transform + 3-SAT ∈ NP + SAT NPC ⇒ 3-SAT NPC.
