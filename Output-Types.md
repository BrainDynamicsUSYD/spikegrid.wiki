##Picture

A sequence of PNG images.  These outputs use the MATLAB jet color map, with maximum and minimum values of the color axis defined in the code

##Text

Creates a single massive file with data.
Data is comma separated.
Each row represents a row of neurons (typically).
As a result, to get data from a single run of the output you need to chunck the data in n row blocks


##Console

draw pretty pictures to the console directly (quite gimmicky)

##Spikes

Special output format for spike data.
Data is in the form

    x1,y1:x2,y2

`(x1,y1)` is coordinates of a neuron which spiked.

Each line is a timestep.

##Video

Create a video (basically just glues the PNG files together for you, but much easier to view

##Gui

Enable live viewing of the output - format similar to Picture/video.

Is automatically disabled in sweeps or by using the `-n` command line argument