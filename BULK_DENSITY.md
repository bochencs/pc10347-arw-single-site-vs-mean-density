# Single-Site Versus Mean Sleeper Density in Wired Activated Random Walk (PC-10347)

Use the finite graph theorems in [MONOTONICITY](MONOTONICITY.md) and the product estimate in [EXHAUSTIONS](EXHAUSTIONS.md). Fix any dimension \(d\ge1\) and \(0<\lambda<\infty\). Use rate-one simple symmetric walks with killing at the first exit on finite subsets of \(\mathbb Z^d\). Write \(\pi_V\) for the finite stationary sleeper law. Write \(\nu\) for the local limit along centered cubes.

## 1. Arbitrary exhaustions and the bulk density

First, [EXHAUSTIONS](EXHAUSTIONS.md) §4 proves that every increasing exhaustion gives this same \(\nu\). The sets may be disconnected. For PC-10347, put \(Q_m=[-m,m]^d\cap\mathbb Z^d\), \(\rho_m=\pi_{Q_m}(\eta_0=1)\) and \(\rho=\nu(\eta_0=1)\). Then \(\rho_m\uparrow\rho\). For any finite \(V\) and \(x+Q_m\subseteq V\),
\[
                \rho_m\le \pi_V(\eta_x=1)\le \rho.
\]
The first comparison follows by translation and inclusion. For the second, take arbitrarily large cubes containing \(V\). For every fixed \(m\), the fraction of \(x\in V\) where the first comparison need not hold tends to zero along any sequence with boundary-to-volume ratio tending to zero. Indeed these sites are within distance \(dm\) of the vertex boundary. The mean sleeper fraction therefore tends to \(\rho\), which proves the asserted equality with the central-site limit.

In fact the fraction converges in \(L^2\). The average of \(\nu\) on \(V\) has variance tending to zero by mixing. For each fixed distance bound \(b\), at most \(|V|(2b+1)^d\) pairs have sup distance at most \(b\). All remaining covariances tend to zero uniformly as \(b\) grows. Couple \(\pi_V\) below \(\nu|_V\) by stochastic order. The expectation of the absolute difference of their fractions equals the difference of their expectations, which tends to zero. The difference is bounded by one.
