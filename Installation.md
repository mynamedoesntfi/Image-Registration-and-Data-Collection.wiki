# Installation

1. Install all prerequisites (MATLAB, ImageJ, and MIJ). Note the directories to which you install them.

2. Download the scripts and the ImageJ folder from the GitHub repository (Either through the app, or in a .zip or .tar.gz from the website). 

3. Install the MATLAB scripts by placing them in a directory in your MATLAB path. By default,  
`C:\Users\[Your Username]\Documents\MATLAB` is on the path. The data can be placed there.

4. Install the ImageJ scripts by copying the entire ImageJ folder from the GitHub directory to the ImageJ installation folder. Explorer should ask for confirmation to merge the two folders. Accept it, and the ImageJ plugins and macros should be installed.

5. Copy the mij.jar file to `C:\Program Files\MATLAB\(Version Number)\Java\Jar`. You will need administrator privileges to copy to this directory.

6. Format your data
  1. Finish running the PCA script on all of your .tiff movies.
  2. Copy all .mat files containing the PCAparams structure as a variable to a single directory where you wish for all the images to be created
  3. While it is not necessary to delete any other files in this directory, you may do so if you wish

7. Your installation should be complete. The scripts can now be run in whatever directory you chose before.