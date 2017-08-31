To use Dirac you need a GRID certificate and be part of the [CTA virtual organization](https://forge.in2p3.fr/projects/cta_dirac/wiki/CTA-DIRAC_Users_Guide#Getting-your-Grid-identity).

If you have any problem you can report them in the redmine issue page: https://forge.in2p3.fr/projects/cta_dirac/issues

You can install a custom version of CHIMP, MARS or ROOT in Grid to be used by the running jobs.

It is strongly advise to [replicate in different storage element](https://forge.in2p3.fr/projects/cta_dirac/wiki/CTA-DIRAC_Users_Guide#Replicate-an-existing-LFN-to-another-Storage-Element) the files that are going to be used by several jobs (in particular Chimp, MARS, ROOT, DirLUTs and RFs). This can be done by using the command `dirac-dms-replicate-lfn`

Example:

    dirac-dms-replicate-lfn /vo.cta.in2p3.fr/user/[initial]/[username]/test.txt DESY-ZN-Disk

 <br /> 

To give you an idea of how a complete analysis using Dirac can be performed, here's how we obtained the Prod3 results for on-axis observations (see also the [MARS Analysis page](https://gitlab.com/pcumani/TutorialCTAMARSAnalysis/wikis/MARS-Analysis)):

1. Upload three tarball to Grid containing respectively the uncompiled code of ROOT, MARS and Chimp  
2. Launch jobs to compile the codes in a Grid site and storing the full compiled code in a tarball. Be sure to:
  * Use the just compiled version of ROOT to compile MARS and Chimp
  * Deleting the `*.cc` and `*.cxx` from the MARS compiled directory before creating the tarball and delete the uncompiled code right after. This passage is necessary because files in Grid are accessible also to people not in MAGIC
  * Include in the tarball also the file `.rootrc` with the links to the MARS libraries
3. Open a redmine issue about the analysis you want to perform, adding the Grid paths to the ROOT/MARS/Chimp version you want to use in the analysis
4. Ask the MC group (Luisa in our case) to run Chimp on a gamma sample of 20% of the total (for the training)
5. Launch several jobs in parallel, each of which training the DirLUTs with a subsample of the total training sample
6. Download all the resulting DirLUT and combine them using hadd
7. Upload the resulting final DirLUT to Grid
8. Launch jobs to run CTAstereo on ~half of the training sample using the just trained DirLUT (or ask somebody to do it through redmine, slower and not very nice ;) ) using a candidate list containing only one layout with all the telescope ids
9. Launch jobs using 10 to 30 of these stereo files to train the energy RF, one job per telescope type
10. Look at the output of the training and calculate how many files are necessary to obtain the same statistic for each telescope type (~100000 images)
11. Relaunch jobs using the appropriate number of stereo files to train the energy RF. Again, one job per telescope type
12. Ask the MC group (Luisa in our case), after providing the path to the energy RFs (and the candidate list containing only one layout with all the telescope ids if not done before), to run Chimp and CTAstereo on the same gamma sample as before and a sample of 20% protons
13. Launch jobs using 10 to 30 of these stereo files (both gammas and protons) to train the gamma/hadron RFs, one job per telescope type. Be sure that the gamma are *different* from the ones used in point 10
14. Look at the output of the training and calculate how many files (gamma and protons) are necessary to obtain the same statistic for each telescope type (~100000 images) and for each particle type
15. Relaunch jobs using the appropriate number of gammas and protons stereo files to train the final g/h RFs. Again, one job per telescope type
16. Provide the path to the g/h RFs and the final candidate list containing all the layouts you want to analyze and ask the MC group to run Chimp and CTAstereo on the remaining 80% sample of gammas and protons and the full electrons sample (for the analysis)
17. Launch parallel jobs to run CTAflux on the three particles type. Each job can run CTAflux on 20-40 files at the same time. With more files, some of them could not be downloaded correctly or the job might require too much memory
18. Launch jobs to compute the sensitivity using CTAsensi. It is advisable that each jobs compute the sensitivity for only one layout at a time
19. Download the tarball containing the sensitivity
20. Plots, plots, plots!

 <br /> 

*Useful links:*

General CTA Dirac portal (Redmine password)

https://forge.in2p3.fr/projects/cta_dirac/wiki

Dirac User Guide

https://forge.in2p3.fr/projects/cta_dirac/wiki/CTA-DIRAC_Users_Guide

Prod 3 status:

https://forge.in2p3.fr/projects/cta_dirac/wiki/CTA-DIRAC_MC_PROD3_Status

Redmine issue of a complete analysis:

https://forge.in2p3.fr/issues/13998



 <br /> 

<br />

**Go to [Home](Home)**