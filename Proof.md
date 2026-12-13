# Proof: Exact Rational Lower Bound on the 3D Spherical-Window Number Variance of Stationary Point Processes (PC-1325)

## Theorem

Let $\Xi$ be any stationary point process in $\mathbb{R}^3$ of unit intensity with finite second moments of local counts on bounded sets, and let
$$C(\Xi) = \liminf_{T \to \infty} \frac{1}{T-1} \int_1^T \frac{\operatorname{Var}(\Xi(B_R))}{R^2}\,dR \in [0, \infty].$$
If $C(\Xi) < \infty$, then the limit exists and satisfies
$$C(\Xi) > 0.8045605379130650239895758.$$
(If $C(\Xi) = \infty$, the lower inequality holds trivially in $[0, \infty]$.) Neither periodicity, ergodicity, isotropy, nor an absolutely continuous structure factor or pair-correlation density is required. Moreover, let $L_*$ denote the supremum of $\frac{3}{4} - O(0)$ over all feasible $(E, O)$ with $O \in \operatorname{span}\{L_{2j+1}^{(1/2)}(2t) : 0 \le j \le 61\}$. Then $L_* < 0.80456053791306528$.

---

## 1. Centered Diffraction Measure and Ball-Indicator Identity

Write the reduced second-moment measure of $\Xi$ as $\gamma = \delta_0 + \alpha$, where $\alpha$ is the nonnegative reduced factorial second-moment measure (coincident distinct points, if present, contribute an atom at $0$ to $\alpha$). For any bounded sets $K$ and $A$ with $|A| > 0$, Cauchy–Schwarz gives
$$|A|\,\gamma(K + z) \le \mathbb{E}\bigl[\Xi(A)\,\Xi(A + K + z)\bigr],$$
which is uniform in $z \in \mathbb{R}^3$. Hence $\gamma$ is translation bounded, and $\Gamma = \gamma - dx$ is a tempered positive-definite distribution. By the Bochner–Schwartz theorem, its cycles-per-unit-length Fourier transform $S = \widehat{\Gamma}$ is a nonnegative tempered measure (the centered diffraction measure, obtained after subtracting the deterministic mean-density peak $dx$; note that for nonergodic processes $S$ may still carry spectral mass at $k = 0$, which is eliminated in Section 2). For every Schwartz test function $\varphi$,
$$\operatorname{Var}(\Xi(\varphi)) = \int_{\mathbb{R}^3} |\widehat{\varphi}(k)|^2\,dS(k).$$

To extend this identity to the ball indicator $\mathbf{1}_{B_R}$, take a nonnegative smooth compactly supported mollifier $\eta_\varepsilon$ ($\int \eta_\varepsilon = 1$) and set $\varphi_\varepsilon = \mathbf{1}_{B_R} * \eta_\varepsilon$. Since $\partial B_R$ has Lebesgue measure zero, $\mathbb{E}[\Xi(\partial B_R)] = 0$, so $\Xi(\varphi_\varepsilon) \to \Xi(B_R)$ almost surely; for $\varepsilon \le 1$, $0 \le \Xi(\varphi_\varepsilon) \le \Xi(B_{R+1}) \in L^2$, so convergence holds in $L^2$. On the spectral side, $|\widehat{\varphi}_\varepsilon(k)|^2 = |\widehat{\mathbf{1}_{B_R}}(k)|^2 |\widehat{\eta}(\varepsilon k)|^2$ with $|\widehat{\eta}| \le 1$ and $|\widehat{\eta}(\varepsilon k)| \to 1$. Fatou's lemma yields $S$-integrability of $|\widehat{\mathbf{1}_{B_R}}|^2$, and dominated convergence proves
$$V(R) := \operatorname{Var}(\Xi(B_R)) = \int_{\mathbb{R}^3} |\widehat{\mathbf{1}_{B_R}}(k)|^2\,dS(k).$$

---

## 2. Radius Averaging and Exact Spectral Formula

