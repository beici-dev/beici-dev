# beici-dev

Independent researcher working on how machine learning is evaluated in the earth sciences, and on
making earth-science data usable.

## Projects

### [sedchem](https://github.com/beici-dev/sedchem) · [doi:10.5281/zenodo.24984738](https://doi.org/10.5281/zenodo.24984738)

A harmonised compilation of marine sediment geochemistry from PANGAEA: 352 source datasets,
8,665 samples, 137,365 measurements, the source DOI on every row.

The interesting part is not the data, it is the harmonisation. A quarter of the datasets in a
curated archive carried a unit error - a column labelled `ppm` holding weight percent - and
quality-control columns sit next to measurements looking identical. Both are handled explicitly
and logged.

`python` · `pandas` · `PANGAEA` · `reproducible` · `MIT`

### [bc-prospectivity](https://github.com/beici-dev/bc-prospectivity) · [doi:10.5281/zenodo.24958028](https://doi.org/10.5281/zenodo.24958028)

Random cross-validation overstates the skill of spatially autocorrelated models by 0.04 to 0.05,
measured on three unrelated public datasets. The spatial cross-validation score is itself a family
of numbers rather than a number: on Covertype it ranges from 0.007 to 0.111 with only the block
size changed.

Includes a thirty-second test anyone can run on their own data, and a full experiment log
including the results that failed.

`python` · `scikit-learn` · `spatial statistics` · `evaluation` · `MIT`

## Writing

- [Your cross-validation score is inflated three times](https://dev.to/beicidev/your-cross-validation-score-is-inflated-three-times-and-use-spatial-cv-does-not-fix-it-1dj2)
  - what the three inflations are and how to measure them

## Elsewhere

dev.to [@beicidev](https://dev.to/beicidev)