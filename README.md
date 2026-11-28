<div align="center">

# Qiskit Experiment Hub

**A practical, hands-on Python workspace for constructing quantum circuits, executing Qiskit V2 primitives, transpiling for hardware topologies, and interfacing with the IBM Quantum Platform.**

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Qiskit](https://img.shields.io/badge/Qiskit-SDK-6929C4?style=for-the-badge&logo=qiskit&logoColor=white)](https://github.com/Qiskit/qiskit)
[![IBM Quantum](https://img.shields.io/badge/IBM_Quantum-Runtime-0F62FE?style=for-the-badge&logo=ibm&logoColor=white)](https://quantum.ibm.com/)
[![Rust](https://img.shields.io/badge/Rust-Core_Extensions-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)

[Overview](#overview) &nbsp;•&nbsp;
[Core Capabilities](#core-capabilities) &nbsp;•&nbsp;
[Primitive Workflows](#qiskit-primitive--transpilation-workflows) &nbsp;•&nbsp;
[Repository Layout](#repository-structure) &nbsp;•&nbsp;
[Installation](#installation--setup) &nbsp;•&nbsp;
[IBM Quantum Setup](#ibm-quantum-cloud-setup) &nbsp;•&nbsp;
[Roadmap](#development-roadmap)

</div>

---

## Overview

**Qiskit Experiment Hub** serves as an applied sandbox for exploring IBM's open-source quantum computing SDK. It consolidates foundational circuit synthesis, V2 statevector primitives (`StatevectorSampler` and `StatevectorEstimator`), target-aware transpilation, and IBM Quantum backend management into a structured environment.

> [!NOTE]
> **Repository Scope:** This documentation covers both standalone root-level scripts (`test_qiskit.py`, `list_backends.py`, `save_ibm_token.py`) and conceptual Qiskit V2 primitive patterns shown in the [Workflows](#qiskit-primitive--transpilation-workflows) section. Alongside experiment scripts, the root tree retains upstream Qiskit Python/Rust build and maintenance utilities.

---

## Core Capabilities

| Domain | Technical Scope | Primary Qiskit Modules |
| :--- | :--- | :--- |
| **Circuit Synthesis** | Construct multi-qubit entangled states using Hadamard ($H$), phase ($P$), and Controlled-NOT ($CX$) gates. | `qiskit.QuantumCircuit` |
| **Shot-Based Sampling** | Execute finite-shot projective measurements and extract bitstring frequency distributions. | `qiskit.primitives.StatevectorSampler` |
| **Observable Estimation** | Compute exact expectation values $\langle \psi \vert \hat{O} \vert \psi \rangle$ over Pauli observables. | `StatevectorEstimator`, `SparsePauliOp` |
| **Target Transpilation** | Decompose circuits onto constrained hardware basis gates (`cx`, `rz`, `sx`) and coupling maps. | `qiskit.transpile`, `Target`, `CouplingMap` |
| **Cloud Backend Discovery** | Authenticate API credentials and query real-time IBM Quantum processors and simulators. | `qiskit_ibm_runtime` |

---

## Qiskit Primitive & Transpilation Workflows

### 1. Three-Qubit Entangled Circuit Construction

Prepares a three-qubit GHZ-type superposition with a relative phase shift ($\phi = \frac{\pi}{2}$) applied prior to entanglement:

```python
import numpy as np
from qiskit import QuantumCircuit

qc = QuantumCircuit(3)
qc.h(0)
qc.p(np.pi / 2, 0)
qc.cx(0, 1)
qc.cx(0, 2)

print(qc.draw())
```

**Circuit Topology & Quantum State:**

```text
     ┌───┐┌────────┐          
q_0: ┤ H ├┤ P(π/2) ├──■────■──
     └───┘└────────┘┌─┴─┐  │  
q_1: ───────────────┤ X ├──┼──
                    └───┘┌─┴─┐
q_2: ────────────────────┤ X ├
                         └───┘
```

$$\vert \psi \rangle = \frac{\vert 000 \rangle + i\vert 111 \rangle}{\sqrt{2}}$$

---

### 2. Shot Sampling with `StatevectorSampler`

Appends measurement operations to all qubits and samples $1,000$ shots using the V2 `StatevectorSampler` primitive:

```python
from qiskit.primitives import StatevectorSampler

qc_measured = qc.measure_all(inplace=False)

sampler = StatevectorSampler()
result = sampler.run([qc_measured], shots=1000).result()

print(result[0].data["meas"].get_counts())
```

---

### 3. Expectation Values with `StatevectorEstimator`

Evaluates the expectation value of a Hermitian Pauli observable $\hat{O} = Z \otimes Z + X \otimes X$ against a compatible two-qubit circuit state:

```python
from qiskit.primitives import StatevectorEstimator
from qiskit.quantum_info import SparsePauliOp

operator = SparsePauliOp.from_list([
    ("ZZ", 1.0),
    ("XX", 1.0),
])

estimator = StatevectorEstimator()
result = estimator.run([(qc_2q, operator)]).result()

print(f"Expectation Value: {result[0].data.evs}")
```

*(Note: Ensure the qubit count of the input circuit matches the Pauli string length of `SparsePauliOp`.)*

---

### 4. Hardware-Constrained Transpilation

Maps logical circuit gates onto a restricted native gate set (`cx`, `rz`, `sx`) subject to a linear three-qubit nearest-neighbor connectivity graph ($0 \leftrightarrow 1 \leftrightarrow 2$):

```python
from qiskit import transpile
from qiskit.transpiler import CouplingMap, Target

target = Target.from_configuration(
    basis_gates=["cx", "rz", "sx"],
    coupling_map=CouplingMap.from_line(3),
)

transpiled_qc = transpile(qc, target=target)
print(transpiled_qc.draw())
```

Because qubit $0$ is not directly connected to qubit $2$ on a linear topology, the transpiler automatically inserts `SWAP` gates (decomposed into three `CX` operations) to route entanglement across qubit $1$.

---

## Repository Structure

```text
Qiskit-Experiment-Hub/
├── .github/                            # GitHub Actions workflows and templates
├── test_qiskit.py                      # Executable local Qiskit verification script
├── list_backends.py                    # Query accessible IBM Quantum backends
├── save_ibm_token.py                   # IBM Quantum credential setup utility
├── save_ibm_token_explicit.py          # Explicit channel credential setup utility
│
├── requirements.txt                    # Core Python runtime dependencies
├── requirements-dev.txt                # Development and testing dependencies
├── requirements-optional.txt           # Optional visualization/extension packages
├── pyproject.toml                      # Python build system metadata
├── setup.py                            # Package setup script
├── Cargo.toml                          # Rust workspace configuration
├── CMakeLists.txt                      # CMake build configuration
├── Makefile                            # Automated build and lint targets
├── tox.ini                             # Multi-environment test configuration
├── LICENSE.txt                         # Project license terms
└── README.md                           # Project documentation
```

<details>
<summary><strong>View Upstream Build & Maintenance Utilities</strong></summary>

```text
├── build_pgo.sh                        # Profile-guided optimization build helper
├── build_standard_commutations.py      # Standard gate commutation table builder
├── find_deprecated.py                  # Deprecated API static scanner
├── find_optional_imports.py            # Optional dependency import scanner
├── find_stray_release_notes.py         # Release note validation utility
├── fix_mailmap.py                      # Contributor mailmap formatting helper
├── install_rust.sh                     # Rust toolchain installer
├── install_rust_msrv.sh                # Minimum Supported Rust Version installer
├── install_ubuntu_c_dependencies.sh    # Ubuntu C system dependency installer
├── install_ubuntu_docs_dependencies.sh # Ubuntu documentation dependency installer
└── rust-toolchain.toml                 # Pinned Rust compiler toolchain config
```

</details>

---

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/LaavKush/Qiskit-Experiment-Hub.git
cd Qiskit-Experiment-Hub
```

### 2. Initialize a Virtual Environment

<details open>
<summary><strong>Linux / macOS</strong></summary>

```bash
python3 -m venv .venv
source .venv/bin/activate
```
</details>

<details>
<summary><strong>Windows (PowerShell)</strong></summary>

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```
</details>

### 3. Install Qiskit & Runtime Packages

```bash
python -m pip install --upgrade pip
python -m pip install qiskit qiskit-ibm-runtime
python -m pip install -r requirements.txt
```

### 4. Run Local Verification

```bash
python test_qiskit.py
```

---

## IBM Quantum Cloud Setup

To inspect available quantum processors and submit hardware jobs via Qiskit Runtime:

> [!CAUTION]
> **API Token Security:** Never commit real IBM Quantum API tokens to version control or hardcode secrets into `save_ibm_token.py` before pushing. Always load credentials via secure local configuration or environment variables, and immediately rotate any exposed token on the IBM Quantum Platform.

1. **Configure Local Credentials:** Follow the supported credential-saving pattern in `save_ibm_token.py` or `save_ibm_token_explicit.py` using your personal IBM Quantum API key.
2. **Discover Accessible Backends:**
   ```bash
   python list_backends.py
   ```

---

## Development Roadmap

Planned milestones to expand this repository's algorithmic coverage:

- [ ] **Entanglement & Teleportation:** Implement Bell-state verification, superdense coding, and quantum teleportation protocols.
- [ ] **Core Quantum Algorithms:** Add standalone implementations for Grover's search and the Quantum Fourier Transform (QFT).
- [ ] **Noisy Simulation:** Integrate `Qiskit Aer` device noise models to benchmark ideal vs. noisy circuit fidelity.
- [ ] **Variational Workflows:** Build parameterized quantum circuits (ansätze) and hybrid VQE/QAOA optimization loops.
- [ ] **Hardware Benchmarking:** Compare simulator predictions against real execution telemetry from IBM Quantum QPUs.

---

## References & License

- **Documentation:** [IBM Quantum Documentation](https://docs.quantum.ibm.com/) & [Qiskit Runtime Guides](https://quantum.ibm.com/docs/en/guides/run-jobs)
- **Source Framework:** [Qiskit GitHub Repository](https://github.com/Qiskit/qiskit)
- **Platform Access:** [IBM Quantum Platform](https://quantum.ibm.com/)
- **License:** Governed by the terms specified in [`LICENSE.txt`](LICENSE.txt).
