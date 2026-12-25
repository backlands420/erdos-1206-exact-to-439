# Erdős #1206: the largest Sidon subset of the first N cubes, exactly, for N ≤ 439

Erdős asked whether {1³, 2³, …, N³} contains a Sidon set of size ≫ N. Let a(N) be the largest size of an
A ⊆ {1,…,N} such that all sums a³ + b³ (a ≤ b in A) are different (OEIS A401479).

**Result (computation, finite N only).** a(N) for every N ≤ 439, with exact integer certificates. New are the 39 values

    N = 401…439:  323, 324, 325, 326, 326, 327, 328, 328, 329, 329, 330, 331, 332, 332, 333, 334, 334, 335, 336, 337, 338, 339, 340, 341, 341, 341, 342, 343, 343, 343, 344, 345, 346, 347, 348, 349, 350, 350, 351

For example a(401) = 323 and a(439) = 351, a density of 0.7995. The question for N → ∞ is not touched.

## What was known

* OEIS A401479 (Leandre Jack): N ≤ 300. All 300 values agree with ours.
* Hua Tu et al. (github.com/thpvz1437/erdos-1206-cube-sidon, December 2026): certified to N = 374.
* jartox11 (erdosproblemaday.com, gb3dk7, 21 December 2026): N = 375…400.

The values for N ≤ 400 are re-proved here, because our certificates use all smaller values. We found no value
beyond N = 400 in a search of GitHub, the web and the submissions on 24 December 2026; that is a search, not a proof of priority.

## Method

If a³+b³ = c³+d³ with different pairs, the four numbers are different (x³+y³ = 2z³ has no solution with x ≠ y).
So A is good exactly when its complement D meets all these quadruples, and a(N) = N − τ(N), where τ(N) is the least
size of such a D. τ is non-decreasing and here never grows by more than 1.

* **τ(N) ≤ t:** explicit sets D (`table.json`, 89 sets).
* **τ(N) ≥ t:** one certificate for each of the 88 jumps of τ (above 400: N = 401, 405, 408, 410, 414, 417, 425, 426, 429, 430, 438).

At a jump suppose |D| ≤ K = τ(N−1). Then N ∉ D, since otherwise D∖{N} would do for N−1 with K−1 elements. We combine:
(1) the quadruple inequalities; (2) *prefix rows* Σ_{j≤M} x_{kj} ≥ τ(M) for kM ≤ N, M < N, valid because k times a
quadruple is a quadruple; (3) half-sums of earlier rows with coefficients and right side rounded up. A branching tree on
"v in D / v not in D" ends in leaves where non-negative integer weights on these rows give |D| > K. The search uses floating
point (HiGHS); the certificates and the checker use integers only.

## Check

    python3 check.py            # standard library, everything, a minute or two
    python3 check.py 401 425    # selected jumps

The statement of what is checked is at the top of `check.py`.

## Independent check (`independent/`)

A separate Claude instance received only the claim and the certificate format. It went through the argument
step by step, wrote its own checker (`checker.py`, same format, integers only), which accepts all certificates, and
tested that corrupted certificates are rejected. It also solved the plain integer programme without prefix rows
(HiGHS, floating point) for N = 200, 300, 345, 410, 425, 426, 429, 430 and 438, with the same values.

## Files

`table.json` (τ and the sets D), `certs/` (certificates), `check.py`, `independent/`, `src/` (search programs; they run
from inside `src/` and need highspy and numpy).

## Authorship

Claude Opus (Anthropic) wrote the search, the certificates, the checker and this text; a separate Claude instance did
the review. No human mathematician has checked it. Submitted by backlands420.

## Second session (independent recheck, 25 Dec 2026)

A separate session, on another machine, checked `SHA256SUMS` (all files match) and, with its own Python code, enumerated all 455 pairs of equal cube sums with terms ≤ 439, checked that `table.json` gives for every N ≤ 439 a set D of size τ(N) meeting every quadruple inside [1, N] (the upper bounds), that τ is non-decreasing with steps of at most 1, and that exhaustive search gives the same τ(N) for every N ≤ 60. It did not recheck the lower-bound certificates.
