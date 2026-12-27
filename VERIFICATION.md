# Independent verification methodology

1. **Pin the claim and its domain.** Record the model, normalization, units, boundary conditions and parameter range. Identify whether the claim concerns a finite discretization, an infinite operator, a local branch or a global threshold.
2. **Verify the evidence chain.** Record artifact hashes, declared inventories, runtime versions, numerical precision and commands. For archived evidence, verify the manifest and restore the checkpoint in a fresh directory before replay.
3. **Separate search from proof.** Use numerical searches to propose candidate roots and bounds. Require exact or outward-rounded checks for strict conclusions. A temperature comparison on a local branch calls for root isolation. A global threshold also calls for exclusion of higher-temperature crossings. An infinite-dimensional claim requires a bound on omitted modes and their coupling.
4. **Use independent controls.** Check limiting cases, derive critical identities separately and test malformed inputs or deliberately perturbed arithmetic. Record shared assumptions between independent implementations. Verification of an implementation and acceptance by a reviewer are tracked separately.
5. **Keep experimental evaluation prospective in its scoring.** Qualify provenance, uncertainty and sample comparability before admitting a case. Freeze inputs, prediction and scoring before releasing withheld outcomes. Public historical outcomes can support a masked retrospective evaluation when exposure is documented.
6. **Report the exact disposition.** Distinguish strict bounds, conditional theorems, finite-grid observations and unresolved effects. Preserve competing explanations and the checks that would discriminate among them.


## Numerical software and physical-model transfer

Our internal checks include returned-state equation residuals, nonfinite-result rejection and comparison of diagnostic temperature bounds. A solver's stopping status alone is insufficient to establish convergence. Transferring a mathematical certificate to another operator requires an explicit equivalence or a new proof. A completed software check does not establish experimental validity.

## Finite systems and larger scales

A finite-system bound applies to the stated geometry and ensemble. To support a claim about bulk stiffness, we require control of the response as volume increases, including changes in boundary conditions and particle-number constraints. A smaller integration error alone cannot establish the sign of an unmeasured response.
