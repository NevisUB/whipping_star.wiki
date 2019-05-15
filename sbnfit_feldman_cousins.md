## A quick document on running the prepackaged `sbnfit_feldman_cousins` executable.

The  possible arguments for this are currently:
```
--- Required arguments: ---
        -x      --xml           Input configuration .xml file for SBNconfig
        -t      --tag           A unique tag to identify the outputs [Default to TEST]
        -m      --mode          What mode you want to run in. Arguments are:
                        --       gen : Generate the preoscillated spectra for all mass-splittings
                        --       genbkg : Generate a background only spectra for all mass-splittings
                        --       feld : Perform a full feldman cousins analysis
                        --       test : Just a testbed. Can be ignored
--- Optional arguments: ---
        -s      --stat          Stat only runs
        -h      --help          This help menu.
```

## Running this with the packaged SBN example, for GPVM running (only tested on uboone ones at the moment)