# Phase-Factorised Beam-Splitter Evolution for Hong–Ou–Mandel Interference

This repository contains the work carried out during my research internship, which was later extended into my B.Tech project. The project focuses on simulating Hong–Ou–Mandel (HOM) interference using quantum circuits and investigating alternative implementations of beam-splitter evolution.

The main objective was to study a phase-factorised implementation using Gray-code encoding and compare it with the conventional Lie–Trotter approach, particularly in terms of circuit resources and performance on real quantum hardware.

## Background

The Hong–Ou–Mandel effect is a quantum interference phenomenon in which two indistinguishable photons entering opposite input ports of a balanced beam splitter tend to emerge together from the same output port.

To simulate this behaviour on a gate-based quantum computer, each bosonic mode is truncated to three occupation states (0, 1 and 2) and encoded using two qubits.

Gray-code encoding is used for the Fock states:

- |0⟩ → 00
- |1⟩ → 01
- |2⟩ → 11

## Approach

Two implementations of beam-splitter evolution were studied.

**1. Direct Lie–Trotter implementation**

The beam-splitter Hamiltonian is decomposed using the Lie–Trotter product formula. The evolution is approximated by applying the resulting operations repeatedly.

**2. Phase-factorised implementation**

An alternative implementation expresses the beam-splitter evolution using fixed basis transformations and a diagonal number-difference operator. This avoids directly applying the repeated Hamiltonian decomposition used in the conventional approach.

Both implementations were studied through ideal simulations, transpiled circuit-resource analysis and experiments on IBM quantum hardware.

## Results

**Ideal simulations**

- Both implementations produce nearly identical HOM coincidence curves.
- Leakage outside the physical two-photon Gray-code subspace remains approximately 10⁻¹⁶.

**Circuit-resource analysis**

At 20 Trotter repetitions, the transpiled circuit depths were:

- Direct Lie–Trotter implementation: 6795
- Phase-factorised implementation: 1939

This corresponds to approximately **71.5% reduction in circuit depth** for the phase-factorised implementation.

Interestingly, the direct implementation is more resource-efficient at a single repetition. The advantage of phase factorisation becomes more significant as the number of repetitions increases.

**IBM hardware experiments**

Both approaches were also evaluated on IBM Marrakesh. However, the hardware measurements did not establish a clearly resolved HOM dip or a definitive improvement in interference visibility with the factorised implementation.

This highlights the difference between improvements observed in ideal simulations and their practical performance on noisy quantum processors.

## Prerequisites

- Python 3.8+
- Qiskit 
- IBM Quantum Account

## Repository Contents

The repository contains the quantum circuit implementations (code),  report and Powerpoint presentation.
