# The diagonal Lin–Frankl–Wu cross-intersection conjecture

*Student W · December 2026*

[Read paper (PDF)](Diagonal_Cross_Intersection.pdf)

## Two clubs

Imagine two clubs, each forming a collection of three-person teams. Every team from one club must share at least one person with every team from the other. Yet no set of fewer than three people may meet every team of either club. How large can the product of the numbers of teams be?

Take a distinguished person $x$ and two systems of disjoint teams, all avoiding $x$:

| | $B_1$ | $B_2$ | In the $A$-block only |
| :--- | :---: | :---: | :---: |
| $A_1$ | $a$ | $b$ | $c$ |
| $A_2$ | $d$ | $e$ | $f$ |
| In the $B$-block only | $g$ | $h$ | |

Thus $A_1=\{a,b,c\}$, $A_2=\{d,e,f\}$, $B_1=\{a,d,g\}$ and $B_2=\{b,e,h\}$. Each $A_i$ meets each $B_j$.

The first club consists of $B_1,B_2$ and all teams formed by choosing $x$, one person from $A_1$ and one from $A_2$. The second club exchanges the two block systems. Each has $3^2+2=11$ teams, giving product $11\times 11=121$.

Teams containing $x$ meet there, meet the opposite exceptional teams by their choice of representatives, and the exceptional teams on opposite sides meet by construction. A pair containing $x$ cannot meet both disjoint exceptional teams of either club. A pair avoiding $x$ cannot exhaust any three-person block, so a team containing $x$ can be chosen to miss the pair. Every opposite team is itself a three-person cover; hence both covering numbers are exactly three.

The distinguished person belongs to nine teams in each club, not all eleven. Lin, Frankl and Wu proved that 121 is optimal at rank three. Must every maximizing pair at every rank have this structure?

## The theorem

For every integer $k\ge 2$, let two nonempty simple families of $k$-element sets on an arbitrary finite ground set be cross-intersecting, each with covering number $k$. The maximum product is

$$
m(k,k)=(k^{k-1}+k-1)^2.
$$

Equality holds exactly in the Lin–Frankl–Wu block construction: two cross-intersecting matchings of $k-1$ disjoint $k$-sets avoiding a common vertex, with each family consisting of one matching and every set formed by adjoining the common vertex to a choice of one representative from each block of the opposite matching. Both families then have size $k^{k-1}+k-1$. There are exactly $k$ isomorphism classes on the used support, even allowing exchange of the families.

In [their original paper](https://arxiv.org/abs/2606.01817v1), Long Lin, Peter Frankl and Hehui Wu posed Conjecture 7.1, gave the attaining construction, and proved the formula for sufficiently large ranks and for $k=2,3$, including the common-center structure in the sufficiently-large-rank proof and the equality types at ranks two and three. This paper completes the diagonal conjecture and its uniform equality classification, building on their monotone first-hit encoding and concentration strategy. It develops a refined two-hit bound, ordered-block and coupled prefix-mass recurrences, and an anchored residual-family recurrence to treat the remaining ranks.

## Computations

The proof is computer-assisted. Combinatorial arguments reduce the finite-rank cases on arbitrary finite ground sets to exact enumeration of marked graphs, recurrences and numerical comparisons, rather than an exhaustive search over hypergraphs on ground sets of prescribed size. The analytic induction covers all ranks from 256 onward.

The [computational companion](https://github.com/studentw-afk/diagonal-cross-intersection/releases) (`Student_W_Diagonal_Primary_Certificates_20261202.zip`) contains the nine original certificate files. Extract it and, with Python 3.10 or later, NumPy and a C++17 compiler named `c++`, run from the extracted directory:

```sh
python3 -B certificates/verify.py
```

The expected final line is `PASS. All five stages reproduced expected.txt.` Appendix A of the paper explains the mathematical reductions and rank coverage.

---

Please cite the manuscript title, Student W and the edition consulted.

The original manuscript text is available under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), to the extent Student W holds the relevant rights. The manuscript license does not apply to the computational companion; no separate software redistribution license is specified.
