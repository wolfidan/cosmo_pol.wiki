## **cosmo_pol** : a polarimetric radar forward operator for the COSMO model

### Description

_cosmo_pol_ is a forward polarimetric radar operator for the COSMO numerical weather prediction (NWP) model. Unfortunately it only works in Linux. Its main specifies are the following.

* Simulates measurements of *radar reflectivity at horizontal polarization*, *differential reflectivity*, *specific differential phase shift* and *Doppler variables*
* Takes into account _attenuation_, _atmospheric refraction_, _beam-broadening_,  and _partial beam-blocking_
* Works for *ground based or spaceborne* (GPM-DPR satellite radar) radar scans
* Includes a *new Doppler scheme*, which allows to estimate the full Doppler spectrum
* Includes a *melting scheme* which allows to represent the very specific polarimetric signature of melting hydrometeors.
*Works for both the *one-moment* and *two-moment* microphysical parameterizations of COSMO

### Installation

I highly suggest to use [Anaconda](https://repo.continuum.io/archive/Anaconda2-4.4.0-Linux-x86_64.sh) as a python distribution, as it will make the installation much easier.

Start by installing my other library [_pycosmo_](https://github.com/wolfidan/pycosmo) which is required to read the input COSMO files. Check the wiki to see how to install it. Most of the dependencies of *cosmo_pol* are also dependencies of *pycosmo*.

Then the only additional required dependency is [Py-ART](http://arm-doe.github.io/pyart/), a well known library for radar processing. 

Once the dependencies have been installed simply download the source code, go to the root directory, and run

```
sudo python setup.py install
```