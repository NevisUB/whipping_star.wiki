## .xml configuration 

At the core of SBNfit is the concept of a experimental measurement or spectra defined in the `SBNspec` class. The exact measurement is defined in an .xml file that is used consistent across all SBNspec's and derivative classes to ensure correct bookkeeping for collapsing covariance matrices in the case of large numbers of side-by-side fits. 


### Mode
The `mode` is a user definable way to split datasets across based on some physically motivated choice, or different beam configurations. Some examples could include:
* Neutrino and/or Anti-Neutrino horn mode
* BNB beam and/or NuMI beam
* With/without cosmic ray tagger (CRT)

At the moment every detector,channel and subchannel is reproduced identically across each mode although a feature allowing differences is upcoming.

 
They are constructed in the .xml configuration via the tag: 

`<mode name="nu" use="1"/>`


`<mode name="nubar" use="1"/>`

with attributes `name` which is a unique string to identify it and `use` which can be used to turn the mode on and off quickly. 


### Detectors
This allows for multiple detector combined fits
e.g
* MiniBooNE + MicroBooNE
* SBN: SBND +/ uBooNE +/ ICARUS
* DUNE near +/ far detector
* SBN + DUNE 

In reality this could be accomplished by adding additional modes but splitting as such aids in administrative and bookkeeping the spectra. As with the `mode` every detector must contain the same channels and subchannels is reproduced identically across each mode although a feature allowing differences is upcoming.



### Channels

### Subchannels

Each individual subchannel for each mode and detector is stored internally as a TH1D and used later to construct the covariance matrix. Each TH1D is defined uniquely by the naming convention `mode_detector_channel_subchannel` .

## Deciding on the modes 