# beici-dev

Independent researcher working on how machine learning is evaluated in the earth sciences, and on
making earth-science data and calculations usable.

Four projects, each with a DOI, each with tests and continuous integration, each stating what it
does not solve.

## Data

### [sedchem](https://github.com/beici-dev/sedchem) · [doi:10.5281/zenodo.24984737](https://doi.org/10.5281/zenodo.24984737)

A harmonised compilation of marine sediment geochemistry from PANGAEA: 352 source datasets,
8,665 samples, 137,365 measurements, the source DOI on every row.

The interesting part is the harmonisation. A quarter of the datasets in a curated archive carried
a unit error - a column labelled `ppm` holding weight percent - and quality-control columns sit
next to measurements looking identical.

`python` · `pandas` · `PANGAEA` · `reproducible`

## Calculations

### [petrocalc](https://github.com/beici-dev/petrocalc) · [doi:10.5281/zenodo.24985366](https://doi.org/10.5281/zenodo.24985366)

CIPW norm, IUGS classification, aluminium saturation, magnesium number, rare earth normalisation.

The CIPW norm has two classic bugs - counting cations where the arithmetic is in oxide moles, and
using the mineral formula weight where the oxide equivalent belongs. Both inflate quartz. This one
derives each mineral's mass from the oxides it consumes, and a test asserts that the minerals weigh
what the oxides weighed.

`python` · `petrology` · `geochemistry`

### [grainstat](https://github.com/beici-dev/grainstat) · [doi:10.5281/zenodo.24985394](https://doi.org/10.5281/zenodo.24985394)

Grain size statistics for siliciclastic sediment. Folk and Ward graphical parameters and moment
parameters give different numbers for the same sample and are frequently confused in the
literature, so this library computes both, requires you to say which, and keeps the method name in
the result.

`python` · `sedimentology`

## Evaluation

### [bc-prospectivity](https://github.com/beici-dev/bc-prospectivity) · [doi:10.5281/zenodo.24958028](https://doi.org/10.5281/zenodo.24958028)

Random cross-validation overstates the skill of spatially autocorrelated models by 0.04 to 0.05,
measured on three unrelated public datasets. The spatial cross-validation score is itself a family
of numbers rather than a number: on Covertype it ranges from 0.007 to 0.111 with only the block
size changed.

Includes a thirty-second test anyone can run on their own data, and a full experiment log
including the results that failed.

`python` · `scikit-learn` · `spatial statistics`

## Writing

- [A quarter of the datasets in a scientific archive had a unit error](https://dev.to/beicidev/a-quarter-of-the-datasets-in-a-scientific-archive-had-a-unit-error-57lm)
- [Your cross-validation score is inflated three times](https://dev.to/beicidev/your-cross-validation-score-is-inflated-three-times-and-use-spatial-cv-does-not-fix-it-1dj2)

## Elsewhere

dev.to [@beicidev](https://dev.to/beicidev)