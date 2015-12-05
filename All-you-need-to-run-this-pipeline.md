Packages needed: Most these packages can be obtained from SKA site [here](https://github.com/ska-sa/) 
Pyxis, sourcery [here](https://github.com/SpheMakh/sourcery/), Tigger, pyfits.

Files needed:   
1. Beam files in elwood: VLA beams : /home/sebokolodi/Pipeline-Sourcery/beams
                         MeerKAT beams:  /home/sebokolodi/Pipeline-Sourcery/meerkat_beams   
2. Observatory files in elwood: /home/sebokolodi/Pipeline-Sourcery/observatories

To run **pybdsm only** in pyxis-sourcery.py under function sim_cal() change findsources(reliability=True) to False.
To run **Sourcery**, make sure the function above has reliability findsources(reliability=False)


Command to run:  
   pyxis -x -S name.MS BEAMDIR=beams OUTDIR=outdirectoryname SYNTHESIS=0.5 SIMSEC=sim:real per_sim_cal[nms=1]



where: measurement set is given in this case by "name.MS", if not provided it will create its on measurement.


OUTDIR = out directory where your files will be directed to.


BEAMDIR = this is the directory you have saved the beam files 


SYNTHESIS = the length of observation in hours


SIMSEC: is the simulation configuration to use for making the sky models. For further setup see tdl.profiles 


per_sim_cal  is the main function and nms=1 means create a single sky model, if nms=10 ten models will be created.









