---
title: My learnings around QEC, a textbook
tags:
  - quantum-computing
  - qec
  - learning
  - ai-generated
updated: 2026-12-04
---

# From Surface Code to Decoder: One Fault-Tolerant Shot in Six Acts

This chapter follows one fault-tolerant computation from start to finish, in six acts: where the information lives, the rules a circuit must obey, how those rules look in spacetime, one run on hardware, how errors are flagged, and how they are corrected. Acts 4 to 6 follow the same example shot, so the bits can be traced from raw measurement to final answer.

## Act 0 · Paulis and Cliffords

**Paulis** are the basic things that can happen to a qubit, errors included. **Cliffords** are the gates that turn one Pauli into another.

### Paulis

| Pauli | What it does | As an error |
| --- | --- | --- |
| I | Nothing | No error |
| X | Swaps 0 and 1 | Bit flip |
| Z | Swaps + and − | Phase flip |
| Y | Does both | Both at once |

A qubit has two pairs of basic states. 0 and 1 are the familiar pair. + and − are the other pair: each is half 0 and half 1, and they differ only in phase. A bit flip mixes up 0 and 1; a phase flip mixes up + and −. That is why the surface code needs both Z-checks and X-checks.

On several qubits, a Pauli is one letter per qubit, such as XIZ. It can also carry a sign: +ZZ means two qubits agree, −ZZ means they disagree. Paulis matter because:

- **Every error is a mix of Paulis**, so catching X and Z errors catches everything.
- **A check flips when an error clashes with it.** That is how checks spot errors.

### Cliffords

A Clifford gate turns any Pauli into another Pauli.

| Gate | What it does to Paulis |
| --- | --- |
| X, Y, Z | Only flip signs (Paulis are Cliffords too) |
| H | Swaps X and Z |
| S | Turns X into Y |
| CNOT | Spreads X and Z between two qubits |
| CZ, SWAP | More two-qubit Cliffords |

Every Clifford can be built from just **H, S and CNOT**, known as the *generators of the Clifford group*. There are many Cliffords: 24 on one qubit, 11,520 on two.

Cliffords matter because:

- **Stabiliser flows (Act 2) only work for Cliffords.**
- **They are cheap to simulate**, which is how Stim handles thousands of qubits.

> [!tip] Fun fact
> A machine running only Cliffords can always be copied efficiently by an ordinary computer (the Gottesman–Knill theorem). Quantum advantage can only begin once non-Clifford gates come in.

### Beyond Cliffords

A non-Clifford gate turns some Pauli into something messier. The main ones are **T**, a small rotation on one qubit, and **CCZ** or **Toffoli** on three qubits. Fault-tolerant machines make them from carefully prepared *magic states*, and this is the expensive part. Cliffords plus T can approximate any quantum computation.

The **Clifford hierarchy** sorts gates into levels by how hard they are:

| Level | Contains | Examples | Cost |
| --- | --- | --- | --- |
| 1 | Paulis | X, Y, Z | Free: tracked in software |
| 2 | Cliffords | H, S, CNOT | Cheap |
| 3 | First non-Cliffords | T, CCZ | Expensive: needs magic states |

Level 3 is where quantum advantage begins.

## Act 1 · Space: the surface code and its logical strings

A distance-d surface code stores one logical qubit in d × d data qubits, watched by d² − 1 stabiliser checks. Z-checks catch X errors and X-checks catch Z errors. In hardware each check is read out through an extra measure qubit at its centre.

A logical operator is a string of single-qubit Paulis that commutes with every check but is not itself a product of checks. Z̄ runs between the two edges that carry Z-checks; X̄ runs between the two edges with X-checks. Their paths cross on one qubit, so they anticommute, just as Z and X do on a bare qubit. The shortest such string has d qubits, which is what "distance" means.

![[qec-act1-surface-code.png]]
*Rotated surface code, distance 3 · measure qubits not drawn*

In practice logical Paulis are rarely applied as pulses: they are tracked in software. Reading Z̄ out means measuring every data qubit in Z and taking the parity along one row.

## Act 2 · Algebra: stabiliser flows

A stabiliser flow P → Q says: if the circuit's input is stabilised by P, its output is stabilised by Q, up to a sign given by the XOR of named measurement results. Flows work for any Pauli, physical or logical, and a small generating set of them pins a Clifford circuit down completely.

To design a logical gate, you first write the flows it must have on logical operators. A logical CNOT needs X̄₁ → X̄₁X̄₂ and Z̄₂ → Z̄₁Z̄₂, among others. Then you check that the physical circuit really has them; Stim can do this automatically. Lattice surgery adds measurement terms: a ZZ merge has the flow Z̄₁Z̄₂ → m, where m is the product of the new checks that appear in the seam.

![[qec-act2-stabiliser-flows.png]]
*Stabiliser flows · a CNOT example and the four kinds of flow*

The highlighted kind, a flow from nothing to nothing, is the seed of every detector in Act 5.

## Act 3 · Geometry: rounds, spacetime and correlation surfaces

The checks are measured again and again, in rounds. Stack the rounds and the computation becomes a 3D block: two dimensions of chip, one of time. Sweep Z̄ upward through that block and it traces a 2D sheet, the correlation surface.

The surface is the flow drawn in spacetime; the flow is the surface written as algebra. Where patches merge or split, the sheet bends and branches with them. Wherever the sheet relies on measured checks, their results join the flow's sign: these are its measurement terms.

![[qec-act3-spacetime.png]]
*Four rounds of a surface-code memory · the shaded sheet is Z̄'s correlation surface*

The surface is not unique. Multiplying it by any closed detecting region (Act 5) gives another valid surface for the same flow.

## Act 4 · Execution: a shot and its measurement record

