  Magnetoplasmadynamic (MPD) Thruster in Ansys Maxwell
  Updated: 10/19/2025 by G.R.R.

(1) Magnetostatic Solver; This solution uses the Maxwell T-Omega solver to visualize the magnetic field strength (H), 
	the magnetic flux density (B), and the H-field vector potential in an MPD thruster. This is a linear and simplified
	solution (with no losses) that ONLY solves for the resulting magnetic field and does not include ionized propellant. 

(2) Transient Solver; Since the A-Phi solver isn't compatible with motion, the Magneto/electro-static solvers
	may be coupled with the transient solver to see the effect of the induced magnetic field. 
	*By superposition, it should be allowed to replace the many ionized particles in Argon or Hydrogen propellant with a
	point particle, to see the net change of the fields as the bulk point moves through the nozzle. 
	
	There is a setup for this with a motion band and block assigned 'Lorentz Force Property' but I'm not sure this is an 
	accurate way to model many particles so this section is W.I.P.

I'm moving to Ansys Charge Plus for plasma simulation, it uses the same UI as discovery but I have no experience in either 
program so there's a learning curve. Discovery is very different than Autodyn/Fluent/Maxwell. Since the force produced can 
be found as a function of the magnetic moment (J) and B-field, I'm sure it's possible to get an accurate thrust value from Maxwell, 
but it will likely be easier to couple the magnetic and electric components in Charge Plus. 

*MHD module in fluent can couple with maxwell T-omega and eddy current solvers, this can be used to create an electric arc but I've
found very little information on it.


