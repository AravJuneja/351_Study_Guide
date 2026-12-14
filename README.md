# CMSC351 Notes
Generated with Opus 5.5

> ## ⭐ Start here: [Guided walkthrough](guided_walkthrough/guided_walkthrough.pdf)
> **103 quick-recall questions + traces covering every topic on the final**, in course order (29 pages with room to write, ~4–5 hours).
>
> - All 4 recurrence forms, the Master theorem and full-history recurrences
> - Every data structure: arrays/lists, stacks/queues, hashing, BST, AVL, heaps
> - A fill-in table for all 10 sorts (time, in place, stable, comparison-based)
> - Traces: heap, BST delete, radix, DP tables, DFS/BFS, topological sort, Dijkstra, Prim, Bellman-Ford, Floyd-Warshall, parallel prefix
> - NP-completeness reductions, probability, parallel algorithms and MapReduce
>
> 📄 [**Sheet (PDF)**](guided_walkthrough/guided_walkthrough.pdf) · 🔑 [Answer key](guided_walkthrough/guided_walkthrough_key.md)

**Practice finals** (Claude-generated): [A](practice_finals/final_A.pdf) ([key](practice_finals/final_A_key.md)) · [B](practice_finals/final_B.pdf) ([key](practice_finals/final_B_key.md)) · [C](practice_finals/final_C.pdf) ([key](practice_finals/final_C_key.md)) · [D](practice_finals/final_D.pdf) ([key](practice_finals/final_D_key.md)) · [E](practice_finals/final_E.pdf) ([key](practice_finals/final_E_key.md))

---

<details>
<summary><b>1. Induction and proofs (L1, L3 §2)</b></summary>


<details>
<summary>Principles</summary>

- **Plain**
  - Base: holds for n = 1
  - Step: holds for n−1 ⇒ holds for n
- **Strong**: assume it for *every* value < n
- **Reverse**
  - Prove it for an infinite set (e.g. powers of 2)
  - Prove n ⇒ n−1
  - Why it works: for any k there's a bigger m in the set; walk down from m to k
- **Loop invariant** (3 checks)
  - **1.** True before the loop
  - **2.** One pass keeps it true
  - **3.** At exit it gives the answer


</details>

<details>
<summary>L1 Ex 1: $x^n - 1$ is divisible by $x-1$</summary>

- Induct on n; base n = 1: $x-1$ divides itself
- Trick: rewrite using the smaller case
  - $x^n - 1 = x(x^{n-1}-1) + (x-1)$
- First term divisible by the hypothesis, second obviously


</details>

<details>
<summary>L1 Ex 2: $\sum_{i=1}^n i = \frac{n(n+1)}2$</summary>

- Base: $1 = \frac{1\cdot2}{2}$
- Step: $S(n+1) = S(n) + (n+1) = \frac{n(n+1)}2 + (n+1) = \frac{(n+1)(n+2)}2$


</details>

<details>
<summary>L1 Ex 3 (Bernoulli): $1+x \ge 0 \Rightarrow (1+x)^n \ge 1+nx$</summary>

- Base n = 1: equal
- Step
  - $(1+x)^{n+1} = (1+x)^n(1+x)$
  - $\ge (1+nx)(1+x)$ (hypothesis, and $1+x \ge 0$ so the inequality keeps its direction)
  - $= 1 + (n+1)x + nx^2 \ge 1+(n+1)x$ since $nx^2 \ge 0$


</details>

<details>
<summary>L1 Ex 4: n lines in general position make $\frac{n(n+1)}2 + 1$ regions</summary>

- General position: no two parallel, no three through one point
- Guess from small cases: 2, 4, 7 → the n-th line adds n regions
- Outer induction: $P(n+1) = P(n) + (n+1)$ → closed form
- Inner induction (proving the guess: line n+1 adds n+1 regions)
  - Remove line n; by hypothesis line n+1 adds n regions
  - Put line n back: it meets line n+1 at one point P, inside one region R
  - R is now cut by both lines → one extra region
  - Every other region is unaffected → n + 1 total
- Two inductions, one inside the other


</details>

<details>
<summary>L1 Ex 5: regions formed by any lines can be 2-colored</summary>

- Base: 1 line, 2 sides, 2 colors
- Step (add line n)
  - Keep the colors on one side
  - Flip every color on the other side
