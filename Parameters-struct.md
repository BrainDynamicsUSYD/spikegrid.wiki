#objects that are in the parameters struct

Some more explaination is in the wiki artictle for features

Of these only `couple, potential` and `skip`  are required with the rest being optional

### couple

controls how the neurons are connected to each other

### potential

controls the dynamics of a neuron, the different voltages etc.

### STDP, STD,theta,recovery,random,Stim

control dynamics of these things - see the (to be written) wiki articles on these for more info.

### skip

Controls which neurons in a layer are active.

When `skip>0`, only one in `skip^2` neurons are active.

When `skip<0` the situation is a little more complicated but essentially you get the inverse of the case where skip has the same magnitude but is positive.

Some examples for skip:

| Spik layer1        | Skip layer2           | ratio  |
| ------------- |-------------| -----|
| 1      | 1 | 1:1 |
| 1      | 2      |   4:1 |
| -2 | 2      |    3:1 |