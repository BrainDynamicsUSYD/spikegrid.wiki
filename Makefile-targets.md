##A guide to some of the makefile targets in Spikegrid:

### `make`

Will create the base binary

### `make clean`

Will remove all compiled binaries.  Can be useful if you get weird compile errors

### `make matlab`

Will produce a binary that matlab can use.  Once this is done, the function `conductance` will exist in any MATLAB instance that is open in the directory.

Note **If you have issues with this producing non-working mex files, try running the make from within matlab withi`!make matlab`.  It sometimes fixes problems related to environment variables**

### `make run`

Compile and run the binary in one step

### `make debug`

Unoptimised build.  Useful for debugging

### `make TEST` 

compile against a standard config file and test output.  Always run this if you change the core code

This has some issues at the moment that need to be fixed

### `make docs`

produce doxygen documentation

### `make yossarian.csh`

produce a file for qsub.  This is based on the sweep parameters for your config file.

### `make submit`

Do everything to submit a job to yossarian

###other targets

mostly internal - probably don't need to call directly