This pages describes the entries in the simulation structure. The entries depends to some degree on the model (whether it is a chemostat, a water column, or a global simulation).

### Simulation results:
 * `N`, `DOC`, `Si`: The nitrogen, DOC, and silicate (only if diatoms are present) in units of mu g N/l, mu g D/l and mu g Si/l. The indices are: (time) for the chemostat, (time, z) for the water column, and (time,x,y,z) for global.
 * `B`: The biomass of all size spectrum groups in mu gC/l. The indices are (n are the number of size groups): (time, n) for the chemostat, (time, z, n) for the water column, and (time,x,y,z,n) for global.
 * `u`: The state vector (nutrients and biomasses combined). Only for chemostat.
 * `rates`: A structure showing the rates of all size classes in the last time step (only chemostat).
 * `Bgroup`: The biomass of each group as a function of time (only chemostat).
 * `Ntot`: Total nitrogen content in each times step (g for global; g/m2 for water column)

if the global simulation is run with the option `bCalcGlobalAverages=true` then the simulation results structure further contains:
 * `ProdNet` and `ProdHTL`: The net primary and higher trophic level productions as a function of time, x, and y (gC/yr/m2).
 * `ProdGrossAnnual`, `ProdNetAnnual`, and `ProdHTLAnnual`: The annual mean gross, net, and HTL productions as functions of x and y (gc/yr/m2).
 * `BpicoAnnualMean`, `BnanoAnnualMean`, and `BmicroAnnualMean`: The mean biomass in the pico, nano, and micro size components (x,y) (gC/m2).

### Specification of the simulation:
 * `p`: The parameter structure used for the simulation
 * `t`: The time steps where the output is given (days).
 * `L`: The light
 * `T`: The temperature (Celcius)
 * `x`, `y`, `z`, `dznom`, `bathy`: The x, y, z coordinates, the thickness of each layer, and the bottom bathymetry (only water column and global).


