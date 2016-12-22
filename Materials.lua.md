# Variables

`Number_Of_Materials = n`

Number_Of_Materials is a variable that specifies how many materials you intend to load to DarkGeant4. By default, this variable with have a value of nil and any numbers below 1 will result in DarkGeant4 halting execution.

`Number_Of_Composite_Materials = m`

Number_Of_Composite_Materials is a variable that specifies how many composite materials you intend to load into DarkGeant4. By default this value has a value of nil, and will not halt execution if not defined. Values 0 or below are not acceptable, and values must be integer types.

# Tables

### Materials

DarkGeant4 will expect to have n tables, each labeled from Material_1 -> Material_n in increments of 1. The value n is specified by the variable Number_Of_Materials.

`Material_x = { G4Name = "Some String"}`

If G4Name is initialized, DarkGeant4 will call upon Geant4's databases to find and build an appropriate material for you. Be sure that you specify a known material to Geant4. Known materials may be found on [Geant4's Website](http://geant4.web.cern.ch/geant4/workAreaUserDocKA/Backup/Docbook_UsersGuides_beta/ForApplicationDeveloper/html/apas08.html)

Assuming G4Name is not initialized, i.e has a nil value, you must then build the material by providing certain parameters.

`Material_x = { Name = "Some String",
                Number_Of_Protons = Z,
                Atomic_Mass = A,
                Density = p}`

Z must be an integer, while A and p must be must numbers. Supplying wrong types or not initializing these values will result in DarkGeant4 halting execution.

### Composite Materials

DarkGeant4 will expect there to be m Composite_Material_x tables, listed from Composite_Material_1 -> Composite_Material_m in increments of 1.

`Composite_Material_x = { Name = "Some String",
                          Density = p,
                          Number_Of_Components = g,
                          Component_x = {"Material", fractional_mass},
                          ...,
                          Component_g = {"Material", fractional_mass}}`

* Density p ought to be a real number, of the actual density of this composite material. If no density is provided DarkGeant4 will compute the density automatically (version .5 and later)

* Number_Of_Components g ought to specify the amount of component materials that this composite material will be composed of. g must be greater than or equal to 1 and must be an integer.

* Component_x is a table, which two elements. The first element should be a string variable, whose value is a predefined material that **you have initialized**. The second element is a real number, whose value is between 0 and 1, and when all fractional masses are summed together, equal to one.