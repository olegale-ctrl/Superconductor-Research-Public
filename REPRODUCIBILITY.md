# Reproducibility

The project distinguishes synthetic inputs, original experimental measurements, reconstructions from published figures and independent calculations. A data record should identify the source and version, the conditions and units, the applicable rights, and uncertainties introduced by measurement or reconstruction.

A reproducible run pins its code revision, inputs, parameter domain, commands, environment and precision. SHA-256 checksums and manifests identify archived bytes. Recovery in a clean directory checks whether the recorded artifacts can be restored. Scientific replay checks the claim separately.

A numerical search can propose a root or a bound. Strict certificates use exact arithmetic or outward-rounded intervals to verify the required inclusions and inequalities. Root isolation, uniform branch coverage and omitted-frequency bounds are distinct checks. Negative controls include malformed inputs, intentionally broken arithmetic and counterexamples to overly broad mathematical implications.

We seek independent derivations or implementations for critical steps, document shared assumptions and keep review status separate from a successful rerun. AI assistance supports drafting, implementation and internal review. Its outputs remain subject to mathematical, numerical and human scrutiny.

This repository provides summaries and the [verification methodology](VERIFICATION.md). It does not distribute the private replay artifacts or a runnable research example. Reported private replays cannot be repeated from this repository alone.
