##A guide to debugging some problems in spikegrid

###undefined symbols

     ./a.out: symbol lookup error: /PATH/spikegrid/out.o: undefined symbol: CurrentShortestLag

This can be caused by an over-aggressive optimizer.  It seems to happen far more often on Ubuntu compared to anywhere else.  It seems to happen with small functions that are used in both the C and C++ code.  I think that the function gets inlined into the C code, so there is no symbol for the C++ code to find.

**To fix it:** add `__attribute__((used))` to the function declaration in the `.h` file