# Pauli Learning Memory Thresholds

**How much coherent memory is needed to learn the coefficient of a quantum correlation whose support and measurement axes are revealed only after data collection?** This project gives a joint threshold in the correlation weight and the memory available beside an unknown Pauli channel.

**Sister project: [Quantum Learning Without Resets](https://github.com/GoGoKo699/Quantum-Learning-Without-Resets).** The weight–memory law here permits fresh probes, resets and classical records. The sister charges the initial purity of the whole processor. On their [common weight-one, attenuated-spike task](science/no_reset_frontier.md), retained coefficient $`1/2`$ and worst-case error $`1/3`$ require $`4n/3`$ bits of initial entropy deficit, for any finite query count. This also requires $`n/3`$ physical side qubits when every protected record is counted. The [shared entropy proof](https://github.com/GoGoKo699/Quantum-Learning-Without-Resets/blob/main/science/entropy_bound.md) has its authoritative home in the sister; this project supplies the weight–memory law, constructive learning protocols and model comparison.

A Pauli correlation is a tensor product of the single-qubit operators $`I,X,Y,Z`$; its weight counts the factors different from $`I`$. A Pauli channel applies random Pauli errors, possibly correlated across sites. Its coefficient $`\lambda_P`$ describes how much of a correlation survives: $`\Lambda(P)=\lambda_P P`$.

Let $`n`$ be the number of channel qubits and $`w`$ the maximum requested Pauli weight. At every channel invocation, count all coherent registers outside the queried $`n`$-qubit register in a budget of $`k`$ qubits, with $`0\le k\le n`$. Arbitrary coherent reuse, intermediate measurements, and adaptive feedback are allowed. At fixed nontrivial accuracy and confidence,

```math
\boxed{
\text{polynomially many channel calls are possible}
\quad\Longleftrightarrow\quad
\frac{w(n-k)}{n}=O(\log n).
}
```

This equivalence uses the reset-permitting coherent-width model below; it is not a claim of feasibility at fixed initial purity. The acquisition procedure knows the complete family of supports and axes through weight $`w`$, but it does not know which member will be requested. It produces a reusable record from which that later coefficient can be estimated. Every channel invocation is charged, including invocations inside long coherent blocks. The upper protocol uses local Pauli measurements and partial Bell references; the lower bound allows arbitrary known quantum processing within the width budget.

## Run the processor-noise characterization

1. **Prepare one partial-Bell probe.** Set the largest request weight, target coefficient error, and failure budget. Use the [simultaneous guarantee](science/partial_bell.md#simultaneous-guarantee) to choose the number of fresh shots. On each shot, choose a uniform subset of sites to pair with the available references. Prepare those Bell pairs with Hadamards and CNOTs. On every other site choose an independent uniform X, Y, or Z axis and prepare its positive eigenstate.
2. **Call the device and keep the record.** Apply the ordinary memoryless Pauli channel once to all system qubits. Undo Bell preparation and measure the paired qubits in the computational basis. Measure every other qubit along its preparation axis. Save the paired sites, unpaired axes, Bell labels, and measurement signs.
3. **Estimate the requested coefficient.** Use a record only when every requested unpaired axis matches. Multiply the corresponding Bell-label commutation signs and unpaired measurement signs, then divide by the [usability probability for that weight](science/partial_bell.md#exact-usability-probability). Assign zero to the other records and average over every shot. The resulting signed coefficient describes how the device noise changes the requested Pauli expectation.

The [resource account](science/partial_bell.md#physical-and-classical-resources) charges fresh preparations, reference qubits, one device call per shot, local readout, record storage, and the scan for each requested coefficient.

## Principal results

Write $`n-k`$ for the missing reference width and $`R=w(n-k)/n`$. Here $`\epsilon`$ is the additive coefficient error, $`\delta`$ the failure allowance, and $`M_w=\sum_{u=0}^w\binom nu3^u`$ the number of Pauli labels through weight $`w`$, including the known identity coefficient. The exact finite statements and proofs have the following homes.

| Result | Content | Proof |
|---|---|---|
| Coherent memory | A weighted root-fidelity bound and a channel hybrid give a lower bound proportional to $`\epsilon^{-1}2^{w(n-k)/[2(3n-w)]}`$. | [Coherent lower bound](science/coherent_memory.md) |
| Fresh experiments | Complete measurement after each call permits a stronger lower bound proportional to $`\epsilon^{-2}2^{w(n-k)/(3n-w)}`$. | [Fresh-experiment bound](science/fresh_experiments.md) |
| Constructive learning | Random partial-Bell probes give simultaneous estimates with $`O(\epsilon^{-2}3^R\ln(M_w/\delta))`$ calls and efficient evaluation of an individually requested coefficient. | [Partial-Bell protocol](science/partial_bell.md) |
| One-bit detection | Under the positive-spike promise, detecting one hidden, exactly preserved Pauli correlation against the specified depolarizing baseline has the same frontier and an explicit polynomial-time algorithm in the polynomial regime. | [Correlation detection](science/correlation_detection.md) |
| Weak channels | For known identity-mixture strength $`\tau`$, fixed relative accuracy adds a $`1/\tau`$ query factor. The frontier becomes $`R+\log(1/\tau)=O(\log n)`$. | [Weak-noise rates](science/weak_noise.md) |
| No-reset obstruction | For weight one and retained coefficient $`1/2`$, constant-error detection requires linear initial entropy deficit, independently of call count; at error $`1/3`$, $`C\geq4n/3`$. | [Initial purity and width](science/no_reset_frontier.md) |

For example, learning through weight $`w=\sqrt n`$ requires $`n-k=O(\sqrt n\log n)`$ for polynomial query cost. Learning through weight $`w=\Theta(n)`$ requires $`n-k=O(\log n)`$. The [interpretation](science/interpretation.md) explains these regimes and why coherent reuse does not remove the obstruction.

## Read the science

For the physical story, start with the [channel, memory budget, and exact tasks](science/model.md), then the [interpretation](science/interpretation.md). The [two-qubit example](learning/WORKED_EXAMPLE.md) shows the preparation, readout, and stored record concretely.

For the proofs, the [weighted Pauli bounds](science/weighted_bounds.md) supply the common mathematical input. Follow either the [coherent](science/coherent_memory.md) or [fresh-experiment](science/fresh_experiments.md) converse, then the [partial-Bell construction](science/partial_bell.md). The [one-bit decision theorem](science/correlation_detection.md) makes the small-output consequence explicit, and [weak noise](science/weak_noise.md) treats rare informative events.

To compare coherent width with a fixed initial purity budget, read [the common no-reset task and obstruction](science/no_reset_frontier.md). It credits the immediate logarithmic collision-purity bound, gives the stronger linear entropy restriction and specifies when it implies a side-width lower bound.

The [related-work account](references/RELATED_WORK.md) and [bibliography](references/references.bib) distinguish imported ingredients, previously studied tasks, and nearby access models. Hypercontractivity, the Pauli-spike family, and the general benefit of reference entanglement are established ingredients. The contribution developed here is the evaluated joint support–memory frontier under the specified coherent-width budget.

[The LLM reading guide](llms.txt) maps scientific questions to their authoritative files.

## Learn the project

The single educational anchor is John Watrous, [*The Theory of Quantum Information* (2018)](https://cs.uwaterloo.ca/~watrous/TQI/). The learning route connects its foundations to the physical task, the proofs, and the algorithms developed here.

| Entry | What it provides |
|---|---|
| [Explanatory report](learning/report/Pauli_Learning_Memory_Thresholds_Report.pdf) | A continuous, standalone explanation of the physical task, weighted converse, learning protocols and shared no-reset obstruction, with the distinction between coherent width and initial purity kept explicit. |
| [30-milestone map](learning/MILESTONES.md) | M01–M14 build the background and access model. M15–M30 connect the weighted bounds, coherent and fresh converses, learning construction, detector, and weak-channel result. Each milestone has a central question, understanding target, dependencies, conceptual connection, and source pointers. |
| [Watrous bridge](learning/WATROUS_BRIDGE.md) | Relevant sections and equations, translations of norms and notation, resource assumptions, and the additional arguments needed for this project. |
| [Two-qubit worked example](learning/WORKED_EXAMPLE.md) | A complete partial-Bell setting with one reference qubit, a reusable coefficient estimator, binary syndrome detection, and finite call counts. |

Start with the worked example for a concrete experiment, then follow the milestone map. The linked scientific pages remain the exact statement and proof homes. Primary research citations, including the imported hypercontractivity theorem, retain their separate attribution in the bridge and related-work account.

## Reproduce the finite checks

With Python 3.11 or later, install the numerical dependency and run:

```bash
python3 -m pip install -r verification/requirements.txt
python3 verification/run_all.py
```

The checks cover weighted operator responses, trace-norm identities, short coherent-query hybrids, and exact binary syndrome calculations. They use fixed inputs or random seeds and compare their outputs with the committed expectations. [Verification](verification/README.md) explains the numerical tolerances and exact-arithmetic checks. The universal lower bounds and asymptotic frontier are proved analytically. The [sister entropy verifier](https://github.com/GoGoKo699/Quantum-Learning-Without-Resets/blob/main/verification/README.md) reproduces the finite checks for the shared no-reset obstruction without duplicating that implementation here.

## Reproduce the figures

The [weight–memory regimes plot](verification/Graph/weight_memory_regimes.pdf) is generated by the repository’s Python implementation with pinned dependencies:

```bash
python3 -m pip install -r verification/Graph/requirements.txt
python3 verification/Graph/generate_weight_memory_regimes.py --output verification/Graph/weight_memory_regimes.pdf
```

The generator evaluates the analytical envelopes and exact usability factors in the scientific account. Accuracy, confidence, and target-count prefactors are stated in the full query bounds.

### Additional resource figure

The [analytical resource figure](figures/Graph/resource_regimes.pdf) displays the joint weight–memory geometry and the finite factors in the construction and coherent converse. The [figure guide](figures/README.md) gives the formulas, parameters, and reproduction steps.

```bash
python3 -m pip install -r figures/requirements.txt
python3 figures/generate_resource_regimes.py
```

The generator evaluates the stated formulas directly, using exact rational arithmetic for the partial-Bell usability probability before plotting. Accuracy, confidence, and target-count factors are omitted from the factor comparison; the full query bounds appear in the scientific pages.

## Scope

The original coherent-width frontier permits nonunital preparation and resets, together with an unrestricted classical history. The shared no-reset theorem instead requires unital controls on the entire initialized processor, including every record. Its physical side-width consequence counts all protected registers, whereas the original $`k`$ counts coherent registers only. No matching linear-resource protocol or complete no-reset frontier is claimed.

The channel is memoryless but may contain globally correlated Pauli errors. Its ordinary CPTP action is supplied without inverse, controlled, or purified-channel access. The constructive protocols use ideal controls and reference qubits and require no QRAM. The target family contains all supports and axes through weight $`w`$; a polynomial-sized known list is a different task.

Query complexity, terminal measurement count, classical processing, and explicit output length are separately accounted for. The one-bit detector exploits an exactly preserved correlation. The finite exponential constants and the joint coherent accuracy–memory dependence are not claimed optimal, and the stronger extremal formula proposed by Kim–Oh remains open.

## Purpose and contact

This repository serves as a record of the work and a guide for the author’s self-directed learning. For discussion or potential collaboration, please contact Ruge Lin at [gogoko699@gmail.com](mailto:gogoko699@gmail.com).
