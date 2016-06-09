A description of what is available in the features struct in the config file.
The features object just tends to enable/disable things, which must then be given their more detailed parameters inside each layer.
The features object also contains a few variables which are independent of the layers, like the timestep.


### Recovery

use a recovery variable rather than a refractory period.  This is marginally more realistic, but a little more complicated.

### STDP

Activate spike-timing-dependent plasticity.  This also must be activated in each layer that wants to use it.  Activating STDP significantly increases CPU and memory usage of the model.

### STD

Activates short-term-depression.  This is based on the principle that each spike of the neuron uses up some "resources" in the cell, so that subsequent spikes have less effect on the post-synaptic neurons.

### Theta

Include a global regular oscillation.  Currently there is no spatial component.  While it is called theta, there is no need for the frequency to correspond to the theta band

### Random connections

Include connections between synapses that are determined randomly rather than using the spatially extended setup the rest of the model uses.  Noth this code assumes that the density of the random connections is relatively small, and performance may suffer with very large numbers of random connections.

### Timestep

The model timestep measured in milli-seconds

### Simlength

Time to run the simulation for (is this in milliseconds or timesteps?)

### Outprefix

Used to change the output directory

### Job

Used to specify the initial conditions of the run.  Can be used to sequentially run multiple different initial conditions within the same binary (see for example the parametersCANONICAL.h file for usage)

### ImageStim

Used for image based stimulus - this is very powerful see the imread folder for the various usages.  This can be used to create mazes etc.

### DisableWrapping

If you want to disable the periodic boundary conditions

### LocalStim

Not really used much, but applies an occasional local stimulus.

### output

Specify things you want to output as well as the format.

### UseAnimal

Used for a very rough simulation of place cells with a moving animal location