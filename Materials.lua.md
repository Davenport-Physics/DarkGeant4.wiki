# Variables

`Number_Of_Materials = n`

Number_Of_Materials is a variable that specifies how many materials you intend to load to DarkGeant4. By default, this variable with have a value of nil and any numbers below 1 will result in DarkGeant4 halting execution.

# Tables

DarkGeant4 will expect to have n tables, each labeled from Material_1 -> Material_n in increments of 1. The value n is specified by the variable Number_Of_Materials.

`Material_x = { G4Name = "Some String"}`

If G4Name is initialized, DarkGeant4 will call upon Geant4's databases to find and build an appropriate material for you. Be sure that you specify a known material to Geant4. Known materials may be found on [Geant4's Website](http://geant4.web.cern.ch/geant4/workAreaUserDocKA/Backup/Docbook_UsersGuides_beta/ForApplicationDeveloper/html/apas08.html)

Assuming G4Name is not initialized, i.e has a nil value, you must then build the material by providing certain parameters.

`Material_x = { Name = "Some String",
                Number_Of_Protons = z,
                Atomic_Mass = A,
                Density = p}`

Z must be an integer, while A and p must be must numbers. Supplying wrong types or not initializing these values will result in DarkGeant4 halting execution.