For $q = |k| > 0$,
$$\widehat{\mathbf{1}_{B_R}}(k) = \frac{\sin(2\pi q R) - 2\pi q R \cos(2\pi q R)}{2\pi^2 q^3}, \qquad \frac{|\widehat{\mathbf{1}_{B_R}}(k)|^2}{R^2} = \frac{1}{\pi^2 q^4}\left(\cos(2\pi q R) - \frac{\sin(2\pi q R)}{2\pi q R}\right)^2.$$
At $k = 0$, $|\widehat{\mathbf{1}_{B_R}}(0)|^2 / R^2 = (16\pi^2/9) R^4 \to \infty$, while for every $k \neq 0$, the average over $R \in [1, T]$ converges to $(2\pi^2 q^4)^{-1}$ as $T \to \infty$ and is uniformly bounded by $4/(\pi^2 q^4)$. By Tonelli's theorem and Fatou's lemma, $C(\Xi) < \infty$ forces $S(\{0\}) = 0$ and $\int_{k \neq 0} |k|^{-4}\,dS(k) < \infty$. Dominated convergence then establishes both existence of the limit and the unrestricted identity
$$C(\Xi) = \frac{1}{2\pi^2}\int_{k \neq 0} \frac{dS(k)}{|k|^4} = \frac{1}{2}\int_{k \neq 0} t_k^{-2}\,dS(k), \qquad t_k = \pi |k|^2.$$
(For a random translate of a periodic configuration, this reproduces the checker formula and Torquato, arXiv:1801.06924, Eq. (114) in the arXiv numbering.)

---

## 3. Rigorous Ewald Splitting

Write $t = \pi |x|^2$ and split
$$t_k^{-2} = \int_0^1 s e^{-s t_k}\,ds + e^{-t_k} B(t_k), \qquad B(t) = \frac{1 + t}{t^2}.$$
For any $\varepsilon \in (0, 1)$, the truncated mixture $\widehat{G}_\varepsilon(k) = \int_\varepsilon^1 s e^{-s t_k}\,ds$ is a Schwartz function with inverse Fourier transform
$$G_\varepsilon(x) = \int_\varepsilon^1 s^{-1/2} e^{-\pi |x|^2 / s}\,ds.$$
Applying the Schwartz covariance identity $\int G_\varepsilon\,d\alpha = \int \widehat{G}_\varepsilon\,dS + \widehat{G}_\varepsilon(0) - G_\varepsilon(0)$ and letting $\varepsilon \downarrow 0$ via monotone convergence separately on the nonnegative measures $\alpha$, $dx$, and $S$ yields
$$G(x) = \int_0^1 s^{-1/2} e^{-t / s}\,ds = e^{-t} \int_0^\infty (1 + v)^{-3/2} e^{-tv}\,dv = 2\bigl(e^{-t} - \sqrt{\pi t}\operatorname{erfc}(\sqrt{t})\bigr) = e^{-t} F_{3/2}(t),$$
where substituting $s = (1+v)^{-1}$ and using the Laplace representation of $F_{3/2}(t) = \Gamma(3/2)^{-1}\int_0^\infty u^{1/2} e^{-u}(t + u)^{-1}\,du$ gives the continuous extension $G(0) = F_{3/2}(0) = 2$, together with $\int_{\mathbb{R}^3} G(x)\,dx = 1/2$ and
$$C(\Xi) = \frac{3}{4} + \frac{1}{2}\int_{\mathbb{R}^3} G(x)\,d\alpha(x) + \frac{1}{2}\int_{k \neq 0} e^{-t_k} B(t_k)\,dS(k).$$

---

## 4. Gaussian–Laguerre Auxiliary Function and Stieltjes Minorant

Let $E(t) = \sum_{j=0}^{61} e_j L_{2j}^{(1/2)}(2t)$ and $O(t) = \sum_{j=0}^{61} o_j L_{2j+1}^{(1/2)}(2t)$, and define the Schwartz function
$$h(x) = e^{-t}\bigl(E(t) + O(t)\bigr).$$
Because $\mathcal{F}[e^{-\pi|x|^2} L_j^{(1/2)}(2\pi|x|^2)](k) = (-1)^j e^{-\pi|k|^2} L_j^{(1/2)}(2\pi|k|^2)$ in $\mathbb{R}^3$, we have $\widehat{h}(k) = e^{-t_k}(E(t_k) - O(t_k))$ and $\widehat{h}(0) - h(0) = -2 O(0)$.

If
$$F_{3/2}(t) - E(t) - O(t) \ge 0 \quad (\forall t \ge 0) \qquad \text{and} \qquad B(t) + E(t) - O(t) \ge 0 \quad (\forall t > 0),$$
then $G(x) \ge h(x)$ for all $x \in \mathbb{R}^3$ (including $x = 0$, covering any atom of $\alpha$ at the origin), $e^{-t_k} B(t_k) + \widehat{h}(k) \ge 0$ for $k \neq 0$, and the Schwartz covariance identity $\int h\,d\alpha = \int \widehat{h}\,dS - 2 O(0)$ yields
$$C(\Xi) \ge \frac{3}{4} - O(0) + \frac{1}{2}\int_{k \neq 0}\bigl(e^{-t_k} B(t_k) + \widehat{h}(k)\bigr)\,dS(k) \ge \frac{3}{4} - O(0).$$

