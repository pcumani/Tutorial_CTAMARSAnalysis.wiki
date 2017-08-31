This macro processes all the CTA stereo files following a naming convention (see below) found in the current directory, with runnumbers between XXXX (firstrun) and YYYY (lastrun), and produces an output file called CTAflux_XXXXtoYYYY.root. If *firstrun>lastrun* it will then process all the stereo files in the current directory. 

Only the files named as:
* `<particle name>_*_run<run number>_*_S.root`: Konrad's naming convention
* `<particle name>_*_run<run number>_S.root`: GRID-prod naming convention!
* `<particle name>*_S.root`: DESY's naming convention

and present in the current directory are actually processed.

The output contains a few histograms of hadronness, estimated energy and hadronness, but most relevant is that it contains an "Events" tree with the most relevant event information, plus a "weight" which is the one needed to get the right fluxes for the different primaries: gammas (HEGRA-like Crab spectrum), protons (BESS spectrum) and electrons (rough spectrum based on Fermi data). 

The output can **NOT** be hadd afterward.

For later processing it is convenient to run this macro separately for the gammas, the electrons and the protons, and keep the outputs in different subdirectories (i.e. Gammas/ Protons/ Electrons/ ). 

The macro can be run as (for off-axis analysis):

    root -l -b -q "${MARSSYS}/macros/CTAflux.C+(1,0,\"./Gamma/.\",1)"

or as (for on-axis analysis):

    root -l -b -q "${MARSSYS}/macros/CTAflux.C+(1,0,\"./Gamma/.\")"

The arguments are:
1. firstrun: Number of the first run to be processed
2. lastrun: Number of the last run to be processed
3. Output directory: **ATTENTION** be sure to create, if necessary, the output directory before running the macro
4. kOffAxis: Please set kOffAxis to kTRUE **only** if you are processing diffuse gammas for obtaining the off-axis point-like sensitivity. You can also set it to kTRUE to process the corresponding protons and electrons (theta^2 Cut for filling hadronness histograms of electrons and protons will be looser), though this will not affect the final result calculatd by CTAsensi_offaxis.


 <br /> 

<br />

**Go to [Home](Home)**