- Check two neighboring regions
  - Same side of the new line: they differed before; flipping both keeps them different
  - Border is on the new line: they were one region before (same color); one got flipped → different


</details>

<details>
<summary>L3 §2.1: $\frac12+\frac14+\dots+\frac1{2^n} < 1$</summary>

- Wrong way: add $\frac1{2^{n+1}}$ at the end → hypothesis says < 1, the sum may now exceed 1
- Right way: peel off the *first* term
  - $\frac12 + \left(\frac14+\dots+\frac1{2^{n+1}}\right) = \frac12 + \frac12\left(\frac12+\dots+\frac1{2^n}\right)$
  - Bracket < 1 by hypothesis → total $< \frac12 + \frac12 = 1$


</details>

<details>
<summary>L3 §2.2: AM–GM $(x_1\cdots x_n)^{1/n} \le \frac{x_1+\dots+x_n}n$</summary>

- (reverse induction)
- Part 1: powers of 2
  - n = 2: $\sqrt{x_1x_2} \le \frac{x_1+x_2}2 \iff (\sqrt{x_1}-\sqrt{x_2})^2 \ge 0$
  - n → 2n
    - $y_1$ = GM of the first n, $y_2$ = GM of the last n
    - GM of all 2n $= \sqrt{y_1y_2} \le \frac{y_1+y_2}2$ (the n = 2 case)
    - Hypothesis on each half: $y_1 \le$ AM₁, $y_2 \le$ AM₂ → $\le$ AM of all 2n
- Part 2: n ⇒ n−1
  - Let $z = \frac{x_1+\dots+x_{n-1}}{n-1}$ (their average)
  - Apply the n case to $x_1,\dots,x_{n-1},z$: AM is exactly z
  - $(x_1\cdots x_{n-1}z) \le z^n$ → divide by z: $x_1\cdots x_{n-1} \le z^{n-1}$ → take $(n-1)$-th root


</details>

<details>
<summary>L3 §2.4: binary conversion (loop invariant)</summary>

- Loop: k++, b[k] = t mod 2, t = ⌊t/2⌋
- Invariant: $n = 2^k t + m$, where m = the number in bits b[1..k]
- Start: k = 0, m = 0, t = n ✓
- One pass
  - t even: bit 0, t → t/2, k+1 → $2^{k+1}\frac t2 + m$ ✓
  - t odd: bit 1 adds $2^k$ to m, t → $\frac{t-1}2$ → $2^{k+1}\frac{t-1}2 + m + 2^k = 2^k t + m$ ✓
- Exit: t = 0 → n = m ✓


</details>

<details>
<summary>Common mistake</summary>

- strengthening with Q but only proving [P∧Q] ⇒ P; you must prove [P∧Q] ⇒ [P∧Q]


</details>


</details>

<details>
<summary><b>2. Asymptotics and sums (L2)</b></summary>


<details>
<summary>Definitions</summary>

- $g = O(f)$: ∃ c, N with $g(n) \le c f(n)$ for all n ≥ N
  - e.g. $5n^2+15 \le 16n^2$ for n ≥ 4
- $T = \Omega(g)$: ∃ c, N with $T(n) \ge c g(n)$
- Θ: both O and Ω (the constants may differ)
- $f = o(g)$: $\lim f/g = 0$
- $f = \omega(g)$: $g = o(f)$
- $f = O(g) \iff g = \Omega(f)$


</details>

<details>
<summary>Rules</summary>

- Allowed: constant multiple, add, multiply bounds
- Not allowed: subtract, divide


</details>

<details>
<summary>Key theorems</summary>

- $n^c = o(a^n)$ for c > 0, a > 1
- $(\log n)^c = o(n)$ (polylog < poly)


</details>

<details>
<summary>Ladder</summary>

- $1 < \log n < (\log n)^c < n^\varepsilon < n < n\log n < n^2 < 2^n < 3^n < n! < n^n$


</details>

<details>
<summary>Sums</summary>

- Arithmetic
  - $\sum i = \frac{n(n+1)}2$
  - general: $\frac{n(a_1+a_n)}2$
