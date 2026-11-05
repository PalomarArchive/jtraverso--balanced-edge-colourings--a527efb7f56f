# Balanced edge colourings in Lean 4

Author and maintainer: **Juan Pablo Traverso Gianini**. Licence: Apache-2.0 (see `LICENSE`).

A Lean 4 / Mathlib formalization of four results of P. N. Balister, A. V. Kostochka, H. Li and
R. H. Schelp, *Balanced edge colorings*, J. Combin. Theory Ser. B 90 (2004) 3–20
([doi:10.1016/S0095-8956(03)00073-X](https://doi.org/10.1016/S0095-8956(03)00073-X)).

| Lean | Statement |
|---|---|
| `BklsPalomar.theorem1` | **Theorem 1.** In a `k`-edge-colouring of least cost `Σ_S n_S²` (`n_S` = number of vertices with palette `S`), palettes of the same size are used numbers of times differing by at most two. |
| `BklsPalomar.theorem6` | **Theorem 6.** A proper 3-edge-colouring can be replaced by a proper 4-edge-colouring in which distinct vertices with the same key see different colour sets, if two distinct vertices with equal key, degree and colour set have degree 3 and no three distinct vertices of degree 3 share a key. |
| `BklsPalomar.theorem10` | **Theorem 10 (part 2).** If `3 ≤ k`, `Δ(G) ≤ k`, `n_0, n_1, n_2 ≤ 1`, `n_3, n_4, n_k ≤ 2`, `n_{k−1} ≤ k + 1` and `n_d ≤ (d−4)/(d−3) · min(2 C(k−3, d−3), C(k, d)) − 2` for `5 ≤ d ≤ k − 2` (`n_d` = number of vertices of degree `d`), then `G` has a strong edge colouring with `k + 1` colours. |
| `BklsPalomar.corollary12` | **Corollary 12.** If `Δ(G) ≥ √(2n) + 4`, `δ(G) ≥ 5` and `k` is least with `n_d ≤ C(k, d)` for all `d`, then `k ≤ χ'_s(G) ≤ k + 1`. |

An edge colouring with `k` colours is a colouring `C : G.lineGraph.Coloring (Fin k)`; the palette of a
vertex is the set of colours of its edges; `C` is strong (vertex-distinguishing) if distinct
vertices have distinct palettes.

## The proof (directory `Bkls/`)

- `Ends`, `Rank`, `Swap`, `Swap2`, `Lemma2`, `Theorem1`: simultaneous Kempe swaps on a component of
  the graph `J ∪ K` of path ends; Lemma 2 and Theorem 1.
- `Cycle*`, `Lemma3`, `Comp`, `L3L`, `CycleAdj`, `Cor4a`, `Cor4`: Lemma 3 (recolouring cycles and
  paths with 3 colours separating matched pairs) and Corollary 4.
- `HexTable`, `Hexagon`: Lemma 5, a kernel-checked table of witnesses for the hexagon with pendant
  edges. `T6a`–`T6h`, `TwoCol`: Theorem 6.
- `LP7`, `Moves`, `Rec`, `L7a`, `L7b`: Lemma 7. The linear-programming bound is proved with
  explicit dual weights; an improvement onto an empty square, not treated in the article, is
  matched with the reverse worsening.
- `SwapX`, `L8a`–`L8e`: Lemma 8 (swaps along `J ∪ J' ∪ K` paths).
- `L9a`–`L9e`: Lemma 9 (part 2), in three stages.
- `SVizing`: at most two vertices of maximum degree give class one, from Vizing's adjacency lemma.
- `Thm10a`, `Thm10b`, `Cor12`: Theorem 10 (part 2) and Corollary 12.

Not formalized: part 1 of Lemma 9 and Theorem 10, Corollary 11, and Section 5.

## Dependencies

Mathlib (`v4.35.0-rc3`) and
[jtraverso/plantholt-overfull-criterion](https://github.com/jtraverso/plantholt-overfull-criterion)
@ `f890094` (line-graph colourings and partial edge colourings, `Balanced/`), which brings
[jtraverso/overfull-critical-graphs](https://github.com/jtraverso/overfull-critical-graphs)
(Vizing's adjacency lemma) and [jtraverso/vizing](https://github.com/jtraverso/vizing).

## Checking

```
lake build BklsChallenge BklsSolution
```

`BklsChallenge.lean` states the four theorems (with `sorry`) using only Mathlib; `BklsSolution.lean`
proves them. `comparator.json` lists the compared theorems and definitions.

## AI disclosure

The Lean development was written by an AI agent (Claude Opus 5.5 in Claude Code) under the
author's direction, and mechanically verified (no `sorry`; axioms `propext`, `Classical.choice`,
`Quot.sound`). The formalization is by a different author than the article; the article's
authors were not involved.
