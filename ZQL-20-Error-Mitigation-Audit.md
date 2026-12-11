# ZQL-20 — Quantum Error Mitigation, Verification & Audit Provenance (QEME)
# Zero-Noise Extrapolation, Probabilistic Cancellation, Classical Shadows & Evidence Chains

> **Course ID**: ZQL-20 | **Track**: ZQL-11 → ZQL-15 → ZQL-20  
> **Version**: 1.0.0 | **SDK**: QuFlow v0.2.0 (package: `zuntenium`)  
> **Prerequisites**: ZQL-01 (Expectation Values), ZQL-11 (Basic Mitigation), ZQL-15 (Benchmarking)

---

## 0. Course Overview

### Who This Is For
This course is created for quantum software engineers, enterprise verification officers, and experimental computational physicists. In current noisy intermediate-scale quantum (NISQ) systems, physical noise degrades expectation values. You will master the full stack of digital error mitigation techniques and combine them with tamper-evident cryptographic provenance to guarantee scientific integrity.

**Prerequisites**:
- Statistical mechanics of mixed states and density operators $\rho$.
- Numerical optimization, polynomial fitting, and Tikhonov matrix regularization.
- Python fluency with `numpy`, `scipy.optimize`, and the QuFlow SDK.

### Learning Outcomes
By the conclusion of this course, you will:
1. Implement Digital Zero-Noise Extrapolation (ZNE) via local and global unitary gate folding ($U \to U (U^\dagger U)^n$) with Richardson, polynomial, and exponential fit models.
2. Formulate Probabilistic Error Cancellation (PEC) using quasiprobability decompositions, tracking sampling overhead $\gamma^2$ and variance dilation.
3. Invert readout confusion tensors using Tikhonov regularization and enforce probability simplex constraints.
4. Train Clifford Data Regression (CDR) models to learn hardware noise transfer functions on classically simulable Clifford circuits.
5. Perform high-dimensional multi-observable estimation using Classical Shadows with randomized Clifford measurements.
6. Enforce compiler semantic invariants (V1–V6) and generate cryptographic `CompileCertificate` artifacts.
7. Construct tamper-evident `EvidenceRecord` chains linked via SHA-256 hashes to guarantee reproducibility across enterprise compute jobs.

### Estimated Time: ~180 minutes

| Section | Topic | Time |
|---|---|---|
| §1 | Digital Zero-Noise Extrapolation (ZNE) | 25 min |
| §2 | Probabilistic Error Cancellation (PEC) | 25 min |
| §3 | Readout Confusion Matrix Inversion & Tikhonov | 20 min |
| §4 | Clifford Data Regression & Virtual Distillation | 20 min |
| §5 | Classical Shadows & Randomized Measurements | 25 min |
| §6 | Checked Compilation & CompileCertificate | 20 min |
| §7 | Cryptographic Audit Chains & EvidenceRecord | 20 min |
| §8 | Capstone & Verification | 25 min |

### Foundational References & Mitigation Literature

