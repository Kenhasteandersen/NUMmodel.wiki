* `n`. Number of groups in the state vector (all nutrients and biomass groups).
* `nNutrients`. Number of nutrient groups. Includes N, DOC, and possibly Si.
* `nGroups`. Number of size spectrum groups, e.g., generalists, each copepod population, etc.

Indices:
* `idxN`. The index of N in the state vector (typically idxN=1).
* `idxDOC`. The index of DOC (2)
* `idxSi`. The index of Silicate (3)
* `idxB`. The index of the first biomass groups (nNutrients+1).
* `ixPOM`. The group number of POM
* `ixStart` and `ixEnd`. The start and end index of each group into the state vector.

Masses:
* `m`. The masses of all groups in the state vector, including the nutrients (with zero mass).


