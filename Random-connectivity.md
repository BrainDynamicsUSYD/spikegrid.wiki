The model has random connectivity.

Performance wise, it is assumed that the density of these connections is low, as they are stored in what is kind of a sparse matrix.

For high densities, it is probably worth adding some more code that adds whole matrices to the network.

I imagine that in this context, high is probably something like each neuron is connected to 25-50% of the other neurons, but I haven't really tested.

There is also the facility to have random connections only coming from certain neurons.