To eliminate the transcendental error function completely, recall
$$F_\alpha(t) = \frac{1}{\Gamma(\alpha)}\int_0^\infty \frac{u^{\alpha - 1} e^{-u}}{t + u}\,du.$$
For any integer $n \ge 1$, define
$$D_\alpha(t) = \sum_{k=0}^n \binom{n}{k}(\alpha + k)_{n-k} t^k, \qquad N_\alpha(t) = \sum_{k=1}^n \bigl([t^k] D_\alpha\bigr) \sum_{j=0}^{k-1} (-1)^j (\alpha)_j t^{k-1-j}.$$
Because $D_\alpha(-u)$ is a nonzero scalar multiple of $L_n^{(\alpha-1)}(u)$, orthogonality against polynomials of degree $< n$ with respect to $d\mu_\alpha(u) = \Gamma(\alpha)^{-1} u^{\alpha-1} e^{-u}\,du$ gives the exact integral remainder identity
$$F_\alpha(t) - \frac{N_\alpha(t)}{D_\alpha(t)} = \frac{1}{D_\alpha(t)^2}\int_0^\infty \frac{D_\alpha(-u)^2}{t + u}\,d\mu_\alpha(u) > 0 \qquad \forall t > 0,$$
with $D_\alpha(t) > 0$ on $[0, \infty)$. At $\alpha = 3/2$, both $F_{3/2}(t)$ and $N_{3/2}(t)/D_{3/2}(t)$ extend continuously to $t = 0$ with $F_{3/2}(0) = 2 \ge N_{3/2}(0)/D_{3/2}(0)$. Thus certifying the two rational polynomial inequalities
$$N_{3/2}(t) - D_{3/2}(t)\bigl(E(t) + O(t)\bigr) \ge 0, \qquad 1 + t + t^2\bigl(E(t) - O(t)\bigr) \ge 0 \qquad (\forall t \ge 0)$$
suffices rigorously everywhere, including at $t = 0$.

---

## 5. Exact Rational Verification and Finite-Degree Ceiling

With $n = 30$ and the 31 positive rational nodes $r_1 < \dots < r_{31}$ in `nodes.json` ($H_3(t) = \prod_{i=1}^{31}(t - r_i)^2$), `verify_certificate.py` solves the decoupled $62 \times 62$ rational interpolation systems
$$E \equiv \frac{1}{2}\!\left(\frac{N_{3/2}}{D_{3/2}} - B\right), \qquad O \equiv \frac{1}{2}\!\left(\frac{N_{3/2}}{D_{3/2}} + B\right) \pmod{H_3}$$
in exact integer arithmetic (verified row-by-row via $AX = Db$), checks exact integer divisibility producing positive-scaled integer quotients $\widetilde{Q}_{\mathrm{dir}}$ (degree 91) and $\widetilde{Q}_{\mathrm{rec}}$ (degree 63), and verifies strict positivity of all 1,104 direct-space and 768 reciprocal-space Möbius coefficients across $[0,16], [16,32], \dots, [160,176], [176, \infty)$. The resulting exact rational lower bound satisfies
$$\frac{3}{4} - O(0) > 0.8045605379130650239895758.$$

For the finite-degree ceiling, summing the two feasibility inequalities gives $2 O(t) \le F_{3/2}(t) + B(t)$. For $i = 1,\dots,31$, define the 62 strictly positive rational quadrature points
$$s_{i,\pm} = r_i \pm 10^{-\max(3,\, 10 - \lfloor (i-1)/2 \rfloor)},$$
and solve for the 62 positive rational weights $w_\ell > 0$ satisfying $\sum_{\ell=1}^{62} w_\ell L_{2j+1}^{(1/2)}(2 s_\ell) = -L_{2j+1}^{(1/2)}(0)$ ($0 \le j \le 61$). Using the recurrence $F_\alpha(t) = (1 - \alpha F_{\alpha+1}(t))/t$ and the order-42 Stieltjes lower approximation $N_{5/2,42}/D_{5/2,42} < F_{5/2}$, the exact rational upper approximation $U_{3/2}(t) = \bigl(1 - \frac{3}{2} N_{5/2,42}(t)/D_{5/2,42}(t)\bigr)/t > F_{3/2}(t)$ gives
$$L_* \le \frac{3}{4} + \frac{1}{2}\sum_{\ell=1}^{62} w_\ell \bigl(U_{3/2}(s_\ell) + B(s_\ell)\bigr) < 0.80456053791306528,$$
within $2.551 \times 10^{-16}$ of our certified lower bound.