- Squares: $\frac{n(n+1)(2n+1)}6$
- Geometric
  - $\sum_{i=0}^n 2^i = 2^{n+1}-1$
    - proof: $2F - F$, everything cancels except the ends
  - ratio c ≠ 1: $a_1\frac{c^n-1}{c-1}$
  - infinite, 0 < c < 1: $\frac{a_1}{1-c}$
- $\sum i2^i = (n-1)2^{n+1}+2$
  - proof: $2G - G = n2^{n+1} - (2^1+\dots+2^n) = n2^{n+1} - (2^{n+1}-2)$
- Harmonic: $H_n = \ln n + 0.577 + O(1/n)$
- $\sum \lfloor\log_2 i\rfloor = \Theta(n\log n)$
- Integral bound (f increasing): $\sum_{i=1}^n f(i) \le \int_1^{n+1} f(x)\,dx$
- Stirling: $n! = \sqrt{2\pi n}(n/e)^n(1+O(1/n))$ → $\log n! = \Theta(n\log n)$


</details>

<details>
<summary>Logs</summary>

- $\log_b a = \frac1{\log_a b}$
- $\log_a x = \frac{\log_b x}{\log_b a}$ (base doesn't matter in O)
- $b^{\log_b x} = x$
- $b^{\log_a x} = x^{\log_a b}$


</details>

<details>
<summary>Complexity</summary>

- Time: count major steps (comparisons, questions)
- Space: extra storage beyond input and output


</details>


</details>

<details>
<summary><b>3. Designing algorithms by induction (L3 §3, L4)</b></summary>


<details>
<summary>One-to-one mapping</summary>

- Problem: largest S ⊆ A with f mapping S into S, one-to-one
- Key fact: an element nothing maps to can't be in S
  - If it were, |S| = k elements map onto ≤ k−1 → not one-to-one
- Algorithm: remove it, repeat (the reduced problem is the same problem)
- O(n) vs $2^n$ brute force


</details>

<details>
<summary>Celebrity</summary>

- (known by all, knows nobody)
- Trick: eliminating a non-celebrity is easy
- Ask A "do you know B?"
  - YES → A isn't the celebrity
  - NO → B isn't the celebrity
- Phase 1: n−1 questions → one candidate
- Phase 2: verify the candidate, ≤ 2(n−1) questions
- Total ≤ 3(n−1) vs n(n−1)


</details>

<details>
<summary>Horner's rule</summary>

- Attempt 1: drop $a_n$, compute $x^n$ from scratch → $\frac{n(n+1)}2$ mult
- Attempt 2 (stronger hypothesis: also know $x^{n-1}$) → 2n mult
- Attempt 3: drop $a_0$ → $p_n(x) = x\,p'_{n-1}(x) + a_0$
  - code: p = aₙ; for i = 1..n: p = x·p + a_{n−i}
  - n mult, n add


</details>

<details>
<summary>Max consecutive subsequence</summary>

- Plain hypothesis fails: knowing only the global max doesn't tell you if xₙ extends something
- Strengthened hypothesis: know the **global max** and the **max suffix**
- Step with xₙ
  - suffix = max(suffix + xₙ, 0)
  - global = max(global, suffix)
- O(n) vs $\binom n2$
- Example: 2, −3, 1.5, −1, 3, −2, −3, 3 → 1.5, −1, 3 = 3.5


</details>

<details>
<summary>Strengthening the hypothesis</summary>

- prove [P and Q](<n) ⇒ [P and Q](n), not just P(n)


</details>


</details>

<details>
<summary><b>4. Recurrences (L5, L6)</b></summary>


<details>
<summary>Fibonacci</summary>

- $F(n) = \frac{\varphi^n-\psi^n}{\sqrt5}$, $\varphi = \frac{1+\sqrt5}2$, $\psi = \frac{1-\sqrt5}2$


</details>

<details>
<summary>Four forms (L5)</summary>

- **1.** $a_n = r\,a_{n-1}$, $a_0 = k$
  - $a_n = r^n k$
- **2.** $a_n = Aa_{n-1} + Ba_{n-2}$
  - Guess $a_n = r^n$ → characteristic equation $r^2 = Ar + B$
  - Roots
    - distinct: $Cr_1^n + Dr_2^n$
    - repeated: $Cr^n + nDr^n$
  - Solve for C, D from $a_0, a_1$: $C + D = a_0$, $Cr_1 + Dr_2 = a_1$
- **3.** $a_n = a_{n-1} + n$ (expansion)
  - $= a_{n-2} + (n-1) + n = \dots = a_0 + 1 + \dots + n = k + \frac{n(n+1)}2$
- **4.** $a_n = 2a_{\lfloor n/2\rfloor} + n$ (substitution), $a_2 = 2$
  - Drop the floor; $n = 2^k$, $b_k = a_{2^k}$ → $b_k = 2b_{k-1} + 2^k$
  - Expand: $b_k = 2^i b_{k-i} + i\cdot2^k$ → $i = k-1$: $2^{k-1}\cdot 2 + (k-1)2^k$
  - $= n + n(\log n - 1) = n\log n$
  - Then confirm $a_n \le cn\log n$ by induction
    - $a_n \le 2c\frac n2\log\frac n2 + n = cn\log n - cn + n \le cn\log n$ for c ≥ 1
  - This is mergesort


</details>

<details>
<summary>Divide and conquer (L6)</summary>

- $T(n) = aT(n/b) + cn^k$
- $a > b^k$ → $O(n^{\log_b a})$ (leaves dominate)
- $a = b^k$ → $O(n^k\log n)$ (every level equal)
- $a < b^k$ → $O(n^k)$ (root dominates)
- Master/Akra-Bazzi generalize it; in class approximate f(n) by $cn^k$


</details>

<details>
<summary>Full history (L6)</summary>

- eliminate the history
- Recipe
  - **1.** Write it for n+1 and for n
  - **2.** Subtract → the sums cancel
  - **3.** Expand the simple recurrence that's left
- Simplest: $T(n) = c + \sum_{i=1}^{n-1}T(i)$
  - Subtract → $T(n+1) = 2T(n)$ for n ≥ 2
  - Base case differs: $T(2) = T(1) + c$
  - → $T(n+1) = (T(1)+c)2^{n-1}$ (check extra base cases!)
- Quicksort: $T(n) = (n-1) + \frac2n\sum_{i=1}^{n-1}T(i)$, T(1) = 0
  - Multiply by n: $nT(n) = n(n-1) + 2\sum T(i)$
  - Shift to n+1 and subtract: $(n+1)T(n+1) - nT(n) = 2n + 2T(n)$
  - $T(n+1) \le 2 + \frac{n+2}{n+1}T(n)$
  - Expand → $2(n+1)\left(H_{n+1} - \frac32\right) = O(n\log n)$


</details>


</details>

<details>
<summary><b>5. Basic data structures and searching (L7, L8)</b></summary>


<details>
<summary>Structures</summary>

- Array: same type, fixed size, O(1) access
- Record: mixed types, known size, O(1) access
- Linked list
  - dynamic, linear scan
  - insert = 2 pointer changes, delete = 1
  - cost: extra pointer per element
- Stack (LIFO): push / pop / top, O(1)
  - array: t = top index; pop with t = 0 → underflow
- Queue (FIFO): enqueue at tail, dequeue at head, O(1)
  - circular array: index wraps to 1 after the end


</details>

<details>
<summary>Sets vs sequences</summary>

- order matters in sequences; sets have no repeats


</details>

<details>
<summary>Binary search</summary>

- (sorted)
- M = ⌈(L+R)/2⌉
  - z = x[M] → found
  - z < x[M] → L..M−1
  - else → M..R
- O(log n); linear can win for tiny n


</details>

<details>
<summary>Cyclic min</summary>

- Fact: for k < m
  - $x_k < x_m$ → min not in (k, m]
  - $x_k > x_m$ → min is in (k, m]
- M = ⌊(L+R)/2⌋
  - x[M] < x[R] → L..M
  - else → M+1..R


</details>

<details>
<summary>$a_i = i$</summary>

- (sorted, distinct integers)
- Distinct integers: each step down drops by ≥ 1
- a[M] < M → everything left also has a[i] < i → go right
- a[M] > M → go left


</details>

<details>
<summary>Unknown size (doubling)</summary>

- Compare z to x₁, x₂, x₄, …, x_{2j} until z ≤ x_{2j}
- Binary search in [j, 2j]
- O(log i) total (really 2 log i) → worth it only if i = O(√n)


</details>

<details>
<summary>Interpolation</summary>

- Next guess: $L + \frac{(z - X[L])(R-L)}{X[R]-X[L]}$ (phone-book search)
- Average O(log log n) on uniform data
- worst Ω(n)


</details>


</details>

<details>
<summary><b>6. Sorting and selection (L9, L10, L11)</b></summary>


<details>
<summary>In-place</summary>

- = no extra array


</details>

<details>
<summary>Insertion</summary>

- (induction: sort n−1, insert the n-th)
- Comparisons ≤ $\frac{n(n-1)}2$, moves O(n²)
- Binary search for the spot → $\sum\lfloor\log i\rfloor = \Theta(n\log n)$ comparisons, moves still O(n²)


</details>

<details>
<summary>Selection</summary>

- Find the max, swap it to the end, recurse
- O(n²) comparisons, only n−1 swaps


</details>

<details>
<summary>Bubble</summary>

- swap adjacent out-of-order pairs (wasteful)


</details>

<details>
<summary>Merge</summary>

- Merge two sorted lists: O(n+m), copy each element once into a temp array
- Split, sort halves, merge → $T(n) = 2T(n/2) + O(n)$ → O(n log n)
- Not in place


</details>

<details>
<summary>Bucket</summary>

- values 1..m → m buckets
- O(n+m) time, O(m) space (bad if m ≫ n)


</details>

<details>
<summary>Radix LSD</summary>

- Group by the last digit, keep order (stable), repeat with each more significant digit
- O(nk), k = digits
- Example: 170, 45, 75, 90, 802, 24, 2, 66
  - ones: 170, 90, 802, 2, 24, 75, 45, 66
  - tens: 802, 2, 24, 45, 66, 170, 75, 90
  - hundreds: 2, 24, 45, 66, 75, 90, 170, 802


</details>

<details>
<summary>Lexicographic (MSD)</summary>

- Bucket by the first character, recurse in each bucket, concatenate
- O(nk)
- Example: cab, ab, bb, cd, a, c, cda → a, ab, bb, c, cab, cd, cda


</details>

<details>
<summary>Quicksort</summary>

- Partition invariant: pivot ≥ x_i for i < L, pivot < x_j for j > R
  - x_L ≤ pivot → L++
  - x_R > pivot → R−−
  - otherwise swap x_L, x_R and move both
  - stop when L > R; put the pivot in place
- Partition is O(n), in place
- Best (median pivot): $2T(n/2)+O(n)$ → n log n
- Worst (pivot always min): $(n-1) + (n-2) + \dots$ → O(n²)
- Random pivot, average: $T(n) = (n-1) + \frac2n\sum_{i=0}^{n-1}T(i)$ → O(n log n) (full history, §4)


</details>

<details>
<summary>Lower bound</summary>

- comparison sorting needs Ω(n log n) (information theory)


</details>

<details>
<summary>Max and min together</summary>

- Naive: (n−1) + (n−2) = 2n−3
- Go n → n−2: compare the new pair, bigger vs Max, smaller vs Min → 3 per pair → 3n/2
- Optimal (can't do better)


</details>

<details>
<summary>k-th smallest (selection)</summary>

- k near 1 or n: O(kn); sorting: O(n log n)
- Quickselect: partition, recurse into the side holding k
- Average O(n), worst O(n²)


</details>


</details>

<details>
<summary><b>7. Probability and hashing (probability slides, L11 average case, L12)</b></summary>


<details>
<summary>Probability</summary>

- Sample space, events = subsets
- Axioms
  - $0 \le \Pr(A) \le 1$
  - $\Pr(S) = 1$, $\Pr(\emptyset) = 0$
  - $\Pr(A\cup B) = \Pr A + \Pr B - \Pr(AB)$
- $\Pr(\bar A) = 1 - \Pr A$
- Independent: $\Pr(AB) = \Pr A\,\Pr B$
  - disjoint ≠ independent (disjoint with nonzero probabilities ⇒ dependent)
  - not transitive (take A = C)
- Conditional: $\Pr(B\mid A) = \frac{\Pr(AB)}{\Pr A}$; independent ⇒ $\Pr(A\mid B) = \Pr A$
- Drug test table: Pr(fail | woman) = 1800/2000 = 18/20
- Random variable
  - $E[X] = \sum x\Pr(X=x)$
  - linearity: $E[X_1+X_2] = E[X_1]+E[X_2]$ (always)
  - $\mathrm{Var}(X) = E[(X-E X)^2] = E[X^2] - E[X]^2$
- Three dice: Pr(sum = 3) = 1/216


</details>

<details>
<summary>Hashing</summary>

- Goal: dictionary (insert / search / delete), Θ(|K|) space, O(1) average
- Direct addressing: slot k, fine only for a small universe
- Hash functions
  - integers: $h_{a,b}(x) = ((ax+b)\bmod p)\bmod m$, p prime ≥ u, random a ≠ 0, b
  - fixed-length arrays: sum of $h^i_{a,b}(x_i)$
  - strings: $h_{a,b}\!\left(\sum x_ic^i \bmod p\right)$
- Universal: $\Pr[h(x)=h(y)] \le \frac1m$ for x ≠ y (needs randomness)
- Chaining
  - insert at the list head: O(1)
  - search / delete: $O(1 + n/m)$ → O(1) if m = Ω(n)
  - preferred when deletes are frequent
- Linear probing (open addressing)
  - probe h(k), h(k)+1, …, wrap around
  - insert: first empty slot (else overflow)
  - search: until found or an empty slot
  - delete: mark "deleted" (search skips it, insert reuses it)
  - O(1) average if load α = n/m is constant; rehash after many deletes


</details>


</details>

<details>
<summary><b>8. Trees and priority queues (L13 trees, L14, L15)</b></summary>


<details>
<summary>Tree facts</summary>

- Tree ⇔ connected & |E| = |V|−1 ⇔ acyclic & |E| = |V|−1
- Proof of |E| = |V|−1: a leaf exists (no cycle); remove it, induct
- Rooted: parent, child, leaf, internal, ancestor, descendant
- Depth = root-to-node length
- height = max depth (one node: 0, empty: −1)


</details>

<details>
<summary>Representations</summary>

- Explicit: parent + child pointers, or parent / first child / next sibling
- Implicit array: children of i at 2i, 2i+1 (1-based)
- wastes space if unbalanced


</details>

<details>
<summary>BST</summary>

- Left subtree < node < right subtree
- Search: compare with the root, go left or right
- Insert: search, then attach at the leaf where it ends
- Delete
  - leaf → remove
  - one child → parent points to that child
  - two children → predecessor p (left once, then right all the way); replace x with p, delete p (≤ 1 child)
- All O(height): random inserts → O(log n) expected; sorted inserts → a path, Ω(n)


</details>

<details>
<summary>AVL</summary>

- Every node: |height(L) − height(R)| ≤ 1 → height O(log n)
- Violated → rotate
- all operations O(log n)
- search ≈ log₂ n + 0.25
- Tree sort: insert all, then n delete-mins → O(n log n), not in place


</details>

<details>
<summary>Heap (max)</summary>

- Every key ≥ its children
- priority queue (insert, remove-max)
- Remove-max
  - A[1] := A[n], n−1
  - Sift down: swap with the larger child while it's bigger
  - ≤ 2⌈log n⌉ comparisons
- Insert
  - New leaf A[n+1]
  - Sift up: swap with the parent while bigger
  - ≤ ⌈log n⌉ comparisons
- Useless for search


</details>

<details>
<summary>Heapsort</summary>

- (in place, O(n log n) worst)
- Build top-down: insert A[i+1] into heap A[1..i] → $\sum\lfloor\log i\rfloor = \Theta(n\log n)$
- Repeatedly swap A[1] with the last element, shrink, sift down


</details>


</details>

<details>
<summary><b>9. Graphs (L13, L17, L18, L19, L20, L21 §2)</b></summary>


<details>
<summary>Basics</summary>

- G = (V, E); directed = ordered pairs; simple ≤ $\binom n2$ edges
- Induced subgraph: all edges among the chosen vertices
- $\sum\deg v = 2|E|$ (each edge counted twice)
- Walk ⇒ path (cut out repeats)
- Bipartite: V splits into two independent sets
- complete bipartite has |V₁||V₂| edges
- Clique, independent set, complement
- Connected components = equivalence classes of "connected"


</details>

<details>
<summary>Representation</summary>

- Adjacency list: O(V+E) space, edge check O(deg) → sparse graphs
- Adjacency matrix: Θ(V²) space, edge check O(1) → dense graphs


</details>

<details>
<summary>DFS</summary>

- Mark v, pre-work, recurse on each unmarked neighbor, post-work
- O(V+E) (each edge looked at twice)
- Theorem: G connected ⇒ everything gets marked
  - Proof by contradiction: some unmarked u is adjacent to a marked v, but v's DFS looks at all its neighbors
  - Use: connectivity check (count marked = n)
- Main property: every non-tree edge joins an ancestor and a descendant (no cross edges)
  - Proof: v visited before u; u is v's neighbor, so u is visited before v finishes → descendant


</details>

<details>
<summary>BFS</summary>

- Queue; level[x] = level[w] + 1
- O(V+E)
- Tree path from the root = shortest path (induction on level)
- Main property: non-tree edges join levels differing by ≤ 1


</details>

<details>
<summary>Topological sort (DAG)</summary>

- A DAG has an in-degree-0 vertex (otherwise walk backwards forever → cycle)
- Label it, remove it, induct
- Implementation: in-degrees, queue of 0s, decrement out-neighbors
- O(V+E)


</details>

<details>
<summary>Shortest paths, DAG</summary>

- Topo order; for each vertex in order, relax its incoming edges
- Induction: know the first n−1 in topo order → last one = min over edges in
- O(V+E), negative edges fine


</details>

<details>
<summary>Dijkstra</summary>

- (weights ≥ 0, greedy)
- Hypothesis: know the k closest vertices and their distances
- Next closest w: its shortest path only uses known vertices → min over edges (u in set, z out) of SP[u] + len(u, z)
- Loop: mark the unmarked vertex with the smallest SP, relax its edges to unmarked vertices
- Heap + position array → O((V+E) log V)
- Breaks with negative edges


</details>

<details>
<summary>Bellman-Ford</summary>

- |V|−1 rounds, each relaxes every edge
- O(VE)
- Hypothesis: after i rounds, SP[u] ≤ shortest path using ≤ i edges
  - Proof: last vertex w before u; v→w uses ≤ i−1 edges → known; round i relaxes (w, u)
- No negative cycle → shortest paths have ≤ |V|−1 edges → done
- Extra round still relaxes ⇒ negative cycle


</details>

<details>
<summary>Floyd-Warshall</summary>

- (all pairs)
- for m, for x, for y: weight[x,y] = min(weight[x,y], weight[x,m] + weight[m,y])
- O(V³)
- Hypothesis: know shortest paths whose interior vertices are all ≤ m
  - A best path uses $v_m$ at most once; both halves only use vertices < m
- vs Dijkstra V times: O(VE log V), better for sparse


</details>

<details>
<summary>Prim (MST)</summary>

- Grow from any vertex; add the cheapest edge leaving the tree
- Same as Dijkstra with SE[v] (cheapest edge to the tree) → O((V+E) log V)
- Hypothesis: some optimal tree contains the first k edges
  - Add the (k+1)-th edge (u, v) to OPT → a cycle
  - The cycle crosses the cut again at (u′, v′), with w(u′, v′) ≥ w(u, v)
  - Swap → still a tree, no more expensive, shares k+1 edges
- Directed version is NP-complete


</details>


</details>

<details>
<summary><b>10. Algorithm paradigms and hardness (L16, L21 §3, L22–L25)</b></summary>


<details>
<summary>Paradigms</summary>

- Divide and conquer: split, recurse, combine → Master theorem
- Backtracking: build candidates, abandon dead ends
- usually exponential
- Greedy: locally best choice, never reconsidered
  - Coin counterexample: coins 25, 10, 4, make 41 → greedy 25 + 10 + 4 fails; 25 + 4·4 works
- DP: backtracking that solves each subproblem once (store in a table)


</details>

<details>
<summary>Subset sum</summary>

- (sizes sᵢ, target k)
- Greedy (largest first) fails: k = 13, sizes 6, 5, 4, 3 → greedy 6+5 stuck; 6+4+3 works
- Backtracking: BF(n, k) = BF(n−1, k) OR BF(n−1, k−sₙ) → Ω(2ⁿ)
- DP: same recurrence, n×k table → O(nk); a flag per entry recovers the subset


</details>

<details>
<summary>LCS</summary>

- 0 if i = 0 or j = 0
- aᵢ = bⱼ → LCS(i−1, j−1) + 1
- else → max(LCS(i, j−1), LCS(i−1, j))
- O(nm) vs exponential


</details>

<details>
<summary>Independent set in a tree</summary>

- leaf → 1
- else IS(i) = max(Σ IS(children), 1 + Σ IS(grandchildren))
- O(n)


</details>

<details>
<summary>Bin packing, First-Fit</summary>

- Put each item in the first bin with room, else open a new one
- Theorem: ≤ 2·OPT + 1
  - No two bins can be ≤ half full (the later one's items would have fit earlier)
  - Pair up bins: each pair holds > 1 → $\frac{b-1}2 \le \sum x_i \le$ OPT


</details>

<details>
<summary>P vs NP</summary>

- Decision problems (YES/NO); optimization via binary search
- P: poly time
- EXP: $2^{\text{poly}}$
- NP: certificate verifiable in poly time (3-coloring: check ≤ 3 colors and every edge)
- P ⊆ NP; P = NP open


</details>

<details>
<summary>Reductions</summary>

- A ≤ B: poly transform, YES ⇔ YES, output size poly
- B in P ⇒ A in P
- transitive
- NP-hard: every NP problem reduces to it
- NPC = NP-hard and in NP
- To show X is NPC
  - **1.** X ∈ NP
  - **2.** known NPC problem → X


</details>

<details>
<summary>SAT</summary>

- CNF satisfiable? NPC (Cook)
- backtracking O(2ⁿn)
- **3-SAT is NPC** (from SAT), per clause with k literals
  - k = 3: keep
  - k = 2: $(x_1+x_2+z)(x_1+x_2+\bar z)$
  - k = 1: 4 clauses with new y, z in all sign combinations
  - k ≥ 4: chain with new y's
    - $(x_1+x_2+y_1)(\bar y_1+x_3+y_2)\cdots(\bar y_{k-3}+x_{k-1}+x_k)$
    - xᵢ true → set y₁..y_{i−2} = 1, the rest 0


</details>

<details>
<summary>Clique is NPC</summary>

- (from 3-SAT)
- In NP: check all pairs, O(|C|²)
- Build: one column of 3 vertices per clause
  - no edges inside a column
  - edges between columns except x and x̄
  - k = m (number of clauses)
- Satisfiable → pick a true literal per clause → clique of size m
- Clique of size m → one vertex per column, set those true; no x–x̄ edge → consistent


</details>

<details>
<summary>Vertex cover is NPC</summary>

- (from Clique)
- In NP: check every edge, O(V+E)
- Build the complement $\bar G$, target n − k
- C clique in G ⇔ V∖C is a vertex cover of $\bar G$
- O(V²) to build


</details>

<details>
<summary>More NPC problems</summary>

- Independent set (from Clique)
- Dominating set (from VC)
- Hamiltonian cycle / path (from VC)
- Set cover (from VC)
- Bin packing, knapsack, coloring
- Handle with backtracking (exact) or approximation (poly)


</details>

<details>
<summary>Parallel (L24)</summary>

- Speed-up $S(p) = T(n,1)/T(n,p)$; perfect if = p
- k× fewer processors → k× slower (one simulates k)
- Models: shared memory, interconnection network (distributed)
- Max: tournament, ⌈log n⌉ rounds, ⌊n/2⌋ processors
- Prefix products (associative ·)
  - Solve both halves recursively
  - PR(1, m) for m > n/2 = PR(1, n/2)
  - PR(n/2+1, m)
  - O(log n) with n processors


</details>

<details>
<summary>MapReduce (L25)</summary>

- map(val) → (key, val) pairs
- shuffle groups by key
- reduce(key, vals[]) → output
- Word count: emit (term, 1); reduce sums
- Search: emit lines that match; reduce outputs them
- Sort: order-preserving hash (x ≤ y ⇒ h(x) ≤ h(y)) to reducers
- BFS: emit (neighbor, D+1); reduce takes the min
- multi-round
- Combine (local pre-reduce, saves network)
- partition (splits keys among reducers)


</details>


</details>
