This macro reads in the `CTAflux_*.root` files (output of CTAflux.C) inside the subdirectories Gamma/, Electron/ and Proton/, and builds a single CTAflux_all.root file containing TH3F histograms (theta2 vs. hadronness vs. estimated energy) for each primary, and in which each event has been weighted using the value "weight" stored event-wise in the input files, in order to reproduce the target spectra for each primary as defined inside CTAflux.C

 It then proceeds to find optimal cuts (in theta2, hadronness and multiplicity) and to obtain the "standard performance root file" containing the results: differential sensitivity, angular resolution, energy resolution, collection area, background rates...

It is meant to be used **ONLY** for on-axis sensitivity calculation.

It can be called like this:

    root.exe -l -b -q "$MARSSYS/macros/CTAsensi2017.C+(5, \"array\", \"Version\")"

where the arguments are:
1. Time: Number of hours for which the flux sensitivity should be calculated
2. Name of the array to be appended to the output file name
3. Version name of the analysis to be appended to the output file name

The macro optimizes sensitivity only. It computes the minimum observable flux given the the gamma-ray, proton, and electron rates. 
The conditions for detectability are:
1. a minimum statistical significance of 5 sigma
2. at least 10 g-ray events 
3. that the gamma-ray excess must be at least a 5% (can be change by changing the value of the variable SignalMinBackgFrac) fraction of the residual background.

The most stringent condition is applied.
The conditions are applied separately per each energy bin. For each bin the flux is calculated for different multiplicities and cuts on hadronness and theta2. The best result is then use as final. 

Because of the optimization on sensitivity only, it might be possible to observe some "jump" in the other estimated performance, most likely the angular resolution.

 <br /> 

<br />

**Go to [Home](Home)**
