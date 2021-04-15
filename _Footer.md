# Swing Bus 

Swing bus. Voltage fixed in magnitude and phase. Generator must be present and is assumed to be connected

Every power flow simulation case must have at least one bus designated as a swing bus. The net real and reactive power inflow to a swing bus are free variables and follow from the power flow solution, rather than being boundary conditions imposed upon it. Power flow solution cases must have at least one swing bus in every separate section of the network. No swing bus is needed in fault analysis, switching, and dynamic simulation calculations, although swing buses may be used in these simulations.