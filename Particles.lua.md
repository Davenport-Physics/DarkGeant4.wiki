# Variables

`Particle_File = "String"`

This variable will be used to inform DarkGeant4 what file ought to be loaded at runtime. 
If no file is given, or if the variable is never specified, it will take on the default value of nil. The program will halt execution if other variables are not appropriately initialized.

`Particle_File_Type = "String"`

Assuming Particle_File is not nil, the user must specify what file type shall be initialized. To make it more user friendly, this variable is a string type. The appropriate strings corresponding to certain file types are stated below. 

If this variable is nil, but Particle_File is not, the program will immediately halt execution. Otherwise, if both are nil the program will halt execution if other variables are not appropriately initialized.


# Tables

`Particle_Table = {}`



# Suitable input format

### File formats

"Four Vector"

`E/c, P_x, P_y, P_z`

"Four Vector, with name"

`"Particle Name", E/c, P_x, P_y, P_z`

"Four Vector, with position"

`E/c, P_x, P_y, P_z, x, y, z`

"Four Vector, with name, with position" or "Four Vector, with position, with name"

`"Particle Name", E/c, P_x, P_y, P_z, x, y, z`

### Variables

* "Particle Name" = Name of Particle.

* E/c = Total Energy of particle.

* P_dimension = Momentum along a dimension.

* dimension = Position of particle in a certain dimension.



Note:

* E/c, P_x, P_y, P_z are in units of GeV/c

* Comma's should be interpreted as tabs

