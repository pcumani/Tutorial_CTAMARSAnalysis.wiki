Macro to train a random forest for g/h separation in many-telescope configurations. The idea is to train a RF to be used for each individual telescope, but using information which is available from the stereo shower reconstruction

It is **NOT** possible to hadd the output as in the [DirLUT](Ctadirlookuptable) case.

The training can be run in parallel for each telescope type. It should be run once with several gamma and proton stereo files ("*_S.root") (usually between 10-30 files of each type depending on the telescope type and layout selected), get the statistic and re-run with the number of files needed to reach ~150000 images in each case (~200000 for diffuse). These number are read from the output of the process, for example:

    Statistics used for training (telescope-events):
    Tel type 1
    Gammas:  84375
    Protons: 24131

The job uses part of the 20% gammas and protons stereo files produced using only the DirLUT and EnergyRF previously trained (30% for the diffuse). The gamma files used for the training of the energy RF are **not** to be used in this step.

The macro can be run like this:

    root -l -b -q "${MARSSYS}/macros/CTAtrain.C+(\"*_S.root\", \"\", 2, kFALSE, kFALSE, 0, 6)"

Where the arguments are:
1. Input stereo files (wildcard allowed)
2. rcfile: if none is provided, the one in ${MARSSYS}/macros/ctatrain.rc is used
3. Production id - 1 (i.e. 2=Prod3)
4. kIsNorth: This argument is **NOT NEEDED** for Production 3 (telescope type index go from 0 to 6 both for N & S arrays)
5. Show graph
6. TelTypeFirst: First telescope type to compute (for Prod3, 0 = LST, 1 = NectarCam MST, 2 = Flashcam MST, ...)
7. TelTypeLast: Last telescope type to compute (for Prod3, 0 = LST, 1 = NectarCam MST, 2 = Flashcam MST, ...)

The g/h separation random forests will be calculated only for the telescope types between TelTypeFirst and TelTypeLast, both included. The output files are named RF_type{i}.root with {i} comprised between TelTypeFirst TelTypeLast.

An example of the gamma/hadron separation RF for the LST can be found in this repository, in the folder [Examples/](https://gitlab.com/pcumani/TutorialCTAMARSAnalysis/tree/master/Examples/)

 <br /> 

<br />

**Go to [Home](Home)**