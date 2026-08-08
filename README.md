# Sample-Based Quantum Diagonalization for H₂

A minimal example of applying Qiskit's Sample-Based Quantum
Diagonalization (SQD) to the H₂ molecule.

The notebook covers:

- H₂ Hamiltonian construction with PySCF
- Hartree–Fock and CASCI reference calculations
- LUCJ trial-state preparation with ffsim
- noisy sampling using a fake IBM backend
- SQD configuration recovery and diagonalization
- comparison with the CASCI reference energy

## Run

Create a Python environment and install the dependencies:

```bash
pip install -r requirements.txt