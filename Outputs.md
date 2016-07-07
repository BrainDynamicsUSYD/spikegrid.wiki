### Output Methods (`.method`):

see detailed documentation here: https://github.com/BrainDynamicsUSYD/spikegrid/wiki/Output-Types


###What will be output (`.Output`)

This is a string describing what will be output.  In general can be postfixed with a layer number.  Multiple different options

### How often to do output (`.Delay`)

Integer describing output frequency.  Measured in time steps (I think)

This should be renamed to Period or similar

### An optional Overlay (`.Overlay`)

This will print a calculated number to show where the simulation is.  Most useful in video mode.  Currently not many options.

You probably either want to use `"Trialno"` or leave this out.