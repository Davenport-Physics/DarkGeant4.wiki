**NOTE: Before starting be sure to have a working [Geant4](https://github.com/Davenport-Physics/DarkGeant4/wiki/Compiling-and-Installing-Geant4.9.6) and [DarkGeant4](https://github.com/Davenport-Physics/DarkGeant4/blob/master/README.md) install.**

# Introduction

DarkGeant4 is built and designed to be highly configurable and user centric. This is accomplished by the use of four different Lua scripts that are designed to be human readable.

It may be a good at this time to familiarize yourself with [these](https://github.com/Davenport-Physics/DarkGeant4/wiki/Lua-Configuration) four scripts.

# Runtime arguments

Pass the following command if you wish to have DarkGeant4 open a Geant4 rendering window. Note, rendering will cause your simulation to run for a longer period of time. In some cases, Geant4 may not be able to render your simulation if given a large enough world volume.

`-vis`

Pass the following command if you wish to have DarkGeant4 limit the information outputted to the terminal. Note, outputting data to the terminal will cause your simulation to run for a longer period of time.

`-lim-output`

Pass the following if you wish to have DarkGeant4 load a specific module of configuration.

`-module <module name>`

To specify the amount of threads you wish DarkGeant4 to use during simulations, pass the following command

`-num-threads #threads`

where #threads must be an integer value greater than or equal to 1.


# Default DarkGeant4 run

Running the following command will run the Lua scripts under /config

`./DarkGeant4`

# Modules

Early in the development of DarkGeant4 we decided that Lua scripts would be utilized to provide runtime configuration. This afforded us the ability to access a fully functioning programming language that provides things such as functions/subroutines, loops, primitive data types etc. Utilizing those features provides DarkGeant4 an previously unseen amount of flexibility in the information we're capable of generating and configuring.

There are four Lua scripts found in the default /config directory. Further, there is a module directory where user defined directories reside. These user directories have their own set of Lua config files that are completely independent and separate from the default config and from other modules.

To run a particle module at runtime, use the following argument

`-module <module name>`

**Example usage**

Suppose we want to load the module JB with local path /config/module/JB. We would type the following command

`./DarkGeant4 -module JB`

# Directories included in DarkGeant4

### /src

Where DarkGeant .cxx files are stored.

### /include

Where DarkGeant .hh files are stored

### /config

Where default Lua config files are stored. Included within the scripts is fairly comprehensive but concise documentation.

### /config/module/*

Where user specified Lua config files are stored.

### /scripts/*