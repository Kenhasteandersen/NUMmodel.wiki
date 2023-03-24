This pages describes the entries in the simulation structure. The entries depends to some degree on the model (whether it is a chemostat, a water column, or a global simulation).

### Main outputs:
 * `N`, `DOC`, `Si`: The nitrogen, DOC, and silicate (only if diatoms are present) in mu g/l. The indices are: (time) for the chemostat, (z, time) for the water column, and (x,y,z,time) for global.
 * `B`: The biomass of all size spectrum groups in mu gC/l. The indices are (n are the number of size groups): (time, n) for the chemostat, (z, n, time) for the water column, and (x,y,z,n,time) for global.
 * `u`: The state vector (nutrients and biomasses combined). Only for chemostat.
 * `rates`: A structure showing the rates of all size classes in the last time step (only chemostat).

### Specification of the simulation:
 * `p`: The parameter structure used for the simulation
 * `L`: The light
 * `T`: The temperature (Celcius)
 * 
