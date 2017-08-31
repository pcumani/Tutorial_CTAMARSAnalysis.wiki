![stereo](/uploads/10065e2ac67bd146c6f81361896910ef/stereo.png)

Macro to compute stereo information from the parametrized images produced by Chimp with the -staroutput option ("*\_I.root" files) and the DirLUT.

It can be run in three modes:
1. *Only with the DirLUT*: the output files are used by **[CTAtrainEnergyRF](CTAtrainEnergyRF)** to train the energy random forests. An example of the output file can be found in this repository, in the folder [Examples/Stereo/OnlyDirLUT](https://gitlab.com/pcumani/TutorialCTAMARSAnalysis/tree/master/Examples/Stereo/OnlyDirLUT)
2. *With DirLUT and Energy RFs*: the output files are used by **[CTAtrain](CTAtrain)** to train the gamma/hadron separation forests
3. *With DirLUT, Energy and g/h RFs*: the output files are used by **[CTAflux](CTAflux)** to create the flux files to later compute the sensitivity.  An example of the output file can be found in this repository, in the folder [Examples/Stereo/LUTsRFs](https://gitlab.com/pcumani/TutorialCTAMARSAnalysis/tree/master/Examples/Stereo/LUTsRFs)

The DirLUT and RFs need to be in the same folder where the macro is run (with the same file names they were generated).

To run it:

    root -l -b -q "${MARSSYS}/macros/CTAstereo.C+(\"*_I.root\", \"Prod3_Candidates.txt\", 0x07, 0.8, 50., 2, kFALSE)"

The arguments are:
1. Input files (wildcard allowed)
2. Candidates list: it's a text file containing the layouts (with a different name for each one of them) with the telescope ids which will be analysed (see for example the file `${MARSSYS}/mcta/Prod3_Paranal_3HB8_candidates.txt`) In the case of mode 1 and 2 a file containing only one layout with all the simulated telescope id is necessary, e.g.:
```
    # A line with the candidate name followed by another line with its telescope ids:
    3HB9All
    1 2 3 4 5 6 7 8 9 10 11 
```
**ATTENTION**: while completely empty line between two layouts are allowed, if spaces are present on these line it will crash the macro. The suggestion is then to not leave a blank line between one layout and the other or at the bottom of the file. E.g.:
```
# A line with the candidate name followed by another line with its telescope ids:
3AL4
5 6 7 8
3AL2-56
5 6
3AL2-57
5 7
```
3. Triggermask: refers to the selected individual telescope-trigger type used for the analysis (not stereo)
4. Maxdist: The stereo parameters are calculated using only the telescopes which fulfill these conditions: *size > minsize*  and *distance of image CoG to camera center < maxdist * camera_radius*
5. Minsize: The stereo parameters are calculated using only the telescopes which fulfill these conditions: *size > minsize*  and *distance of image CoG to camera center < maxdist * camera_radius*
6. Production id - 1 (i.e. 2=Prod3)
7. kIsNorth: This argument is NOT NEEDED for Production 3 (telescope type index go from 0 to 6 both for N & S arrays)

If run in mode 1 or 2 the output files (named `<input filename>_S.root`) will be put in the folder `stereo_All`. If run in mode 3 the output files of the different layouts will be put in the corresponding `stereo_Subarray<layout name>`

 

 <br /> 

<br />

**Go to [Home](Home)**