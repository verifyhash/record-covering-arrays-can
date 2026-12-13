# New Upper Bounds for Covering Arrays $\mathrm{CAN}(4, k, 4)$ ($34 \le k \le 45$) and $\mathrm{CAN}(5, 15, 3)$

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25151758.svg)](https://doi.org/10.5281/zenodo.25151758)

This release provides **9 explicit, independently verified covering arrays** that establish **13 new best-known upper bounds** on covering array numbers $\mathrm{CAN}(t, k, v)$:

- **12 consecutive strength-4 quaternary parameters** $\mathrm{CAN}(4, k, 4)$ for $k \in \{34, 35, \dots, 45\}$ (reducing the best-known row counts by **9 to 46 rows** relative to the live December 13, 2026 `ca-tools` catalogue [2] and by **9 to 60 rows** relative to Colbourn's Covering Array Tables [1]).
- **1 strength-5 ternary parameter** $\mathrm{CAN}(5, 15, 3) \le 831$ (improving the published upper bound $842$ [1, 2, 5] by **11 rows** and improving the smallest previously archived explicit array of $864$ rows [2] by **33 rows**).

Every array is archived in plain space-separated integer format over $\{0, \dots, v - 1\}$, carries exact SHA-256 checksums, and is verified exhaustively across all **212,300,161** required $t$-tuples (**829,450** column $t$-subsets) by the standalone zero-dependency script [`verify_covering_arrays.py`](verify_covering_arrays.py).

> **Scope note:** These explicit arrays establish improved constructive upper bounds on $\mathrm{CAN}(t, k, v)$; no claim of global optimality is made. The best-known proven lower bounds in the December 13, 2026 `ca-tools` table [2] are $\mathrm{CAN}(4, k, 4) \ge 336$ ($34 \le k \le 45$) and $\mathrm{CAN}(5, 15, 3) \ge 405$.

## Summary of New Upper Bounds

| Array | Parameters $(t, k, v)$ | Explicit $N$ | Constant Rows | $\mathrm{AGL}(1, \mathbb{F}_v)$ | Colbourn Table (2024) | Live `ca-tools` Table (2026-12-13) | $\Delta$ vs. Live | $\Delta$ vs. Colbourn | Improved $k$ Range |
|---|---|---:|---:|:---:|---:|---:|---:|---:|---|
| [`CA(1120; 4, 36, 4)`](arrays/CA_1120_4_36_4.txt) | $(4, 36, 4)$ | **1120** | 4 | Yes | 1129 | 1129 | **-9** | **-9** | `k=34..36` |
| [`CA(1132; 4, 38, 4)`](arrays/CA_1132_4_38_4.txt) | $(4, 38, 4)$ | **1132** | 4 | Yes | 1170 | 1170 | **-38** | **-38** | `k=37..38` |
| [`CA(1156; 4, 39, 4)`](arrays/CA_1156_4_39_4.txt) | $(4, 39, 4)$ | **1156** | 4 | Yes | 1170 | 1170 | **-14** | **-14** | `k=39` |
| [`CA(1168; 4, 40, 4)`](arrays/CA_1168_4_40_4.txt) | $(4, 40, 4)$ | **1168** | 4 | Yes | 1198 | 1198 | **-30** | **-30** | `k=40` |
| [`CA(1180; 4, 42, 4)`](arrays/CA_1180_4_42_4.txt) | $(4, 42, 4)$ | **1180** | 4 | Yes | 1240 | 1218 | **-38** | **-60** | `k=41..42` |
| [`CA(1204; 4, 43, 4)`](arrays/CA_1204_4_43_4.txt) | $(4, 43, 4)$ | **1204** | 4 | Yes | 1250 | 1250 | **-46** | **-46** | `k=43` |
| [`CA(1216; 4, 44, 4)`](arrays/CA_1216_4_44_4.txt) | $(4, 44, 4)$ | **1216** | 4 | Yes | 1264 | 1262 | **-46** | **-48** | `k=44` |
| [`CA(1240; 4, 45, 4)`](arrays/CA_1240_4_45_4.txt) | $(4, 45, 4)$ | **1240** | 4 | Yes | 1264 | 1264 | **-24** | **-24** | `k=45` |
| [`CA(831; 5, 15, 3)`](arrays/CA_831_5_15_3.txt) | $(5, 15, 3)$ | **831** | 3 | Yes | 842 | 842 | **-11** | **-11** | `k=15` |

### Immediate Monotonicity Corollaries (Column Deletion)

Because deleting any column of a $\mathrm{CA}(N; t, k, v)$ yields a $\mathrm{CA}(N; t, k - 1, v)$ while preserving constant rows and $\mathrm{AGL}(1, \mathbb{F}_v)$ invariance, the 9 explicit arrays directly yield the following 13 improved upper bounds relative to both the November 2024 snapshot of Colbourn's tables [1] and the live December 13, 2026 `ca-tools` catalogue [2]:

- $\mathrm{CAN}(4, 34, 4) \le 1120$, $\mathrm{CAN}(4, 35, 4) \le 1120$, $\mathrm{CAN}(4, 36, 4) \le 1120$ (previous best: $1129$ [1, 2, 4]; $\Delta = -9$)
- $\mathrm{CAN}(4, 37, 4) \le 1132$, $\mathrm{CAN}(4, 38, 4) \le 1132$ (previous best: $1170$, inherited from $\mathrm{CAN}(4, 39, 4) \le 1170$ [1, 2, 3, 4]; $\Delta = -38$)
- $\mathrm{CAN}(4, 39, 4) \le 1156$ (previous best: $1170$ [1, 2, 4]; $\Delta = -14$)
- $\mathrm{CAN}(4, 40, 4) \le 1168$ (previous best: $1198$ [1, 2, 4]; $\Delta = -30$)
- $\mathrm{CAN}(4, 41, 4) \le 1180$ (previous best: $1218$ in `ca-tools` [2], $1225$ in Colbourn [1]; $\Delta = -38$ vs. live, $-45$ vs. Colbourn)
- $\mathrm{CAN}(4, 42, 4) \le 1180$ (previous best: $1218$ in `ca-tools` [2], $1240$ in Colbourn [1]; $\Delta = -38$ vs. live, $-60$ vs. Colbourn)
- $\mathrm{CAN}(4, 43, 4) \le 1204$ (previous best: $1250$ [1, 2, 4]; $\Delta = -46$)
- $\mathrm{CAN}(4, 44, 4) \le 1216$ (previous best: $1262$ in `ca-tools` [2], $1264$ in Colbourn [1]; $\Delta = -46$ vs. live, $-48$ vs. Colbourn)
- $\mathrm{CAN}(4, 45, 4) \le 1240$ (previous best: $1264$ [1, 2, 4]; $\Delta = -24$)
- $\mathrm{CAN}(5, 15, 3) \le 831$ (previous best: $842$ [1, 2, 5]; smallest previously archived explicit array in `ca-tools`: $864$ [2]; $\Delta = -11$ vs. bound, $-33$ vs. explicit array)

## Intrinsic Algebraic Properties

Every array $A \in \mathbb{F}_v^{N \times k}$ in this archive satisfies the following exact structural invariants (all checked programmatically by [`verify_covering_arrays.py`](verify_covering_arrays.py)):

1. **Exact strength-$t$ coverage:** For every $t$-subset of columns $\{c_1, \dots, c_t\} \subseteq \{0, \dots, k - 1\}$, the projected $N \times t$ subarray contains every tuple in $\mathbb{F}_v^t$ at least once.
2. **Global affine invariance under $\mathrm{AGL}(1, \mathbb{F}_v)$:** Identifying the alphabet $\{0, \dots, v - 1\}$ with $\mathbb{F}_3$ (for $v = 3$) or $\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$ with $0 \leftrightarrow 0, 1 \leftrightarrow 1, 2 \leftrightarrow x, 3 \leftrightarrow x + 1$ (for $v = 4$), the row set of $A$ is closed under every global affine map $r \mapsto a \cdot r + b$ ($a \in \mathbb{F}_v^\times$, $b \in \mathbb{F}_v$).
3. **Full constant-row multiplicity:** Every array contains all $v$ constant rows $(c, c, \dots, c)$ for $c \in \mathbb{F}_v$, and zero duplicate rows. Consequently, the row count always satisfies $N \equiv v \pmod{v(v - 1)}$ (i.e., $N \equiv 4 \pmod{12}$ for $v = 4$ and $N \equiv 3 \pmod{6}$ for $v = 3$), making these arrays directly usable in recursive and product constructions that exploit $v$ constant rows.

## Independent Verification

Run the zero-dependency Python 3 verifier from the repository root:

```bash
python3 verify_covering_arrays.py
sha256sum -c SHA256SUMS
```

The verifier checks SHA-256 digests, dimensions, symbol ranges, uniqueness of rows, exact constant-row counts, $\mathrm{AGL}(1, \mathbb{F}_v)$ closure, exhaustive coverage over all $\binom{k}{t} v^t$ required $t$-tuples, and mandatory negative (must-fail) mutation controls confirming that removing a single non-constant $\mathrm{AGL}(1, \mathbb{F}_v)$ orbit breaks strength-$t$ coverage.

## Repository Contents

- `arrays/CA_<N>_<t>_<k>_<v>.txt`: 9 explicit covering arrays (one row per line, space-separated symbols in `0..v-1`).
- `arrays/index.json`: Machine-readable catalogue of parameters, verified invariants, baseline comparisons, and SHA-256 digests.
- `verify_covering_arrays.py`: Standalone zero-dependency exhaustive verifier and mutation test.
- `SHA256SUMS`, `CITATION.cff`, `.zenodo.json`, `LICENSE`.

## References

1. C. J. Colbourn, *Covering Array Tables for $t = 2, 3, 4, 5, 6$*, Arizona State University (`catable.html`, November 2024 snapshot archived in `chrispbsmolen/ca-tools` and `ugroempi/CAs`).
2. C. Smolen, *Covering Array Tools (`ca-tools` / `coveringarraytools.org`)*, live verified covering array catalogue (`table/ca_frame.csv` and `table/lower_bounds.csv`, checked 2026-12-13; including the 2026-12-08 entries for $\mathrm{CA}(1218; 4, 42, 4)$ and $\mathrm{CA}(1262; 4, 44, 4)$).
3. G. B. Sherwood, S. S. Martirosyan, and C. J. Colbourn, *"Covering Arrays of Higher Strength from Permutation Vectors"*, Journal of Combinatorial Designs 14(3) (2006), 202–213, DOI: `10.1002/jcd.20067`.
4. I. Izquierdo-Marquez, J. Torres-Jimenez, B. Acevedo-Juarez, and H. Avila-George, *"A greedy-metaheuristic 3-stage approach to construct covering arrays"*, Information Sciences 460–461 (2018), 172–189, DOI: `10.1016/j.ins.2018.05.047`.
5. J. Torres-Jimenez and I. Izquierdo-Marquez, *Mathematical Problems in Engineering* 2018 (2018), Article ID 1860673, DOI: `10.1155/2018/1860673` (covering perfect hash family upper bound `CPHF 3-stage (TJ-IM)` for $\mathrm{CAN}(5, 15, 3) \le 842$, as recorded in [1, 2]).

<!-- VERIFYHASH_PRIOR_ART_START -->
## Live Prior-Art Verification

- **Verified (UTC):** `2026-12-13T11:05:35Z`
- **Strongest Prior Published Record Checked:** The live ca-tools table (chrispbsmolen/ca-tools, table/ca_frame.csv, generated 2026-12-13) gives the best-known values. For CAN(4,k,4): 1129 for k≤36 (CPHF 3-stage, IM-TJ-AJ-AG 2018); 1170 for k=37–39; 1198 for k=40; 1218 for k=41–42 (Bai Xundi post-opt, entered 2026-12-08); 1250 for k=43; 1262 for k=44 (vandergalien, 2026-12-08); 1264 for k=45 (inherited from the k=50 entry). For CAN(5,15,3): 842 (CPHF 3-stage, TJ-IM), and the smallest archived explicit array is CA(864;5,16,3). I found no open or merged PR and no 2025–2026 preprint that ties or beats any of the 13 claimed bounds.
- **Live External Sources Checked:**
  - https://github.com/chrispbsmolen/ca-tools (table/ca_frame.csv fetched live via GitHub API, generated 2026-12-13)
  - https://github.com/chrispbsmolen/ca-tools/pull/225 (Li Haoqian, merged 2026-12-09; no (4,k,4) k>=34 or (5,15,3) entries)
  - https://github.com/chrispbsmolen/ca-tools/pull/87 (laverdi-2026-11; no overlapping parameters)
  - https://github.com/chrispbsmolen/ca-tools/pull/255 (open PR, CA(380;4,39,3), different v)
  - https://math.nist.gov/coveringarrays/ipof/tables/table.4.4.html
  - https://math.nist.gov/coveringarrays/ipof/tables/table.5.3.html
  - https://arxiv.org/abs/1509.03547 (Maity-Akhtar-Chandrasekharan-Colbourn, strength-4 v=3)
  - https://arxiv.org/pdf/2510.13122 (strength-4 from Möbius planes, odd q only)
<!-- VERIFYHASH_PRIOR_ART_END -->
