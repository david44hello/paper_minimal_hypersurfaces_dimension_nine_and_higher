# The Optimal-Regularity Yau (1982) Conjecture Holds in All Dimensions

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v2` (2027-01-01)  
**Permanent record:** https://mathpreprints.org/KSFRP.KDWHP  
**Preprint (Zenodo, v2):** https://doi.org/10.5281/zenodo.25857633  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25675822

## Abstract

We prove that every nonempty closed smooth Riemannian manifold of dimension D ≥ 9 contains infinitely many distinct connected closed minimal hypersurfaces of optimal regularity: each is the support of a multiplicity-one stationary integral (D − 1)-varifold, smoothly embedded outside a closed singular set of Hausdorff dimension at most D − 8, with locally stable regular part. No curvature, genericity, or orientability hypothesis is needed. Together with Song's theorem in dimensions three through seven and our earlier theorem in dimension eight, this settles the optimal-regularity form of Yau's infinitude conjecture for every smooth metric on every nonempty closed manifold of dimension at least three. From dimension nine on, singular sets can have positive Hausdorff dimension, so smooth tubular collars and isolated-singularity exhaustions are unavailable in general. Assuming for contradiction that only finitely many such hypersurfaces exist, we follow Song's core and volume-spectrum strategy on domains with singular boundaries. A finite Riemannian cover defined by crossing parity—the crossing-parity cover—places the cut core inside a smooth closed ambient manifold with no hypotheses on tangent cones. We exhaust this core by step-size limits of terminal regions of a one-sided distance-penalized variational scheme at volume-continuity parameters. A spatial distance comparison then forces every nonzero (D − 1)-varifold in each region with generalized mean curvature small relative to its forcing parameter to meet a fixed inner barrier. Finally, we attach finite weakly contracting warped ends to smooth approximations and apply a localized conformal variation over the singular and high-curvature locus; this realizes each positive limiting cylindrical-end width inside the core with no mass loss.

## Contents

- `paper/minimal_hypersurfaces_dimension_nine_and_higher_v2.pdf`: the paper (v2, 33 pages).
- `paper/minimal_hypersurfaces_dimension_nine_and_higher_v2.tex`: its LaTeX source.
- `paper/figures/fig1_yau_dimensions.pdf, paper/figures/fig2_mechanism.pdf`: the figures.
- `lean/`: placeholder folder (will hold the Lean proof of this paper when available).
- `SHA256SUMS`: checksums of the files.

Earlier versions remain available at their tags.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_minimal_hypersurfaces_dimension_nine_and_higher/blob/main/timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](https://github.com/david44hello/paper_minimal_hypersurfaces_dimension_nine_and_higher/blob/main/timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-27 04:26:11 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981793** (`2026-12-27 05:11:33 UTC`)
- **`v2`** — [`timestamps/v2/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_minimal_hypersurfaces_dimension_nine_and_higher/blob/main/timestamps/v2/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v2/SHA256SUMS.txt`](https://github.com/david44hello/paper_minimal_hypersurfaces_dimension_nine_and_higher/blob/main/timestamps/v2/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2027-01-01 04:00:08 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982571** (`2027-01-01 04:30:10 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
