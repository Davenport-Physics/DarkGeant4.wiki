# Variables

`Particle_File = "String"`

This variable will be used to inform DarkGeant4 what file ought to be loaded at runtime. 
If no file is given, or if the variable is never specified, it will take on the default value of nil. The program will halt execution if other variables are not appropriately initialized.

`Particle_File_Type = "String"`

Assuming Particle_File is not nil, the user must specify what file type shall be initialized. To make it more user friendly, this variable is a string type. The appropriate strings corresponding to certain file types are stated below. 

If this variable is nil, but Particle_File is not, the program will immediately halt execution. Otherwise, if both are nil the program will halt execution if other variables are not appropriately initialized.


# Tables

`Particle_Table = { Particle_Name = "String",
                    Particle_Position = {x, y, z} or function},
                    Momentum_Direction = {x, y, z},
                    Energy = E,
                    Number_Of_Events = NumOfEvents }`

* Particle_Name should be initialized as a string, to a known particle if the user did not specify a filetype with the "with name" modifier. PDG codes will be supported at a later date

* Particle_Position should be initialized as either a vector with three components, whose components specify the position that each particle will be generated at a point in space, or a function that will generate a set amount of positions. The latter option can allow for positions to be randomized or allow particles to be distributed according to a certain distribution function. The user must provide this if they did not specify a filetype with the "with position" modifier.

* Momentum_Direction should be initialized to a vector, if the user did not provide a filetype with momentum stored. Functions will be supported at a later date and upon request.

* Energy must be specified if the user did not provide a filetype that stores momentum. It must be a double, and has units of GeV.

* Number_Of_Events must be specified is the user did not provide a file. This variable must be an integer.

# Suitable input format

### File formats

"Four Vector"

`Event#: E/c P_x P_y P_z`

"Four Vector, with name"

`Event#: "Particle Name" E/c P_x P_y P_z`

"Four Vector, with position"

`Event#: E/c P_x P_y P_z x y z`

"Four Vector, with name, with position" or "Four Vector, with position, with name"

`Event#: "Particle Name" E/c P_x P_y P_z x y z`

### Variables

* "Particle Name" = Name of Particle.

* E/c = Total Energy of particle.

* P_dimension = Momentum along a dimension.

* dimension = Position of particle in a certain dimension.



Note:

* E/c, P_x, P_y, P_z are in units of GeV/c

* Comma's should be interpreted as tabs

