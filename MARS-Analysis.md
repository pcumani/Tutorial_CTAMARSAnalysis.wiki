![mars5](/uploads/bcd8dc2d4117e9a14e5afdd1ae550c15/mars5.png)
**Fig. 1** MARS analysis workflow. The initial simulation dataset is subdivided into several subsamples, that are used as input for the different steps of the workflow. Each colored box represent a step of the workflow, running one or two applications sequentially, on a given dataset. White boxes represent the output of the training steps. ("The Cherenkov Telescope Array production system for Monte Carlo simulations and analysis", L. Arrabito et al., CHEP 2016 proceeding)

<br /> 

After converting all available simtel.gz files (usually gamma, proton and electron) to root files using CHIMP (up to "star" level, as "*_I.root" files), a full CTA analysis using MARS is composed by the following steps (see figure above):

1. Train the [DirLUT](Ctadirlookuptable)  (using gamma "star" files "*\_I.root") 
2. Compute [stereo](Ctastereo) information with the DirLUTs  (gamma files "*\_I.root" -> "*\_S.root")
3. Train the [energy RFs](CTAtrainEnergyRF) using the created stereo files (using gamma stereo "*\_S.root" files)
4. Compute [stereo](Ctastereo) information with the DirLUTs and the energy RFs (gamma and proton files "*\_I.root" -> "*\_S.root")
5. Train the [gamma/hadron separation RFs](CTAtrain) (using gamma and proton stereo "*\_S.root" files)
6. Compute [stereo](Ctastereo) information with the DirLUTs and all the RFs (all remaining gamma, proton and electron files "*\_I.root" -> "*\_S.root")
7. Create the [flux files](CTAflux) (using stereo "*\_S.root" files)
8. Compute the [sensitivity](CTASensi) (using all flux files)

The files used in the training of DirLUTs and RFs should not be used in the analysis. Usually, for a big MC production, from the total generated statistics a 20% (30% in case of diffuse analysis) is reserved for training and the remaining for the analysis. The exception being the electrons for which all the statistic is used only for the analysis.

Point 1 and 2 make use of the full *gamma* training sample. For point 3, only the least amount of *gamma* files (from the same 20% sample of the total) to reach ~100000 images are used. The files used at this step are **not** to be used in the subsequent steps. Step 4 and 5 use *gamma* (again, not the same as the ones used in the training of the energy RF but from the same 20% sample of the total) and *proton* files. The number of files used is enough to reach a total of ~100000 images of both gammas and protons to be used in the training.

Steps from 6 to 8 are computed using the full 80% gamma, proton and electron sample dedicated to analysis.

To each type of telescope is uniquely associated an identification number:

|  |   id  |
|----------|:-------------:|
| LST | 0 |
| MST - Nectarcam | 1 |
| MST - Flashcam | 2 |
| SST - 1mDC | 3 |
| SST - GCT | 4 |
| SST - ASTRI | 5 |

This telescope type id has not to be confused to the number associated to each single telescope , which may vary from production to production. 

For example:

![Layout_3HB89-TS-BB2L-ND](/uploads/c70e7a8ea1a60a03fd13f2da431232e5/Layout_3HB89-TS-BB2L-ND.png)

In this image the different color refer to the telescope type:
* Type 0 (LSTs): black
* Type 1 (MST - Nectarcam): red
* Type 3 (SST - 1mDC): blue

while the number on the markers refer to the single telescope. These same number are used also in the name of the TTree of the star and stereo files to discriminate the information related to the different telescopes and are to be used in the creation of the candidates list.
 
<br /> 

<br />

**Go to [Home](Home)**