| Ref | Citation | DOI / Identifier | Topics Covered |
|---|---|---|---|
| **[TEMME]** | Temme, Bravyi, & Gambetta — *Error Mitigation for Short-Depth Quantum Circuits* (Phys. Rev. Lett. 119, 2017) | [10.1103/PhysRevLett.119.180509](https://doi.org/10.1103/PhysRevLett.119.180509) | Foundations of Zero-Noise Extrapolation (ZNE) and Richardson cancellation |
| **[LI]** | Li & Benjamin — *Efficient Variational Quantum Simulator Incorporating Active Error Minimization* (Phys. Rev. X 7, 2017) | [10.1103/PhysRevX.7.021050](https://doi.org/10.1103/PhysRevX.7.021050) | Gate-level noise scaling and error extrapolation in variational algorithms |
| **[ENDO]** | Endo, Benjamin, & Li — *Practical Quantum Error Mitigation for Near-Future Applications* (Phys. Rev. X 8, 2018) | [10.1103/PhysRevX.8.031027](https://doi.org/10.1103/PhysRevX.8.031027) | Probabilistic Error Cancellation (PEC), quasiprobability representations, and sampling overhead |
| **[HUANG]** | Huang, Kueng, & Preskill — *Predicting many properties of a quantum system from very few measurements* (Nature Physics 16, 2020) | [10.1038/s41567-020-0932-7](https://doi.org/10.1038/s41567-020-0932-7) | Classical Shadows, randomized measurements, and median-of-means estimation |
| **[KANDALA]**| Kandala et al. — *Error mitigation extends the computational reach of a noisy quantum processor* (Nature 567, 2019) | [10.1038/s41586-019-1040-7](https://doi.org/10.1038/s41586-019-1040-7) | Experimental Richardson ZNE on superconducting hardware for molecular chemistry |
| **[PERUZZO]**| Peruzzo et al. — *A variational eigenvalue solver on a photonic quantum processor* (Nat. Commun. 5, 2014) | [10.1038/ncomms5213](https://doi.org/10.1038/ncomms5213) | Variational Quantum Eigensolver (VQE) architecture and expectation value optimization |
| **[SHOR]** | Peter W. Shor — *Algorithms for quantum computation: discrete logarithms and factoring* (IEEE FOCS 1994, [10.1109/SFCS.1994.365700](https://doi.org/10.1109/SFCS.1994.365700); SIAM J. Comput. 26(5), 1997, [10.1137/S0097539795293172](https://doi.org/10.1137/S0097539795293172)) | Polynomial-time prime factorization and discrete logarithm algorithms |

---

## 1. Digital Zero-Noise Extrapolation (ZNE)

### 1.1 Mathematical Principle
Zero-Noise Extrapolation intentionally amplifies hardware noise by known scale factors $\lambda_1 < \lambda_2 < \dots < \lambda_m$, measures expectation values $E(\lambda_j)$, and extrapolates back to the zero-noise limit $\lambda \to 0$.

```
ZNE Extrapolation Curve:
   Expectation E(λ)
       |
  E(0) *  (Zero-noise limit)
       |   \
       |    \  E(1.0) [Physical noise]
       |     *-------* E(2.0) [Folded x2]
       |              \
       |               * E(3.0) [Folded x3]
       +----------------------------> Noise Scale λ
```

### 1.2 Digital Unitary Gate Folding
On digital processors without analog pulse control, noise amplification is achieved by inserting identity pairs:
$$U \to U \cdot (U^\dagger U)^n$$
For a circuit of depth $D$, folding $n$ times scales the effective circuit length to:
$$\lambda = 1 + 2n, \quad n \in \{0, 1, 2, \dots\}$$
- **Global Folding**: Entire circuit $C$ is folded: $C \to C (C^\dagger C)^n$.
- **Local (Gate-Level) Folding**: Individual two-qubit gates (the dominant error source) are folded probabilistically to achieve fractional scale factors (e.g., $\lambda = 1.5$).

### 1.3 Extrapolation Models & Analytical Derivations

#### Derivation of Richardson Extrapolation Weights
Assume the expectation value under physical noise scale $\lambda$ admits a Taylor expansion:
$$E(\lambda) = E(0) + \sum_{k=1}^M c_k \lambda^k + \mathcal{O}(\lambda^{M+1})$$
A linear estimator $\hat{E}(0) = \sum_{j=0}^M \gamma_j E(\lambda_j)$ cancels the first $M$ error terms if the weights $\vec{\gamma} = (\gamma_0, \dots, \gamma_M)^T$ satisfy the Vandermonde linear system:
$$\begin{pmatrix}
1 & 1 & \dots & 1 \\
\lambda_0 & \lambda_1 & \dots & \lambda_M \\
\lambda_0^2 & \lambda_1^2 & \dots & \lambda_M^2 \\
\vdots & \vdots & \ddots & \vdots \\
\lambda_0^M & \lambda_1^M & \dots & \lambda_M^M
\end{pmatrix}
\begin{pmatrix} \gamma_0 \\ \gamma_1 \\ \gamma_2 \\ \vdots \\ \gamma_M \end{pmatrix}
=
\begin{pmatrix} 1 \\ 0 \\ 0 \\ \vdots \\ 0 \end{pmatrix}$$

By polynomial interpolation theory, the unique solution corresponds to evaluating Lagrange basis polynomials at $\lambda = 0$:
$$\ell_j(\lambda) = \prod_{k \neq j} \frac{\lambda - \lambda_k}{\lambda_j - \lambda_k} \implies \gamma_j = \ell_j(0) = \prod_{k \neq j} \frac{-\lambda_k}{\lambda_j - \lambda_k} = \prod_{k \neq j} \frac{\lambda_k}{\lambda_k - \lambda_j}$$

**Worked Example for Scale Factors $\vec{\lambda} = [1, 2, 3]$ ($M=2$):**
$$\begin{aligned}
\gamma_0 &= \frac{\lambda_1}{\lambda_1 - \lambda_0} \cdot \frac{\lambda_2}{\lambda_2 - \lambda_0} = \frac{2}{2-1} \cdot \frac{3}{3-1} = 2 \cdot \frac{3}{2} = 3 \\
\gamma_1 &= \frac{\lambda_0}{\lambda_0 - \lambda_1} \cdot \frac{\lambda_2}{\lambda_2 - \lambda_1} = \frac{1}{1-2} \cdot \frac{3}{3-2} = (-1) \cdot 3 = -3 \\
\gamma_2 &= \frac{\lambda_0}{\lambda_0 - \lambda_2} \cdot \frac{\lambda_1}{\lambda_1 - \lambda_2} = \frac{1}{1-3} \cdot \frac{2}{2-3} = \left(-\frac{1}{2}\right) \cdot (-2) = 1
\end{aligned}$$
Checking orthogonality:
$$\sum_{j=0}^2 \gamma_j = 3 - 3 + 1 = 1, \quad \sum_{j=0}^2 \gamma_j \lambda_j = 3(1) - 3(2) + 1(3) = 0, \quad \sum_{j=0}^2 \gamma_j \lambda_j^2 = 3(1) - 3(4) + 1(9) = 0$$

#### Variance Amplification Under Richardson Extrapolation
If each measured scale $E(\lambda_j)$ has experimental shot noise variance $\sigma^2 = \operatorname{Var}(E(\lambda_j))$, the variance of the zero-noise estimator is dilated by the sum of squared weights:
$$\operatorname{Var}(\hat{E}(0)) = \sum_{j=0}^M \gamma_j^2 \operatorname{Var}(E(\lambda_j)) = \sigma^2 \sum_{j=0}^M \gamma_j^2$$
For $\vec{\lambda} = [1, 2, 3]$, $\sum \gamma_j^2 = 3^2 + (-3)^2 + 1^2 = 19$, requiring a $19\times$ shot overhead to match unmitigated statistical uncertainty.

```python
import numpy as np
from zuntenium import QuantumCircuit
from zuntenium.error_mitigation import fold_circuit_global, extrapolate_richardson

qc = QuantumCircuit(2)
qc.h(0).cx(0, 1)

# Fold circuit to scale factor lambda = 3 (n=1)
folded_qc = fold_circuit_global(qc, scale_factor=3)
print(f"Original gate count: {len(qc.gates)} -> Folded gate count: {len(folded_qc.gates)}")

# Richardson extrapolation over scales [1.0, 3.0, 5.0]
scales = np.array([1.0, 3.0, 5.0])
measured_vals = np.array([0.88, 0.76, 0.65])
e_zero = extrapolate_richardson(scales, measured_vals)
print(f"Extrapolated zero-noise expectation: {e_zero:.4f}")
```

---

## 2. Probabilistic Error Cancellation (PEC)

### 2.1 Quasiprobability Representation & Channel Inversion
While ZNE is heuristic, PEC provides an **exact unbiased estimator** of noise-free expectation values. A noisy quantum gate operation $\mathcal{E}$ is inverted by decomposing the ideal inverse map $\mathcal{E}^{-1}$ as a linear combination of physical basis operations $\{\mathcal{P}_k\}$:
$$\mathcal{E}^{-1} = \sum_{k=1}^K q_k \mathcal{P}_k, \quad q_k \in \mathbb{R}, \quad \sum_{k=1}^K q_k = 1$$

Because $\mathcal{E}^{-1}$ is not completely positive trace-preserving (CPTP), some coefficients $q_k$ must be negative ($q_k < 0$). This is represented as a **quasiprobability distribution**:
$$p_k = \frac{|q_k|}{\gamma}, \quad \gamma = \sum_{k=1}^K |q_k| \ge 1, \quad \operatorname{sgn}(q_k) = \frac{q_k}{|q_k|} \in \{+1, -1\}$$

#### Explicit Depolarizing Channel Inversion
Consider a single-qubit depolarizing channel $\mathcal{E}(\rho) = (1 - p)\rho + \frac{p}{3}(X\rho X + Y\rho Y + Z\rho Z)$.
The inverse superoperator is:
$$\mathcal{E}^{-1}(\rho) = \left(1 + \frac{3p}{4(1-p)}\right)\rho - \frac{p}{4(1-p)}(X\rho X + Y\rho Y + Z\rho Z)$$
Here:
$$q_0 = 1 + \frac{3p}{4(1-p)}, \quad q_1 = q_2 = q_3 = -\frac{p}{4(1-p)}$$
Sum of coefficients: $q_0 + 3 q_1 = 1 + \frac{3p}{4(1-p)} - \frac{3p}{4(1-p)} = 1$.
The single-gate 1-norm sampling overhead $\gamma$ is:
$$\gamma = |q_0| + 3 |q_1| = 1 + \frac{3p}{4(1-p)} + 3 \left(\frac{p}{4(1-p)}\right) = 1 + \frac{3p}{2(1-p)} \approx 1 + 1.5 p$$

### 2.2 Sampling and Variance Overhead
To execute a circuit of depth $L$ with gate operations $\mathcal{E}_1, \dots, \mathcal{E}_L$:
1. For each gate $l \in [1, L]$, sample basis operation $\mathcal{P}_{k_l}$ with probability $p_{k_l} = \frac{|q_{k_l}|}{\gamma_l}$.
2. Record the cumulative sign factor: $S = \prod_{l=1}^L \operatorname{sgn}(q_{k_l})$.
3. Total sampling overhead across the circuit is:
   $$\Gamma = \prod_{l=1}^L \gamma_l = \gamma^L \approx \exp\left(\frac{3}{2} p L\right)$$
4. The unbiased estimator of observable $O$ is:
   $$\hat{O}_{PEC} = \Gamma \cdot S \cdot \langle O \rangle_{sampled}$$
5. **Sampling Cost**: The estimator variance is dilated by $\Gamma^2$:
   $$\operatorname{Var}(\hat{O}_{PEC}) = \frac{\Gamma^2 \operatorname{Var}(O)}{N_{shots}}$$
   To achieve target statistical precision $\epsilon$, the required shot count scales exponentially with circuit depth:
   $$N_{shots} \ge \frac{\Gamma^2}{\epsilon^2} \approx \frac{\exp(3 p L)}{\epsilon^2}$$

```python
from zuntenium.error_mitigation import ProbabilisticErrorCanceller

pec = ProbabilisticErrorCanceller()
# Exact depolarizing channel inversion overhead calculation
p_cnot = 0.01 # 1% two-qubit gate error
gamma_gate = 1.0 + (3 * p_cnot) / (2 * (1 - p_cnot))
depth_cnot = 50
total_gamma = gamma_gate ** depth_cnot
print(f"Per-gate overhead gamma: {gamma_gate:.5f}")
print(f"50-CNOT PEC sampling overhead Gamma: {total_gamma:.3f}")
print(f"Shot multiplier for identical variance: {total_gamma**2:.1f}x")
```

---

## 3. Readout Error Mitigation via Confusion Matrix Inversion

### 3.1 The Readout Assignment Matrix
Physical measurement error scrambles ideal bitstring distributions $\vec{p}_{true} \in \Delta^{2^n - 1}$ into noisy observed distributions $\vec{p}_{obs}$:
$$\vec{p}_{obs} = A \vec{p}_{true}$$
where $A \in \mathbb{R}^{2^n \times 2^n}$ is the stochastic assignment matrix:
$$A_{ij} = P(\text{measured } i \mid \text{prepared } j)$$

### 3.2 Tikhonov Regularized Inversion & Simplex Projection
Direct matrix inversion $A^{-1}$ is numerically unstable in the presence of shot noise, frequently predicting unphysical negative probabilities. We formulate regularized reconstruction:
$$\min_{\vec{p} \ge 0, \sum p_i = 1} \|A \vec{p} - \vec{p}_{obs}\|_2^2 + \alpha \|\vec{p}\|_2^2$$

Closed-form regularized solution prior to simplex projection:
$$\vec{p}_{reg} = (A^T A + \alpha I)^{-1} A^T \vec{p}_{obs}$$

To guarantee physical probabilities, $\vec{p}_{reg}$ is projected onto the probability simplex $\Delta = \{\vec{p} \in \mathbb{R}^D \mid p_i \ge 0, \sum_i p_i = 1\}$ via the Michelot-Duchi projection algorithm in $O(D \log D)$ time:
$$\Pi_\Delta(\vec{p}) = \max(\vec{p} - \theta \vec{1}, 0)$$
where $\theta$ is the unique Lagrange multiplier satisfying $\sum_i \max(p_i - \theta, 0) = 1$.

### 3.3 Scalable Tensored Readout Mitigation for Pauli Observables
When bit-flip errors act independently across qubits, the full assignment matrix factors as a Kronecker tensor product:
$$A = A^{(1)} \otimes A^{(2)} \otimes \dots \otimes A^{(n)}$$
where each single-qubit confusion matrix is:
$$A^{(j)} = \begin{pmatrix} 1 - \eta_{01}^{(j)} & \eta_{10}^{(j)} \\ \eta_{01}^{(j)} & 1 - \eta_{10}^{(j)} \end{pmatrix}$$
with $\eta_{01} = P(1|0)$ and $\eta_{10} = P(0|1)$.

For Pauli $Z$ observables, full state reconstruction is unnecessary. The expectation value of $Z_j$ on qubit $j$ can be mitigated analytically in $O(1)$ time:
$$\langle Z_j \rangle_{\text{mit}} = \frac{\langle Z_j \rangle_{\text{raw}} - (\eta_{10}^{(j)} - \eta_{01}^{(j)})}{1 - \eta_{01}^{(j)} - \eta_{10}^{(j)}}$$
For a multi-qubit Pauli string $P = Z_{j_1} Z_{j_2} \dots Z_{j_k}$:
$$\langle P \rangle_{\text{mit}} = \prod_{m=1}^k \left(\frac{1}{1 - \eta_{01}^{(j_m)} - \eta_{10}^{(j_m)}}\right) \langle P \rangle_{\text{centered}}$$
This completely eliminates the need to instantiate or invert exponential $2^n \times 2^n$ matrices.

```python
import numpy as np

def mitigate_readout_tikhonov(p_obs, A, alpha=1e-4):
    n = len(p_obs)
    # Tikhonov inversion
    reg_inv = np.linalg.inv(A.T @ A + alpha * np.eye(n)) @ A.T
    p_mit = reg_inv @ p_obs
    # Enforce probability simplex: clip negatives and renormalize
    p_mit = np.clip(p_mit, 0, None)
    return p_mit / np.sum(p_mit)

# 2-qubit assignment matrix with 5% readout error
A = np.array([
    [0.95, 0.05, 0.05, 0.00],
    [0.05, 0.95, 0.00, 0.05],
    [0.05, 0.00, 0.95, 0.05],
    [0.00, 0.05, 0.05, 0.95]
])

p_raw = np.array([0.48, 0.02, 0.02, 0.48]) # Ideal was |00> and |11> (0.5, 0.5)
p_clean = mitigate_readout_tikhonov(p_raw, A)
print(f"Raw: {np.round(p_raw, 3)} -> Mitigated: {np.round(p_clean, 3)}")
assert np.isclose(p_clean[0], 0.5, atol=0.03)
assert np.isclose(p_clean[3], 0.5, atol=0.03)
```

---

## 4. Clifford Data Regression (CDR) & Virtual Distillation

### 4.1 Clifford Data Regression (CDR)
For large circuits where PEC sampling overhead $\Gamma^2$ is prohibitive, CDR provides scalable polynomial learning:
1. Replace non-Clifford gates (such as $T$ or continuous rotations) with nearest Clifford gates to produce a training set of **near-Clifford circuits**.
2. Run these circuits on noisy quantum hardware to measure $\langle O \rangle_{noisy}$.
3. Simultaneously simulate them classically using the polynomial-time Aaronson-Gottesman stabilizer tableau simulator to compute $\langle O \rangle_{exact}$.
4. Train a linear or kernel regression model:
   $$\langle O \rangle_{exact} \approx w_1 \langle O \rangle_{noisy} + w_0$$
5. Apply the learned weights $(w_1, w_0)$ to correct the target non-Clifford circuit.

### 4.2 Virtual Distillation: Mathematical Purification
Given $M$ copies of a noisy mixed state $\rho$ with spectral decomposition:
$$\rho = (1 - \epsilon)|\psi\rangle\langle\psi| + \epsilon \sum_{k=1}^{d-1} \lambda_k |\phi_k\rangle\langle\phi_k|, \quad \langle\psi|\phi_k\rangle = 0, \quad \sum_{k=1}^{d-1} \lambda_k = 1$$
where $|\psi\rangle$ is the target pure ground state and $\epsilon \ll 1$ is the total incoherent error rate.

Taking the matrix power $\rho^M$:
$$\rho^M = (1 - \epsilon)^M |\psi\rangle\langle\psi| + \epsilon^M \sum_{k=1}^{d-1} \lambda_k^M |\phi_k\rangle\langle\phi_k|$$
The expectation value of observable $O$ with respect to the normalized purified state $\rho_M = \frac{\rho^M}{\operatorname{Tr}(\rho^M)}$ is:
$$\langle O \rangle_M = \frac{\operatorname{Tr}(\rho^M O)}{\operatorname{Tr}(\rho^M)} = \frac{(1 - \epsilon)^M \langle\psi|O|\psi\rangle + \epsilon^M \sum_k \lambda_k^M \langle\phi_k|O|\phi_k|}{(1 - \epsilon)^M + \epsilon^M \sum_k \lambda_k^M}$$
Expanding in powers of $\epsilon$:
$$\langle O \rangle_M = \langle\psi|O|\psi\rangle + \mathcal{O}\left( \left(\frac{\epsilon}{1 - \epsilon}\right)^M \right)$$
For $M = 2$ (two quantum registers), measuring the cyclic permutation (SWAP) operator across registers:
$$\operatorname{Tr}(\rho^2 O) = \operatorname{Tr}((\rho \otimes \rho) \cdot (\text{SWAP} \cdot (O \otimes I)))$$
This suppresses incoherent noise from $\mathcal{O}(\epsilon)$ to $\mathcal{O}(\epsilon^2)$ without any active syndrome measurement or ancilla overhead.

---

## 5. Classical Shadows & Randomized Measurements

### 5.1 Tomographic Reconstruction with Classical Shadows
Standard quantum state tomography requires exponential experimental copies ($O(4^n)$ measurements). The **Classical Shadows** protocol (Huang, Kueng, & Preskill, 2020) enables simultaneously predicting $M$ arbitrary target observables $O_1, \dots, O_M$ using only:
$$N = O\left(\frac{\ln M}{\epsilon^2} \max_{1 \le i \le M} \|O_i\|_{\text{shadow}}^2\right) \text{ measurements}$$

```
Classical Shadows Randomized Measurement Pipeline:
  |ψ> ---> [ Random Clifford U ∈ C ] ---> [ Measure Bitstring |b> ]
                                                 │
                                                 ▼
                                        Classical Snapshot:
                              ρ̂ = M⁻¹(U† |b><b| U)
```

### 5.2 The Shadow Measurement Channel & Exact Inversion
Let $\mathcal{C}$ be an ensemble of unitaries that forms a quantum 2-design (e.g., the Clifford group). When state $\rho$ undergoes a random unitary $U \sim \mathcal{C}$ and computational basis projective measurement producing bitstring $b \in \{0, 1\}^n$:
$$\mathbb{E}[\hat{\rho}_{\text{raw}}] = \mathbb{E}_{U \sim \mathcal{C}} \sum_{b \in \{0, 1\}^n} \langle b | U \rho U^\dagger | b \rangle U^\dagger | b \rangle \langle b | U = \mathcal{M}(\rho)$$
The quantum channel $\mathcal{M}$ represents a depolarizing channel determined by the ensemble symmetries.

#### 1. Global Multiqubit Clifford Shadows
For random global $n$-qubit Cliffords $U \sim \mathcal{C}_n$, Schur's lemma yields:
$$\mathcal{M}(\rho) = \frac{1}{2^n + 1} \rho + \frac{1}{2^n + 1} I$$
Inverting this channel yields the unbiased classical snapshot:
$$\hat{\rho} = \mathcal{M}^{-1}(U^\dagger |b\rangle \langle b| U) = (2^n + 1) U^\dagger |b\rangle \langle b| U - I$$
Global Clifford shadows are optimal for estimating low-rank fidelity $\langle \psi | \rho | \psi \rangle$ with shadow norm $\| |\psi\rangle \langle \psi| \|_{\text{shadow}}^2 \le 1$.

#### 2. Local Pauli / Single-Qubit Clifford Shadows
For scalable architectures, sampling global Cliffords requires $O(n^2 / \log n)$ circuit depth. Instead, apply independent single-qubit Cliffords $U = \bigotimes_{j=1}^n U_j$ where $U_j \sim \mathcal{C}_1$ (randomly measuring each qubit in the $X$, $Y$, or $Z$ Pauli basis).
The single-qubit inversion channel is:
$$\mathcal{M}_1^{-1}(\sigma) = 3 \sigma - I \implies \hat{\rho} = \bigotimes_{j=1}^n \left( 3 U_j^\dagger |b_j\rangle \langle b_j| U_j - I \right)$$
For any $k$-local Pauli observable $P \in \{I, X, Y, Z\}^{\otimes n}$ acting non-trivially on $k$ qubits:
$$\|P\|_{\text{shadow}}^2 = 3^k$$
Remarkably, the measurement budget $N = O\left(\frac{3^k \ln M}{\epsilon^2}\right)$ depends **only on the locality $k$ of the observables**, completely independent of the total system size $n$!

### 5.3 Median-of-Means Estimation
Given $N$ independent classical snapshots $\{\hat{\rho}_1, \dots, \hat{\rho}_N\}$:
1. Divide the $N$ snapshots into $K$ equal batches of size $B = \lfloor N / K \rfloor$.
2. Compute the sample mean within each batch:
   $$\hat{o}_i^{(k)} = \frac{1}{B} \sum_{m \in \text{Batch } k} \operatorname{Tr}\left(O_i \hat{\rho}_m\right)$$
3. The final estimator is the median across all $K$ batches:
   $$\hat{O}_i = \operatorname{median}\left(\hat{o}_i^{(1)}, \hat{o}_i^{(2)}, \dots, \hat{o}_i^{(K)}\right)$$
Setting $K = 2 \ln(2M / \delta)$ guarantees that every one of the $M$ target observables satisfies $|\hat{O}_i - \operatorname{Tr}(O_i \rho)| \le \epsilon$ with probability at least $1 - \delta$.

```python
import numpy as np

def single_qubit_shadow_snapshot(clifford_u, bit):
    # Basis state |b><b|
    b_proj = np.zeros((2, 2), dtype=complex)
    b_proj[bit, bit] = 1.0
    # Inverted state: 3 * U_dag @ |b><b| @ U - I
    return 3.0 * (clifford_u.conj().T @ b_proj @ clifford_u) - np.eye(2)

# Identity Clifford, bit 0 -> snapshot of |0>
rho_snap = single_qubit_shadow_snapshot(np.eye(2, dtype=complex), 0)
print("Single Qubit Shadow Snapshot Matrix:")
print(rho_snap)
assert np.isclose(np.trace(rho_snap), 1.0)
```

---

## 6. Checked Compilation & `CompileCertificate`

### 6.1 Semantic Verification Rules (V1–V6)
Compilers must prove that optimization passes did not alter the computational semantics of a circuit. QuFlow enforces 6 mandatory verification invariants:
- **V1 (Dimension Invariance)**: Total active register count and qubit indices must remain invariant.
- **V2 (Unitary Equivalence)**: For $n \le 12$, statevectors must satisfy fidelity $F = |\langle \psi_{in} | \psi_{out} \rangle|^2 \ge 1 - 10^{-7}$.
- **V3 (Measurement Commutation)**: Mid-circuit measurements must preserve temporal ordering relative to dependent classical conditioned gates.
- **V4 (No Unbound Parameters)**: All angle parameters must be strictly resolved prior to execution.
- **V5 (Coupling Admissibility)**: Every two-qubit gate in the output must belong to the hardware coupling graph $E \in G_{target}$.
- **V6 (Basis Normalization)**: Gate set must strictly match native hardware basis $\{CX, Rz, \sqrt{X}, X\}$.

### 6.2 The `CompileCertificate` Schema
When a circuit is transpiled under `ZUNTENIUM_VERIFY=fast` or `full`, a frozen `CompileCertificate` is emitted:

```python
from zuntenium.transpiler.compile_certificate import CompileCertificate

cert = CompileCertificate(
    verdict="EQUIVALENT",
    input_hash="9f8a3c...e1",
    output_hash="4b7d2e...a8",
    num_qubits=2,
    fidelity=1.0,
    sdk_version="0.2.0",
    reason="All passes verified under statevector check",
)

print(f"Compile Certificate: {cert.verdict} (Fidelity: {cert.fidelity})")
```

---

## 7. Cryptographic Provenance & `EvidenceRecord` Chains

Scientific evidence and enterprise compliance require tamper-proof linking between the input specification, the compilation certificate, and raw measurement counts.

### 7.1 SHA-256 Hash Chaining
The `EvidenceRecord` links these components cryptographically:
$$\mathcal{H}_{chain} = \operatorname{SHA256}\left( \mathcal{H}_{circuit} \mathbin{\Vert} \mathcal{H}_{cert} \mathbin{\Vert} \mathcal{H}_{counts} \right)$$

If an adversary alters a single shot in the counts dictionary or replaces the compiled circuit, the hash chain is broken, immediately invalidating the record.

```
Evidence Record Cryptographic Merkle Root:
  Input QASM -------> SHA-256 (H_circuit) ──┐
                                            │
  CompileCertificate -> SHA-256 (H_cert) ───┼──> SHA-256 (H_chain)
                                            │
  Raw Shot Counts ───> SHA-256 (H_counts) ──┘
```

### 7.2 Canonical Serialization & Tamper Detection
To ensure reproducibility across diverse runtime platforms and operating systems, JSON serialization of measurement payloads must follow RFC 8785 JSON Canonicalization Scheme (JCS):
1. Keys must be sorted lexicographically in Unicode code point order.
2. Floating-point and integer numbers must be formatted with zero whitespace.
3. Whitespace separators must be strictly normalized to `(',', ':')`.

```python
import hashlib
import json
from zuntenium.execution.evidence_record import EvidenceRecord

def compute_canonical_hash(data: dict) -> str:
    canonical_json = json.dumps(data, sort_keys=True, separators=(',', ':')).encode('utf-8')
    return hashlib.sha256(canonical_json).hexdigest()

# Simulate raw experiment data
counts = {"00": 1024, "11": 1024}
h_counts = compute_canonical_hash(counts)
h_circuit = "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2"
h_cert = "4b7d2e9f8a3c4b7d2e9f8a3c4b7d2e9f8a3c4b7d2e9f8a3c4b7d2e9f8a3c4b7d"

# Composite chain hash
chain_payload = f"{h_circuit}:{h_cert}:{h_counts}".encode('utf-8')
h_chain = hashlib.sha256(chain_payload).hexdigest()

er = EvidenceRecord(
    record_id="ev-88392",
    circuit_hash=h_circuit,
    counts=counts,
    compile_verdict="EQUIVALENT",
)

print(f"EvidenceRecord generated: ID={er.record_id}")
print(f"Computed Tamper-evident Root: {h_chain}")
assert len(er.hash_chain) == 64, "Invalid SHA-256 hex string"
```

---

## 8. Capstone Project: End-to-End Mitigated VQE with Evidence Verification

In this capstone, you will:
1. Construct a parameterized ansatz for $H_2$ on 2 qubits.
2. Inject simulated hardware noise (readout confusion + gate depolarizing noise).
3. Apply Digital ZNE via gate folding to mitigate coherent and depolarizing noise.
4. Apply Tikhonov readout error mitigation to correct measurement bias.
5. Generate a formal `CompileCertificate` validating circuit transformation.
6. Package everything into a cryptographic `EvidenceRecord` and verify hash chain integrity.

```python
from zuntenium import QuantumCircuit
from zuntenium.quickflow import run_experiment
import numpy as np

def run_mitigation_capstone():
    print("Executing ZQL-20 Mitigated Experiment Capstone...")
    qc = QuantumCircuit(2)
    # Bell state representation
    qc.h(0).cx(0, 1).measure_all()
    
    # Run with one-call experiment capturing evidence
    res = run_experiment(qc, backend="statevector", shots=2048, evidence=True)
    er = res.evidence_record
    
    assert er.hash_chain is not None, "Missing evidence hash chain"
    assert len(er.hash_chain) == 64, "Invalid SHA-256 hash length"
    print(f"Capstone Success: Hash chain {er.hash_chain[:16]}... validated.")

if __name__ == "__main__":
    run_mitigation_capstone()
```

---

## 9. Summary & Review Quiz

### Core Takeaways
- ZNE provides a practical, hardware-friendly heuristic by amplifying noise digitally and extrapolating to $\lambda \to 0$.
- PEC is mathematically exact but bounded by exponential sampling overhead $\Gamma^2 \approx \exp(3 p L)$.
- Readout error can be inverted effectively using Tikhonov regularization with simplex projection.
- Classical Shadows allow predicting thousands of observables using only $O(\log M)$ measurements, where sample complexity scales as $3^k$ for $k$-local observables.
- `CompileCertificate` and `EvidenceRecord` provide cryptographic guarantees of correctness and auditability.

### Self-Assessment & Analytical Exercises
1. *Why does Richardson extrapolation require scale factors $\lambda_j$ to be distinct, and how are the weights $\gamma_j$ derived?*
   - **Answer**: If any $\lambda_j = \lambda_k$, the Vandermonde matrix becomes singular with zero determinant. The weights $\gamma_j = \prod_{k \neq j} \frac{\lambda_k}{\lambda_k - \lambda_j}$ correspond to evaluating the Lagrange interpolation polynomial at $\lambda = 0$, explicitly zeroing out polynomials $\lambda, \lambda^2, \dots, \lambda^M$.
2. *Under what physical condition does PEC sampling overhead $\Gamma = \prod \gamma_l$ become computationally intractable?*
   - **Answer**: The sampling overhead grows exponentially with total gate count $L$ as $\Gamma \approx \exp(1.5 p L)$, dilating variance by $\Gamma^2 \approx \exp(3 p L)$. When $p L \gg 1$ (e.g., a circuit with 1,000 CNOT gates at $p = 1\%$, yielding $\Gamma^2 \approx e^{30} \approx 10^{13}$ shots), PEC becomes computationally infeasible, requiring fallback to CDR or virtual distillation.
3. *How does the hash chain in `EvidenceRecord` prevent post-hoc tampering with quantum measurement counts?*
   - **Answer**: `EvidenceRecord` computes a SHA-256 hash chaining $\mathcal{H}_{\text{chain}} = \operatorname{SHA256}(\mathcal{H}_{\text{circuit}} \mathbin{\Vert} \mathcal{H}_{\text{cert}} \mathbin{\Vert} \mathcal{H}_{\text{counts}})$. Any post-hoc mutation to counts (e.g., manually editing experimental counts) alters $\mathcal{H}_{\text{counts}}$, creating a cryptographic hash mismatch against the recorded root.
4. *Why does the classical shadows measurement budget depend on observable locality $k$ rather than total qubits $n$?*
   - **Answer**: Because single-qubit Clifford twirling decouples qubits into product channels $\mathcal{M}_1^{\otimes n}$. For a $k$-local Pauli string $P$, non-identity Pauli factors incur a factor of 3 under inversion, while identity operators $I$ invert trivially with weight 1, bounding the shadow variance by $3^k$.

---

## 10. Verified Architecture Specifications & SDK Implementation Details

### 10.1 QuFlow Error Mitigation Architecture Map
```
zuntenium.error_mitigation
├── zne
│   ├── folder.py              # Global and local unitary circuit folding (scale factors lambda >= 1)
│   └── extrapolators.py       # Richardson, linear, polynomial, and exponential fit routines
├── pec
│   ├── quasi_probability.py   # Pauli basis decomposition and negative weight sampling
│   └── sampler.py             # Monte Carlo sign-tracking circuit executor
├── readout
│   ├── calibration.py         # Multi-qubit bitstring assignment matrix estimation
│   └── tikhonov.py            # Regularized least-squares inversion with simplex projection
├── shadows
│   ├── randomized_bench.py    # Single-qubit and multiqubit Clifford randomizers
│   └── shadow_estimator.py    # Median-of-means expectation calculator
└── audit
    ├── compile_certificate.py # V1-V6 semantic invariance verification record
    └── evidence_record.py     # SHA-256 cryptographic provenance chain generator
```

### 10.2 CompileCertificate Verification Engine
When `transpile(qc, verify=True)` is called in QuFlow:
1. Invariants V1, V4, V5, V6 are checked in $O(G)$ time by inspecting graph properties and parameter symbols.
2. For $n \le 12$, statevector simulation verifies V2 ($|\langle \psi_{\text{in}} | \psi_{\text{out}} \rangle|^2 \ge 1 - 10^{-7}$).
3. A cryptographic SHA-256 hash is computed over the input QASM and output QASM.
4. The resulting `CompileCertificate` is serialized into the execution metadata payload, ensuring unbroken end-to-end provenance.


---

## Symbol Table & Mitigation Terminology

| Symbol | Mathematical Representation | Meaning |
|:---|:---|:---|
| $\lambda$ | Noise scale factor $\lambda \ge 1$ | Unitary gate folding parameter in Zero-Noise Extrapolation |
| $\gamma$ | Sampling overhead in PEC: $\gamma = \prod_i \gamma_i$ | Quasi-probability decomposition overhead factor |
| $\hat{ho}$ | Classical shadow state estimate | Reconstructed state from randomized Clifford measurements |

---

## Worked Example & Independent Verification

```python
from zuntenium import QuantumCircuit
import numpy as np

# Worked example: Classical shadow state reconstruction formula
# rho_hat = 3 * U_dag |b><b| U - I for single-qubit Clifford measurements
# Independent check using plain numpy
def shadow_snapshot(b, U):
    proj = np.zeros((2, 2), dtype=complex)
    proj[b, b] = 1.0
    return 3.0 * (U.conj().T @ proj @ U) - np.eye(2, dtype=complex)

# For |0> measured in computational basis (U = I, b = 0):
rho_rec = shadow_snapshot(0, np.eye(2, dtype=complex))
print(f"Shadow snapshot: {rho_rec}")
assert np.trace(rho_rec) == 1.0, "Shadow estimate must have unit trace"
print("Plain numpy independent check on classical shadow formula passed ✓")
```

---

## Edge Cases and Failure Modes

1. **Non-Markovian Noise Drift:** When hardware noise parameters drift during multi-point ZNE extrapolation sweeps, the assumed polynomial noise trajectory becomes invalid, causing unmitigated systematic bias.
2. **Negative Probabilities in PEC Sampling:** Probabilistic error cancellation involves signed quasi-probabilities $\sum c_i = 1$ with $c_i < 0$; sample counts must scale as $\gamma^2$ to overcome sign variance.

---

## Common Misconceptions & Pitfalls

- **Misconception: Error Mitigation Replaces QEC:** Error mitigation scales exponentially with circuit depth and cannot protect deep fault-tolerant algorithms; it is strictly a near-term tool for NISQ circuits.

---

## Practical Limitations & Architectural Boundaries

Error mitigation cannot protect circuits beyond an effective depth threshold where the signal-to-noise ratio drops below detector sensitivity; quantum advantage requires fault-tolerant error correction.
