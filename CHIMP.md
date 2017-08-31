The Convert Hessio Into Mars inPut (CHIMP) package transforms sim_telarray output into calibrated data stored in ROOT files using HESSio libraries. It can be used at the same time to also clean and parameterize the images. 

The chimp call has 5 arguments
     
    chimp <simtel filename>.simtel.gz 0. ./ 0 -staroutput

the arguments in the call are: 
1. Input filename

2. "PixelRequiredPhes". Minimum phe in pixel to be stored. Irrelevant if `-staroutput` option is activated. Used to significantly reduce chimp output file size ( a value of 0. will be used).

3.  Output directory (set to ./ )

4. "MuonMode". If 1, no time fit is applied during the trace extraction process.

5. "StarOutput". If activated, the output of chimp will be "_I.root" files (parametrized images) instead of ".root" (pixels data), saving one analysis step.

this will produce just one output file containing parametrized images: `<simtel filename>_I.root`. No stereo information are stored at this level.

An example of an output star file can be found in this repository, in the folder [Examples/Star](https://gitlab.com/pcumani/TutorialCTAMARSAnalysis/tree/master/Examples/Star)

Differently from MAGIC, for which at the Star level one file per telescope is present, in this case the output file will contain the information from all the telescopes. Several TTree are present in the output file, called, e.g., MMcEvt_1, MMcEvt_2, MMcEvt_3 etc... The number after the underscore is the id of the telescope.

The output when using the "StarOutput" option will not contain information on the pe/timing of every single pixels, it will just contain information on the parametrized images. To visualize an event is then necessary to run Chimp without the StarOutput option, adding a step useful only for visualization.
There are no macro in Mars to visualize events but the file contains several tree in which the geometry (MGeomCam) and the pixel-by-pixel arrival time (MArrivalTime) and the pe (MCerPhotEvt) are stored.

 ![evt](/uploads/c74cf1e1c9f8bed0a6d0b42431e69a8b/evt.png)
    **Fig. 1**: Example of the information in the output of Chimp created without the "StarOutput" option. On the right the pe, on the left the time of arrival (in ns). The event correspond to a simulation of a muon as seen by an LST. Chimp in this case was run in MuonMode (no time fit applied) and with no minimum phe in pixel to be stored

![pe](/uploads/dcc85ff7ed6b7dee144bcb598fdc2929/pe.png)

![timing](/uploads/1f2ccbbaf81bb32799bdf9f16dc6721f/timing.png)

**Fig. 2**: Example of the information in the output of Chimp created without the "StarOutput" option. On the top pe, on the bottom the time of arrival (in ns). The event correspond to a simulation of a gamma rays as seen by an LST. Chimp in this case was run not in MuonMode (no time fit applied) and with no minimum phe in pixel to be stored

**ATTENTION**: Chimp will use the first and third argument to set the outputpath:

```
  TString OutputFile = OutputDir;
  if (!OutputDir.EndsWith("/"))
    OutputFile += "/";
  OutputFile += argv[1];
```

That means that if the input filename is not composed by only the name but also a path, that will be added to the output directory. E.g.
  
      chimp /home/test/chimp/<simtel filename>.simtel.gz 0. ./ 0 -staroutput

will try to store the `<simtel filename>_I.root` in ./home/test/chimp/. If this directory does not exist it will exit with an error.



 <br /> 

<br />

**Go to [Home](Home)**