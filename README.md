# Superconductor Research

Superconductor Research is an independent theoretical and computational research project. We study how electronic structure and electron–phonon interactions affect pairing and spatial response, and which measurements can distinguish the resulting predictions.

## Research leadership

Oleg Aleshkevych is an independent researcher and project lead based in Ukraine. He graduated from Kyiv National University in 1992 and has a background in radiophysics and solid-state electronics.

## Scientific objective

Our long-term objective is to investigate scientifically credible pathways toward room-temperature superconductivity at ambient pressure. The project has not achieved room-temperature superconductivity. Its present work is theoretical and computational. Experimental validation would require appropriate data and collaboration with measurement groups.

## Research pathway and current stage

The project follows an evidence-driven path from mathematical mechanisms to experimentally testable material predictions. It is not an experimental materials discovery program at present.

**Current position (December 2026): finite-model qualification, with experimental data assessment running in parallel.** Selected synthetic mechanisms and a uniform finite-model pairing threshold have been internally qualified. The next major milestone is an independent prediction test against a qualified material dataset; no material case has yet passed the necessary data-readiness gate.

| Stage | Scientific purpose | Current status |
|---|---|---|
| 1. Establish the research framework | Define reference problems, observables, constraints and reproducibility rules. | Established for the current synthetic benchmarks. |
| 2. Qualify mathematical mechanisms | Test models, isolate numerical errors, establish finite-domain results and record counterexamples. | Selected results qualified with limitations; broader claims remain open. |
| 3. Connect models to material measurements | Identify suitable experimental series and establish a defensible model-to-data mapping. | In progress; current experimental pilots are data-insufficient. |
| 4. Assess identifiability and prediction readiness | Determine which physical parameters are constrained and freeze an independent prediction protocol. | Methods under development; material-level readiness not established. |
| 5. Test predictions and formulate experimental hypotheses | Compare predictions with withheld measurements and specify experiments capable of distinguishing competing mechanisms. | Planned, subject to qualified data and partner input. |
| 6. Validate candidate material pathways | Seek independent theoretical and experimental assessment of supported hypotheses. | Future objective; no new material has been experimentally validated by this project. |

These stages are evidence gates, not a percentage of progress toward room-temperature superconductivity. Mathematical qualification and data assessment may overlap. A pairing threshold in a synthetic model is not a measured superconducting transition in a material.

For the detailed [research roadmap](RESEARCH_ROADMAP.md), [six-month research program](RESEARCH_PROGRAM.md) and [collaboration opportunities](SCIENTIFIC_COLLABORATION.md), follow the linked documents.

## Research questions and methods

We investigate whether redistributing interaction strength can improve pairing and spatial response under common resource and stability constraints, and which microscopic inputs are needed to predict those changes. Our methods include operator comparison, implicit differentiation, self-consistent numerical solutions, sensitivity and identifiability analysis, and rigorous interval enclosures for specified models.

The project is qualifying synthetic benchmarks and assessing which experimental data could support an independent prediction test. Model pairing temperatures and measured superconducting transition temperatures are tracked separately.

## Results at a glance

- **HYD-R001:** Accepted with limitations. A separate computational replay passed 115 of 115 tests in the specified synthetic workflow. The baseline full-bandwidth response sign remains uncertified.
- **Finite synthetic models:** Fixed-parameter certificates isolate eight local pairing roots across four configurations. A separate finite benchmark has a qualified uniform normal branch and a unique pairing crossing within its specified temperature window.
- **SC-PREDICT:** The prototype checks exact affine certificates and bounds a simplified synthetic pairing-temperature surrogate. Fifteen tests passed in each Python mode, ordinary and optimized. All three experimental pilots remain data-insufficient.

See the [results register](RESEARCH_RESULTS.md) for qualification and scope.

## How we work

An AI-assisted multi-agent workflow separates derivation, implementation and checking. We record assumptions and versions, use independent computational implementations where available, and test counterexamples and failure cases. AI-assisted checks are internal research checks. See [reproducibility](REPRODUCIBILITY.md) and the [research roadmap](RESEARCH_ROADMAP.md).

## Scientific collaboration

We welcome collaboration with researchers and laboratories in superconductivity, computational physics, materials science and experimental validation. See [what we can contribute and what we seek from partners](SCIENTIFIC_COLLABORATION.md).
