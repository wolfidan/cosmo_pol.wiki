## **cosmo_pol** : a polarimetric radar forward operator for the COSMO model

### Description

_cosmo_pol_ is a forward polarimetric radar operator for the COSMO numerical weather prediction (NWP) model. Its main specifies are the following.

* Simulates measurements of *radar reflectivity at horizontal polarization*, *differential reflectivity*, *specific differential phase shift* and *Doppler variables*
* Takes into account _attenuation_, _atmospheric refraction_, _beam-broadening_,  and _partial beam-blocking_
* Works for *ground based or spaceborne* (GPM-DPR satellite radar) radar scans
* Includes a *new Doppler scheme*, which allows to estimate the full Doppler spectrum
* Includes a *melting scheme* which allows to represent the very specific polarimetric signature of melting hydrometeors.
*Works for both the *one-moment* and *two-moment* microphysical parameterizations of COSMO

### Installation

I highly suggest to use Anaconda as a python distribution. 
Start by installing my other library _pycosmo_ which is required to read the input COSMO files. Check the wiki to see how to install it.
