# beici-dev

**All six tools on one page: https://beici-dev.github.io/beici-dev/**

Earth-science data and calculations, with the numbers checked. Every project here ships the check: a
test that reproduces the published value, a continuous integration run that fails if it moves, and a
README section listing what does not work.

![Figure 1. Portfolio overview: papers and open tools.](docs/overview.png)

*Figure 1. Portfolio overview: three preprints and six open tools, each with a DOI, tests, CI and a README that states its limits.*

## Papers

**[Project AGGREGATE: exploratory modelling of particle aggregation, transport, and fault-valve scale constraints in hydrothermal ore systems](https://doi.org/10.5281/zenodo.25364382)** ·
working paper / preprint (not peer reviewed), 2026

An exploratory, reproducible model chain asking whether fluid-borne ore particles can aggregate, focus
downstream, and amplify through fault-valve dynamics into large-scale mineralization. A 2-D Darcy
fault valve implies physical transit times 6–7 orders of magnitude longer than the particle focusing
window; bridge mechanisms require extreme channelization, a ~1.4e3 s local valve period, or
unrealistic settling suppression. Version 0.9 adds fractal/porous floc settling, heterogeneous
fast-path travel-time ensembles, an evidence-gap matrix with eight pre-registered validation
protocols, rapid metadata-only research-opportunity screening (isotope geochemistry and
sedimentology), a clumped-isotope detection-power design, and sediment-hosted colloidal sulfide
settling and aggregation-settling phase diagrams. Version 0.10 adds the four-round I6
minimum-channelization study: a 2-D Darcy streamline + resuspension pilot finds that without
resuspension the downstream-half yield is numerically zero (≤2.77e-11), whereas reversible
resuspension reaches 0.195–0.199 only at very low f_perm (1e-11–1e-7 for H = 1 mm–10 m), narrowing
I6 to a conditional lower bound. Every decimal in the paper is traced to a results file, and the
limitations and evidence gaps are stated explicitly.

[Read the preprint](https://doi.org/10.5281/zenodo.25364382) ·
[Code](https://github.com/beici-dev/ore-aggregation) ·
[PDF release](https://github.com/beici-dev/ore-aggregation/releases/tag/v0.10.0)

**[Residual spatial structure is necessary for the cross-validation gap; locatability sets its size](https://doi.org/10.5281/zenodo.25040929)** ·
preprint, 2026

A controlled factorial experiment on synthetic data where each candidate cause can be switched off.
In 18 cells (54 runs, three seeds each), an independent residual gave no inflation across locatability
from 1.3 to 39.3 times chance (mean +0.0004, 95% interval [-0.0008, +0.0016], equivalent to zero
within ±0.005, TOST p = 8.4e-5); a structured residual gave a gap that rises with locatability
(slope +0.00139 per unit, r = 0.880, p = 1.6e-4). Residual structure decides whether a gap exists;
locatability sets its size; block size did not change the gap in this design (interaction p = 0.53).

[Read the paper](https://doi.org/10.5281/zenodo.25040929) ·
[Code](https://github.com/beici-dev/spatial-cv-lab)

**[Three inflations in spatial machine learning, measured on three public spatial tasks](https://doi.org/10.5281/zenodo.25000642)** ·
preprint, 2026

Random cross-validation overstates the skill of spatially autocorrelated models by 0.046 AUC on
British Columbia stream-sediment data (0.922 → 0.876) and 0.041 on Covertype (0.940 → 0.899). Spatial
cross-validation is itself a family of numbers indexed by block size: on Covertype the inflation
ranges from 0.007 to 0.111. Withholding every sample within 25 km of all 195 known ore-grade deposits
drops top-10% capture from 62.7% to 34.2%.

[Measure it on your own data](https://colab.research.google.com/github/beici-dev/bc-prospectivity/blob/main/quickstart.ipynb) -
no installation, about a minute. · [Read the findings](https://beici-dev.github.io/bc-prospectivity/)

## Software and data

Every one has a notebook that runs in a browser, so nothing has to be installed to try it.

### [minform](https://github.com/beici-dev/minform) · [doi:10.5281/zenodo.25011912](https://doi.org/10.5281/zenodo.25011912)

Mineral formula recalculation from electron microprobe analyses. The same hornblende gives 1.717
atoms of ferric iron on the 24-anion, 15-cation basis and 0.701 on the IMA 13-cation basis; both
appear in published work, and neither is wrong so much as unstated. The 13-cation value was
corrected from an earlier 0.878 after an independent reimplementation found an inverted bisection
([PR #2](https://github.com/beici-dev/minform/pull/2)).

[Run it](https://colab.research.google.com/github/beici-dev/minform/blob/main/mineral-formula-in-thirty-seconds.ipynb)

### [petrocalc](https://github.com/beici-dev/petrocalc) · [doi:10.5281/zenodo.24985366](https://doi.org/10.5281/zenodo.24985366)

CIPW norm, IUGS classification, aluminium saturation, magnesium number, rare earth normalisation.
Reads the CSV a laboratory returns. The norm avoids the two classic implementation bugs by deriving
each mineral's mass from the oxides it consumes.

[Run it](https://colab.research.google.com/github/beici-dev/petrocalc/blob/main/cipw-in-thirty-seconds.ipynb)

### [grainstat](https://github.com/beici-dev/grainstat) · [doi:10.5281/zenodo.24985394](https://doi.org/10.5281/zenodo.24985394)

Grain size statistics. Folk and Ward graphical parameters and moment parameters give different
numbers for the same sample and are frequently confused, so both are computed and the method name
travels with the result.

[Run it](https://colab.research.google.com/github/beici-dev/grainstat/blob/main/grain-size-in-thirty-seconds.ipynb)

### [sedchem](https://github.com/beici-dev/sedchem) · [doi:10.5281/zenodo.24984737](https://doi.org/10.5281/zenodo.24984737)

A harmonised compilation of marine sediment geochemistry from PANGAEA: 352 source datasets,
8,665 samples, 137,365 measurements, the source DOI on every row. A quarter of the datasets in the
archive carried a unit error; both those and the quality-control columns are handled explicitly.

[Run it](https://colab.research.google.com/github/beici-dev/sedchem/blob/main/sedchem-in-five-minutes.ipynb)

### [op1-pipeline](https://github.com/beici-dev/op1-pipeline) · [doi:10.5281/zenodo.25199110](https://doi.org/10.5281/zenodo.25199110)

A 26-stage, multi-model research pipeline with a number-provenance gate: every decimal in a
manuscript must be rendered by a named slot from a result file, or the build stops. Includes two
example papers, cross-validation optimism as a function of search space and sample size, and a 2-D
Darcy parameter study of fault-controlled hydrothermal fluid flow.

## Benchmark

### [geoveribench](https://github.com/beici-dev/geoveribench) · [doi:10.5281/zenodo.25386952](https://doi.org/10.5281/zenodo.25386952)

A deterministic benchmark and MCP tooling for verifiable geoscience AI: 24 public micro-tasks across
mineralogy, petrology and ore deposits, each with a frozen reference and a plain-Python grader (no
LLM judge). The v0.2 protocol adds repeated runs with task-level 95% intervals, an explicit
timeout/HTTP error taxonomy, and a retry policy recorded separately from scoring; failed calls stay
in the denominator as zero scores. A dependency-free stdio MCP server exposes task lookup and
grading, with expected values hidden by default. Independent validation recomputes 43 checks across
21 tasks without importing the upstream libraries and has corrected two reference values.

[See the benchmark](https://beici-dev.github.io/geoveribench/) · [Release](https://github.com/beici-dev/geoveribench/releases/tag/v0.2.0)

## Writing

- [A wrong decimal invalidates the interpretation: I built a deterministic geoscience benchmark and published the real numbers](https://dev.to/beicidev/a-wrong-decimal-invalidates-the-interpretation-i-built-a-deterministic-geoscience-benchmark-and-2fh7)
- [Can ore-forming particles aggregate into a giant deposit? I built a model chain, and it returned a 6-7 order-of-magnitude problem](https://dev.to/beicidev/can-ore-forming-particles-aggregate-into-a-giant-deposit-i-built-a-model-chain-and-it-returned-a-4pin)
- [A quarter of the datasets in a scientific archive had a unit error](https://dev.to/beicidev/a-quarter-of-the-datasets-in-a-scientific-archive-had-a-unit-error-57lm)
- [I implemented a 124-year-old geological calculation and got a basalt with 17% corundum](https://dev.to/beicidev/i-implemented-a-124-year-old-geological-calculation-and-got-a-basalt-with-17-corundum-3997)
- [Your cross-validation score is inflated three times](https://dev.to/beicidev/your-cross-validation-score-is-inflated-three-times-and-use-spatial-cv-does-not-fix-it-1dj2)

## Elsewhere

dev.to [@beicidev](https://dev.to/beicidev)
