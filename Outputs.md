### Output Methods (`.method`):

An enum with these values:

- **PICTURE** A sequence of PNG images.  These outputs use the MATLAB jet color map, with maximum and minimum values of the color axis defined in the code.  Hopefully these definitions are correct.
- **TEXT** Comma separated values.  One line / time the output function is called
- **CONSOLE** Output a picture to the console (not particularly useful, but a cool effect)
- **SPIKES** Special output format for spikes as text
- **VIDEO** Output video with one frame / time the output function is called
- **GUI** Make the output visible when running the code.  Suppress this with `-n` as a command line argument

###What will be output (`.Output`)

This is a string describing what will be output.  In general can be postfixed with a layer number.  Multiple different options

### How often to do output (`.Delay`)

Integer describing output frequency.  Measured in time steps (I think)

This should be renamed to Period or similar

### An optional Overlay (`.Overlay`)

This will print a calculated number to show where the simulation is.  Most useful in video mode.  Currently not many options.

You probably either want to use `"Trialno"` or leave this out.