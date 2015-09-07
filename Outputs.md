# Output Methods (`.method`):

An enum with these values:

- **PICTURE** A sequence of PNG images
- **TEXT** Comma separated values.  One line / time the output function is called
- **CONSOLE** Output a picture to the console (not particularly useful, but a cool effect)
- **SPIKES** Special output format for spikes as text
- **VIDEO** Output video with one frame / time the output function is called
- **GUI** Make the output visible when running the code.  Suppress this with `-n` as a command line argument

#What will be output (`.Output`)