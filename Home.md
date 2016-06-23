Welcome to the wiki for Image Registration and Data Collection in MATLAB and ImageJ  


# What is it

This is a collection of scripts and functions in MATLAB, as well as modified ImageJ plugins and macros that are created specifically for taking input from PCA and creating images of the standard deviation projections. These images are then aligned and the points required for the alignment are outputted into a .mat file in the directory.  

These are designed to work on multiple sets of data in the same home folder. One set will work fine, but multiple sets in different locations will need to be run multiple times in each individual location.

# How to use it

## Prerequisites

There are multiple prerequisites required for these scripts to function correctly.

* [MATLAB](http://www.mathworks.com/products/matlab/) - This is required to run all of the scripts

* [ImageJ](imagej.nih.gov/ij/) - This is necessary only for image registration. If you do not plan on doing image registration using TurboReg, this is not required

* [MIJ](bigwww.epfl.ch/sage/soft/mij/) - This enables ImageJ to run in a JVM inside MATLAB. In order to close any ImageJ windows, MATLAB needs to be closed.

## Installation

See [[Installation|Installation]]