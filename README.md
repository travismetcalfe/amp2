# AMP2
Asteroseismic Modeling Portal

Version 2.1 of the AMP science code is built around the MESA stellar evolution code (version 26.04.1), the 
GYRE pulsation code (version 9.1.1) and an update to EM (version 2.0) that allows for fitting the frequency
separation ratios rather than the individual frequencies. A sample input file (obs.dat) is included.

git clone https://github.com/travismetcalfe/amp2 amp2.1

and follow the installation instructions in INSTALL.

________________________________________________________________________________________________________________
If you use AMP2 for a publication, please cite Metcalfe et al. (2023):

@ARTICLE{Metcalfe2023,
       author = {{Metcalfe}, Travis S. and {Townsend}, Richard H.~D. and {Ball}, Warrick H.},
        title = "{Overview and Validation of the Asteroseismic Modeling Portal v2.0}",
      journal = {Research Notes of the American Astronomical Society},
     keywords = {Asteroseismology, Open source software, Stellar physics, Computational methods},
         year = 2023,
        month = aug,
       volume = {7},
       number = {8},
          eid = {164},
        pages = {164},
          doi = {10.3847/2515-5172/acebef},
archivePrefix = {arXiv},
       eprint = {2307.16247},
 primaryClass = {astro-ph.SR},
       adsurl = {https://ui.adsabs.harvard.edu/abs/2023RNAAS...7..164M},
      adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}
