# tracr

Tomography Reconstruction Analysis and Characterization Routines (tracr) are modules to analyze X-ray tomography data.

## Authors

Branden Kappes (bkappes@mines.edu)  
Andrew Petersen (apeterse@mines.edu)  
Henry Geerlings (henrygeerlings@mymail.mines.edu)

## Development Discussion

    tracr/
      +- bin/
      |  +- threshold/ # Andy's MATLAB thresholding routine
      +- doc/
      +- test/
      +- tracr/
      |  +- distribution/
      |  |  +- pair_correlation.py
      |  |  +- orientation.py
      |  +- io/
      |  |  +- read.py
      |  |  +- write.py
      |  |  +- tif/
      |  |     +- read.py
      |  |     +- write.py
      |  |     +- util.py # split into frames, combine into stacked, etc.
      |  +- metrics/
      |  |  +- com.py
      |  |  +- volume.py
      |  |  +- eccentricity.py
      |  +- transform/
      |  |  +- cylindrical.py
      |  |  +- threshold.py
      |  +- tracr.py
      +- setup.py
      +- README
      +- LICENSE

## Thresholding

### The thresholding routine implemented is a bi-level Otsu algorithm. Even with 3 more/less distinct classes of XCT data (outer corners [0], ambient air [low], actual sample [high]), the amount (or size) of sample in the XCT frame significantly influences where a tri-level Otsu defines thresholding values for maximum inter-class variance. That is, with not enough sample in the frame, the second threshold may be placed between the corners/air intensity peaks rather than between the air/sample intensity peaks. 

Since we will most likely always have air/sample peaks, a bi-level Otsu has consistently shown to provide more useful thresholding values that do not depend on sample size so heavily. 