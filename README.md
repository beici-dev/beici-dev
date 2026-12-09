# beici-dev

Independent researcher working on how machine learning is evaluated in the earth sciences, and on
making earth-science data and calculations usable.

## Papers

**[Three inflations in spatial machine learning](https://doi.org/10.5281/zenodo.25000643)** ·
preprint, 2026

Random cross-validation overstates the skill of spatially autocorrelated models by 0.04 to 0.05,
measured on three unrelated public datasets. Blocked validation is itself optimistic. And the
spatial cross-validation score is a family of numbers rather than a number: on Covertype the
inflation ranges from 0.007 to 0.111 with only the block size changed.

Code, experiment log and every number: [bc-prospectivity](https://github.com/beici-dev/bc-prospectivity)

## Software and data

### [sedchem](https://github.com/beici-dev/sedchem) · [doi:10.5281/zenodo.24984737](https://doi.org/10.5281/zenodo.24984737)

A harmonised compilation of marine sediment geochemistry from PANGAEA: 352 source datasets,
8,665 samples, 137,365 measurements, the source DOI on every row. A quarter of the datasets in the
archive carried a unit error; both those and the quality-control columns are handled explicitly and
logged.

### [petrocalc](https://github.com/beici-dev/petrocalc) · [doi:10.5281/zenodo.24985366](https://doi.org/10.5281/zenodo.24985366)

CIPW norm, IUGS classification, aluminium saturation, magnesium number, rare earth normalisation.
The norm avoids the two classic implementation bugs by deriving each mineral's mass from the oxides
it consumes, and a test asserts that the minerals weigh what the oxides weighed.

### [minform](https://github.com/beici-dev/minform) · [doi:10.5281/zenodo.25011912](https://doi.org/10.5281/zenodo.25011912)

Mineral formula recalculation from electron microprobe analyses, with the normalisation basis made
explicit. The same hornblende analysis gives 1.509 atoms of ferric iron on the 23-oxygen basis and
1.639 on the IMA recommended 13-cation basis; both appear in published work, and neither is wrong so
much as unstated. Validated by round trip from ideal compositions.

`python` · `mineralogy` · `electron-microprobe`

### [grainstat](https://github.com/beici-dev/grainstat) · [doi:10.5281/zenodo.24985394](https://doi.org/10.5281/zenodo.24985394)

Grain size statistics for siliciclastic sediment. Graphical and moment parameters give different
numbers for the same sample and are frequently confused, so both are computed and the method name
travels with the result.

## Writing

- [A quarter of the datasets in a scientific archive had a unit error](https://dev.to/beicidev/a-quarter-of-the-datasets-in-a-scientific-archive-had-a-unit-error-57lm)
- [Your cross-validation score is inflated three times](https://dev.to/beicidev/your-cross-validation-score-is-inflated-three-times-and-use-spatial-cv-does-not-fix-it-1dj2)

## Elsewhere

dev.to [@beicidev](https://dev.to/beicidev)