This macro will train the direction lookup table using the star files produced by CHIMP. 

For the DirLUT it is possible to parallelize the jobs on a subsample of files and then merge resulting root files using `hadd`. It trains all telescope types at the same time. 

File used to train the DirLUT can be used later to train the RFs.

In the official production the jobs in total use the full 20% CHIMP gammas sample produced by Luisa (30% gamma-diffuse). It should be run on North and South pointing separately.

The individual files created by each job should then be downloaded and hadd to have the final DirLUT.

To run it use:

    root -l -b -q "${MARSSYS}/macros/CTADirlookuptable.C+(\"*_I.root\", 2, kFALSE)"

the arguments are:
1. Input files (wildcard allowed)
2. Production id - 1 (i.e. 2=Prod3)
3.  kIsNorth: This argument is NOT NEEDED for Production 3 (telescope type index go from 0 to 6 both for N & S arrays)

The output file is always `./DirLUT.root`, so remember to rename it in case of parallel executions.

An example of the direction lookup table for north pointing can be found in this repository, in the folder [Examples/](https://gitlab.com/pcumani/TutorialCTAMARSAnalysis/tree/master/Examples/)


 <br /> 

<br />

**Go to [Home](Home)**