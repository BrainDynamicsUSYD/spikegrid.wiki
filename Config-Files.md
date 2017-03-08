In spikegrid, config files are C header files.

This means that we don't need to write a parser etc. which keeps things simple.

The only minor problem is that each time the configuration changes you need to recompile.


Picking a config
==================

The config file you are using is stored in `whichparam.h`.  This file also does some trickery involving modifying the warnings present - in the config file we disable some warnings about float conversion which is useful if you are running the model in single precision mode (does this even work anymore?)


The easiest way to pick a new config is to remove this file (if it exists) and re-run `make`.

As part of the build process, you will get a shell based interactive window that allows you to pick the file which you will use as a config file.


Reproducing published results
=============================