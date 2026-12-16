# Superconductor Research

Superconductor Research studies how changes in electronic structure and electron–phonon interactions affect pairing and spatial response. The program starts with models whose assumptions can be tested, then asks which measurements could support a prediction for a material.

## Research leadership

Oleg Aleshkevych — Independent Researcher and Project Lead, Ukraine. Graduate of Kyiv National University (1992), with a background in radiophysics and solid-state electronics.

## Long-term scientific objective

The long-term objective of Superconductor Research is to investigate scientifically credible pathways towards room-temperature superconductivity at ambient pressure through theoretical analysis, computational modeling, and rigorous verification.

The project does not claim to have achieved room-temperature superconductivity.

## Qualified results

| Work | Qualification | Result and scope |
|---|---|---|
| HYD‑R001 | Accepted with limitations after two closure reviews | Reproduction checks supported selected finite synthetic comparisons, including sensitivity of the sign of a model response to the treatment of electronic renormalization. The sign for the baseline full-bandwidth calculation remains uncertified. Material applicability and the continuum limit are open. |
| CYCLE03 | Selected mathematical results confirmed or conditional | Exact checks confirmed spectral ordering statements for specified synthetic inputs. With common positive frozen normal weights, a strict ordering of represented kernel entries yields a strict leading-eigenvalue comparison at fixed temperature under the stated positivity assumptions. Ordering of self-consistent global pairing thresholds remains open. |
| Interval certification | Strict enclosures reproduced for pinned synthetic cases; software remediation awaits independent acceptance | Interval calculations and a separate Arb replay reproduced separated stiffness bounds at matched temperatures for selected synthetic states. Finite-operator results and claims involving an infinite frequency tail require different certificates. Coverage applies to the pinned cases and their stated assumptions. |
| SC‑PREDICT | Implemented and tested within the synthetic contract | The kernel verifies affine box certificates in exact rational arithmetic and uses Arb to bound a simplified pairing-temperature surrogate. Fifteen tests passed in each of ordinary and optimized Python. The Sn isotope, MgB₂ pressure and MgB₂ biaxial-strain pilots all have insufficient qualified input data. |

A model pairing temperature describes the onset of pairing in that model. Comparison with a measured superconducting transition requires a separate account of model discrepancy and experimental uncertainty.

## How results are checked

A result advances from an authored argument or calculation to qualification when its assumptions, inputs and evidence can be checked. Reviews retain failed runs, withdrawn claims and counterexamples so later work can identify which conclusions still hold. See [Verification methodology](VERIFICATION.md) and the [six-month research program](RESEARCH_PROGRAM.md).

## Research infrastructure

The project uses an AI-assisted multi-agent workflow with separate roles for derivation, implementation and verification. Mathematical checks examine assumptions, limiting cases and counterexamples. Separate computational implementations check selected results. Versioned inputs, recorded environments, checksums and verified checkpoint recovery make replays traceable. AI-assisted reviews are internal research checks.

- **HYD-R001.** The independent closure replay passed 115 of 115 tests in the accepted synthetic workflow.
- **SC-PREDICT.** Qualification passed 15 of 15 tests in each Python mode, ordinary and optimized.
- **Finite synthetic interval pilot.** Four configurations passed interval certification, with eight local pairing-temperature root enclosures across two model families and two fixed perturbation values, each with two spectral endpoints. The fixed-parameter certificates cover a finite operator with 321 Matsubara frequencies and 2,001 energy quadrature nodes. Uniform continuation, global thresholds and the infinite-frequency limit remain outside this qualification.

## Scientific collaboration

Superconductor Research welcomes collaboration with universities, research institutions, and materials science laboratories interested in superconductivity theory, computational physics, mathematical verification, and experimental validation.
