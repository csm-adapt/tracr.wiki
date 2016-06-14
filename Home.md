# tracr

Tomography Reconstruction Analysis and Characterization Routines (tracr) are modules to analyze X-ray tomography data.

## Authors

Branden Kappes (bkappes@mines.edu)  
Andrew Petersen (apeterse@mines.edu)  
Henry Geerlings (henrygeerlings@mines.edu)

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