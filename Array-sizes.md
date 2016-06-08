So there are two functions in `src/sizes.h`, which might seem a little odd:

    static inline size_t Conductance_index(const coords in) {return (size_t)((in.x+couplerange)*conductance_array_size)+in.y+couplerange;}
    static inline size_t grid_index(const coords in) {return (size_t)(in.x*grid_size) + in.y;}

The purpose of `grid_index` is simple - in C arrays are 1 dimensional, and `grid_index` calculates the correct index to access an array given some coordinates.



`conductance_index` is more complex.  Some arrays (notably things to do with conductance) contain more elements than the number of neurons being simulated.  This is done so that the boundary conditions can be modelled more easily.
In particular, the code for adding spikes becomes much simpler - essentially we add little strips around the edge of the grid of neurons and then use the `fixboundary` function to fix the boundary wrapping up afterwards.  There is also some performance boost from doing it this way.  `conductance_index` correctly calculates the 1D index in these arrays for a given coordinate.

For people writing new code, `grid_index` is almost always the correct choice, and if you are unsure, try that first.


