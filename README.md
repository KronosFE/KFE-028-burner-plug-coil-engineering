# KFE-028: Engineering the 26.49 T Plug Coil of a D–³He Tandem-Mirror Burner: Three-Dimensional Structural FEA, No-Insulation REBCO Quench Margin and Throat-Conductor Stress

- **Paper:** [10.5281/zenodo.24546820](https://doi.org/10.5281/zenodo.24546820)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> A structural, conductor-stress and quench-protection qualification of the 26.49 T no-insulation REBCO plug coil, the pacing magnet of the Kronos D-3He tandem-mirror burner. At 26.49 T the Maxwell magnetic pressure is 279 MPa (115 MPa at the 17 T throat, 358 MPa at a 30 T program point); a thick-wall Lame sizing at a 0.85 m bore returns a 0.48 m overwrap to the 667 MPa allowable, and a reconciling three-dimensional FE model returns a 440 MPa peak, a 0.66 utilization (1.5x margin), with headroom to 30 T. The conductor hoop stress, ~814 MPa on a conservative thin-wall screen (a 0.86x margin against a ~700 MPa reinforced allowable), closes to 1.34x on the real-CAD three-dimensional FE analysis, with a 2.85-3.54x REBCO strain margin under a graded radial preload and unchanged plug dimensions. Quench protection is sized by an adiabatic hot-spot (MIITs) integral: a 150 K material limit near 1.5e17 A^2 s m^-4 inside which a 4 s detect-and-dump at 100 A/mm^2 (1.9 s at 200 A/mm^2) keeps the hot spot below 150 K. The plug (26.49 T) and the separate breeder centrepost (16.84 T) are modelled on their own critical surfaces (temperature margins 37.1 K and 49.5 K) and are never conflated. Public baseline only: no financial, supply-chain, or intellectual-property content, and no net-electricity claim.

## What is in this repository

| Path | Contents |
|---|---|
| [`engineering-the-26-49-t-plug-coil-of-a-d-3he-tandem-mirror.pdf`](engineering-the-26-49-t-plug-coil-of-a-d-3he-tandem-mirror.pdf) | The paper, print-clean PDF |
| [`engineering-the-26-49-t-plug-coil-of-a-d-3he-tandem-mirror.html`](engineering-the-26-49-t-plug-coil-of-a-d-3he-tandem-mirror.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-028%20%E2%80%94%20burner-plug-coil-engineering/engineering-the-26-49-t-plug-coil-of-a-d-3he-tandem-mirror.html)) |
| [`KFE-028_package/`](KFE-028_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-028_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-028_LICENSE-DATA`](KFE-028_package/KFE-028_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-028_package
sh KFE-028_verify.sh       # check every file against its SHA-256 checksum
sh KFE-028_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-028_REPRODUCE.md`](KFE-028_package/KFE-028_REPRODUCE.md).
Provenance and validation: [`KFE-028_PROVENANCE.md`](KFE-028_package/KFE-028_PROVENANCE.md).
Field definitions: [`KFE-028_DATA_DICTIONARY.md`](KFE-028_package/KFE-028_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *Engineering the 26.49 T Plug Coil of a D–³He Tandem-Mirror Burner: Three-Dimensional Structural FEA, No-Insulation REBCO Quench Margin and Throat-Conductor Stress*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546820

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
