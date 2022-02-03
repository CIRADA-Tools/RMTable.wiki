# RMTable

RMTable is a Python3 package for radio astronomy. It's purpose is to facilitate the creation, access, and manipulation of Faraday rotation measure catalogs in the RMTable format, as defined by Van Eck et al. 2022 (in prep).

The package defines the rmtable class, which serves as a wrapper around an Astropy Table and ensures that all the necessary columns are included.

This repository also contains the consolidated RM catalog, in the RMTable format. This catalog is free for anyone to use, although we request that if you publish any work using the catalog, please explicitly state which version of the catalog you have used, provide a link to repository, and cite the catalog description paper (Van Eck et al. 2022) once it is published.



## Installation
This package has not yet been released through PyPi (soon!). For now, it must be downloaded [(here)](https://github.com/CIRADA-Tools/RMTable/archive/refs/heads/master.zip) and included in your Python path manually.

Dependencies: astropy, numpy

## Usage
To add the package to your Python path and import it, use the following code (substituting in the directory where you've downloaded RMTable):  
`import sys`  
`sys.path.append('/path/to/RMTable/')`  
`import rmtable as RMT`

The main functions are listed here (add link to function page).

Examples of common uses of the package are here (add link to examples page)


