Numbers:
* `n`. Number of groups in the state vector (all nutrients and biomass groups).
* `nNutrients`. Number of nutrient groups. Includes N, DOC, and possibly Si.
* `nGroups`. Number of size spectrum groups, e.g., generalists, each copepod population, etc.

Indices in the state vector `u`. The state vector contains all the state variables in the order: nutrients, plankton size classes, and POM size classes. 
* `idxN`. The index of N in the state vector (typically idxN=1).
* `idxDOC`. The index of DOC (2)
* `idxSi`. The index of Silicate (3)
* `idxB`. The index of the first biomass groups (nNutrients+1).
* `ixPOM`. The group number of POM
* `ixStart` and `ixEnd`. The start and end index of each group in the state vector.

Masses:
* `m`. The geometric mean masses of all groups in the state vector, including the nutrients (with zero mass).
* `mLower` and `mUpper`. The smallest and largest mass of each size group.
* `mDelta`. The width of the size bin: `mDelta = mUpper - mLower`.

Description of nutrients:
* `nameNutrientsLong`. Long name.
* `nameNutrientsShort`. Short name (for plot legends).
* `nameNutrientsUnits`. Units for plotting.
* `colNutrients`. RGB colour for plotting.

Description of size spectrum groups:
* `typeGroups`. A unique number of each size spectrum group. See top of NUMmodel.f90 for a description of the numbers.
* `nameGroup`. Text name.
* `colGroup`. An RGB colour of the group for plotting

Description of model and the run (time and initial conditions):
* `nameModel`. Name of the model (chemostat, water column, or global).
* `tEnd`. End time (days).
* `tSave`. How often to save the output (days).
* `u0`. The initial value for the state vector. 
* `umin`. The minimum value of the state vector (used for global and water column runs).

For chemostat:
* `d`. Mixing rates (1/days).
* `L`. Light level.
* `widthProductiveLayer`. Thickness of the productive layer. Used to calculate biomasses and production per m2.

For global and water column:
* `BC_POMclosed`. Boolean variable that indicates whether the bottom BC is close or open for POM. Default: closed (true)
* `BCvalue`. Value of bottom concentrations of nutrients. If equal to -1 then the bottom value of the initial condition is used as the BCvalue.
* `BCmixing`. Mixing rate of bottom nutrients into the water column. Set to zero DOC, and to 1/365 1/day for silicate.


