# beici-dev

**All five tools on one page: https://beici-dev.github.io/beici-dev/**

Earth-science data and calculations, with the numbers checked. Every project here ships the check: a
test that reproduces the published value, a continuous integration run that fails if it moves, and a
README section listing what does not work.

## Papers

**[Three inflations in spatial machine learning](https://doi.org/10.5281/zenodo.25000643)** ·
preprint, 2026

Random cross-validation overstates the skill of spatially autocorrelated models by 0.04 to 0.05,
measured on three unrelated public datasets. Blocked validation is itself optimistic. And the
spatial cross-validation score is a family of numbers rather than a number: on Covertype the
inflation ranges from 0.007 to 0.111 with only the block size changed.

[Measure it on your own data](https://colab.research.google.com/github/beici-dev/bc-prospectivity/blob/main/quickstart.ipynb) -
no installation, about a minute.

## Software and data

Every one has a notebook that runs in a browser, so nothing has to be installed to try it.

### [minform](https://github.com/beici-dev/minform) · [doi:10.5281/zenodo.25011912](https://doi.org/10.5281/zenodo.25011912)

Mineral formula recalculation from electron microprobe analyses. The same hornblende gives 1.509
atoms of ferric iron on the 23-oxygen basis and 1.639 on the IMA 13-cation basis; both appear in
published work, and neither is wrong so much as unstated.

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

## Writing

- [A quarter of the datasets in a scientific archive had a unit error](https://dev.to/beicidev/a-quarter-of-the-datasets-in-a-scientific-archive-had-a-unit-error-57lm)
- [I implemented a 124-year-old geological calculation and got a basalt with 17% corundum](https://dev.to/beicidev/i-implemented-a-124-year-old-geological-calculation-and-got-a-basalt-with-17-corundum-3997)
- [Your cross-validation score is inflated three times](https://dev.to/beicidev/your-cross-validation-score-is-inflated-three-times-and-use-spatial-cv-does-not-fix-it-1dj2)

## Elsewhere

dev.to [@beicidev](https://dev.to/beicidev)