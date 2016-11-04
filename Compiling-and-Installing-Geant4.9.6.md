# Under Construction
***

## Configuration and Compilation

### Configuration using CMake

`cmake -DGEANT4_INSTALL_DATA=ON -DGEANT4_USE_OPENGL_X11=ON ../`

### Compilation

`make -j<number of cpu cores>`

`make install`

## Environment Variables

### Absolutely Necessary

`export G4LEDATA=/usr/local/share/Geant4-9.6.4/data/G4EMLOW6.32`

### Might be necessary depending on your operating system (RHEL6/7)

`export G4LEVELGAMMADATA=/usr/local/share/Geant4-9.6.4/data/PhotonEvaporation2.3`

`export G4SAIDXSDATA=/usr/local/share/Geant4-9.6.4/data/G4SAIDDATA1.1`

### Helpful
Not a necessary variable to have, but it certainly makes building DarkGeant4 easier to manage.

`export GEANTDIR=/home/<username>/Software/geant4.9.6.p04`


note, while these variables ought to be set, their paths might vary depending on your system. Be aware of that!

# Red Hat Enterprise Linux 6

So thankfully everything you need to build Geant4.9.6 and DarkGeant4 are mostly in the standard repositories. However you want to enable the [EPEL](https://fedoraproject.org/wiki/EPEL) repository to get cmake3.x

Make sure you install cmake3 instead of just plain cmake, otherwise yum will download version 2.8 which is missing important lua configuration files.

Setting an alias might also by appropriate for cmake3

`alias cmake="cmake3"`

# Red Hat Enterprise Linux 7

Enable [EPEL](https://fedoraproject.org/wiki/EPEL) to get cmake3.x

## Modifying your CMakeLists.txt file

Change this line

`target_link_libraries(DarkGeant4 ${Geant4_LIBRARIES} ${LUA_LIBRARIES})`

to

`target_link_libraries(DarkGeant4 -lGLU -ldl ${Geant4_LIBRARIES} ${LUA_LIBRARIES})`

## Manually install dependencies

`expat-devel
libX11-devel
libXmu-devel
mesa-libGL-devel
mesa-libGLU-devel`

