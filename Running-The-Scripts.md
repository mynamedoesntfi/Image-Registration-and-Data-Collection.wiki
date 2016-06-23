# Running The Scripts

Before you run the scripts, make sure all of the installation steps have been done. 

## Preparing the script files

In the script files, many of these directories are already put in place. These need to be changed to fit what you've done for your installation, and your particular MATLAB version and computer.

### createImages

In `createImages`, change the lines beginning in `javaaddpath` to have the correct path to `mij.jar` and `ij.jar`. This should only require you to change the version number in the path (if your version is not R2015a).

Change the line beginning with `MIJ.start` to have the correct path to your ImageJ installation. This is **the most important step for image registration**. If ImageJ does not start or load the correct plugins, this is the line you must check first.

### sortandregister

In `sortandregister.m`, change the line beginning with `macro_path` to have the correct path to the StackRegMacro.ijm file. This is located in the `\macros\` directory of the ImageJ installation.

## Running the script

Use the cd command to change directory to the location of your .mat files (the files you wish to turn into images and register).

To run the script, simply type
```
createImages
```

The rest of the script should be automated. If it is not for any reason, run the scripts in this order:
```
createImages --> sortandregister --> formatCSV(foldername)
```