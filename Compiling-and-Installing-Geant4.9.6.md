# Under Construction
***

## Appropriate CMake Command

`cmake -DGEANT4_INSTALL_DATA=ON -DGEANT4_USE_OPENGL_X11=ON ../`

## Environment Variables

Not a necessary variable to have, but it certainly makes building DarkGeant4 easier to manage.

`export GEANTDIR=/home/<username>/Software/geant4.9.6.p04`

Absolutely necessary to run all but the most simplest of simulations

`export G4LEDATA=/usr/local/share/Geant4-9.6.4/data/G4EMLOW6.32`

note, while these variables ought to be set, their paths might vary depending on your system. Be aware of that!