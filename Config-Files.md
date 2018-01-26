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

Outlined below are some published papers which used this model, along with their requisite config files - this will give the raw output but not post-simulation analysis.

1) `config/parametersADAM-jneuro_LIF.h`: Adam Keane and Pulin Gong. Propagating waves can explain irregular neural dynamics (2015). J. Neurosci, vol. 35, pp. 1591-1605.

2) `config/parametersADAM-LIF30.h`: Adam Keane, James Henderson and Pulin Gong. Mechanisms underlying dynamical cortical responses to external stimuli (2017). J. Royal Soc. Interface. Under Review. _For calculating Fig. 1, recording Delays of 50 instead of 20 are used in both of the above configs - see Features structure)._

Note that these parameter files use semi-non-dimensionalized units (only voltage in mV and time in ms included). While the biological parameter files also are included (with the biol suffix) they currently require additional hard-coded changes in the code to work. 