A shot is one complete run of the circuit, from reset to final readout. It leaves a measurement record: one bit per check per round, then one bit per data qubit at the end. Noise is not only bit flips on idle qubits: gates, resets and measurements can all fail too.

One shot tells you little. Experiments run thousands to millions of shots and count how often the decoded answer is wrong; that fraction is the logical error rate.

![[qec-act4-shot.png]]
*Illustrative measurement record for one shot · bits are made up for the example*

The raw bits are not alarms by themselves. What matters is whether a bit changes when it should not, which is exactly what Act 5 formalises.

## Act 5 · Verification: detectors and observables

A compiler turns the circuit's flows into two lists. A closed flow (1 → 1) becomes a **detector**: a set of measurement bits whose XOR is always 0 without noise. In the bulk, a detector compares one check with itself one round earlier. If its value is 1 in a shot, that is a detection event.

An open flow that ends on the final readout becomes an **observable**: the list of measurement bits to XOR for the logical answer. Unlike a detector, its value can legitimately be 0 or 1. What noise can do is flip it, and that is what we must catch.

![[qec-act5-detectors-observables.png]]
*Same shot as Act 4 · detection events on the left, the logical observable on the right*

A single error usually lights two detectors (one if it touches a boundary). The decoder never sees the error itself, only these endpoints.

## Act 6 · Error correction: the decoder

The decoder gets only the detection events. It works on a graph built from the circuit's noise model: each possible error is an edge (or hyperedge) joining the detectors it would light, and each edge records which observables it would flip.

1. Find a set of edges that explains every lit detector. Matching (MWPM) picks the cheapest such set, a good stand-in for the most likely one.
2. XOR together the observable flips recorded on those edges. Geometrically: count how often the predicted chain crosses the correlation surface, and keep the parity.
3. XOR that prediction into the raw observable bit. The qubits are never touched; the fix lives in classical software.

![[qec-act6-decoder.png]]
*Decoding one shot · illustrative matching graph, not a full detector error model*

The decoder fails when its guess and the real error together form a logical string. Then the crossing parity is wrong and the shot counts as a logical error. Larger d makes such strings longer and rarer, which is why the logical error rate falls as the code grows, provided the physical error rate is below threshold.

## Glossary and sources

| Term | In plain words | Example from this chapter |
| --- | --- | --- |
| Pauli | One of four basic qubit operations: I (nothing), X (bit flip), Z (phase flip), Y (both). Every error can be described with them. | Z̄ is built from Z Paulis. |
| Clifford gate | A gate that turns any Pauli into another Pauli, such as H, S and CNOT. Clifford circuits are easy to simulate; T is not a Clifford. | The CNOT in Act 2. |
| Physical qubit | A real, noisy qubit on the chip. On its own it loses information quickly. | The nine grey dots in Act 1. |
| Logical qubit | One reliable qubit spread across many physical ones, so no single fault can destroy it. | The whole d = 3 patch in Act 1. |
| Stabiliser (check) | A small group of qubits whose combined parity is measured again and again. Without noise its value never changes, so a change means something went wrong. | Each coloured square or half-disc in Act 1. |
| Logical operator (X̄, Z̄) | A chain of single-qubit operations that acts on the logical qubit as a whole. No check can see it, which is why it can carry the information safely. | Z̄ is a row of Z operations from the left edge to the right. |
| Code distance d | The length of the shortest logical operator. Noise must corrupt at least about d/2 qubits in a line to fool the decoder, so bigger d means fewer failures. | d = 3 in Act 1. |
| Stabiliser flow | A rule saying what a circuit turns one Pauli into, e.g. "X on the control comes out as X on both qubits". Flows are the spec a circuit must meet. | The CNOT's four flows in Act 2. |
| Round | One pass in which every check is measured once. A memory experiment repeats rounds many times. | Each grey layer in Act 3. |
| Spacetime block | The rounds stacked on top of each other: chip in two directions, time in the third. | The stack in Act 3. |
| Correlation surface | A logical operator traced through time, forming a sheet. It is a flow drawn as a picture. | The shaded sheet in Act 3. |
| Shot | One complete run of the circuit, start to finish. Thousands are run to measure how often things fail. | Shot 1 in Act 4. |
| Measurement record | Every bit the hardware produced in one shot, in order. Raw bits alone do not tell you whether an error happened. | The filled and empty squares in Act 4. |
| Detector | A few measurement bits whose XOR should be 0 if nothing went wrong. A 1 is a detection event: an alarm. | C1 and C2 lighting up between rounds 2 and 3 in Act 5. |
| Observable | The measurement bits you XOR to get the logical answer. Unlike a detector, it can be 0 or 1; noise may flip it. | The top row of data bits, 1 ⊕ 0 ⊕ 1 = 0, in Act 5. |
| Decoder | A fast classical program that looks at the detection events, guesses the errors behind them, and says whether the observable was flipped. | The matching graph in Act 6. |
| Logical error | The decoder's guess is wrong in a way that flips the answer. The rate of these, per shot or per round, is the headline number for a QEC experiment. | "When it fails" in Act 6. |

Sources:

- [Stim flow documentation (Rust bindings)](https://docs.rs/crate/stim/0.4.1/source/src/stabilizers/flow.rs): the four kinds of flow, including 1 → 1 as a check
- [McEwen, Bacon, Gidney, Relaxing Hardware Requirements for Surface Code Circuits using Time-dynamics (Quantum, 2023)](https://quantum-journal.org/papers/q-2023-11-07-1172/): detectors and detecting regions
- [Google Quantum AI, Demonstrating dynamic surface codes (arXiv:2412.14360)](https://arxiv.org/pdf/2412.14360): detecting regions on hardware
- [Stim repository](https://github.com/quantumlib/Stim)
