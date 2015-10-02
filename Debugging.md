##A guide to debugging some problems in spikegrid

###first steps

try running `make clean` and then `make`.  This will be useful in case the makefile failed to update a file that was changed.  

If this still fails, carefully read over the ouput from `make`.  It may have some hints.

Try running `make clean` then `make debug` this will produce an un-optimised build (much slower).  This can be useful.

If you are getting segfaults, try running the code under `valgrind` with `valgrind ./a.out -n` (use `-n` to hide the graphics for a little bit of extra speed).  Note valgrind is VERY slow, so if you can use `gdb` instead, you may have better luck.  You can get valgrind to break into gdb on an error, which may be useful


###undefined symbols

     ./a.out: symbol lookup error: /PATH/spikegrid/out.o: undefined symbol: CurrentShortestLag

This can be caused by an over-aggressive optimizer.  It seems to happen far more often on Ubuntu compared to anywhere else.  It seems to happen with small functions that are used in both the C and C++ code.  I think that the function gets inlined into the C code, so there is no symbol for the C++ code to find.

**To fix it:** add `__attribute__((used))` to the function declaration in the `.h` file