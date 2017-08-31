* Move where the Chimp folder was downloaded

*  Only if you downloaded Chimp from CVS you have to download also https://www.mpi-hd.mpg.de/hfm/CTA/MC/Software/hessioxxx.tar.gz and uncompress that tar.gz into Chimp/

* Set the variables:
```
export WORKDIR=`pwd`
export LD_LIBRARY_PATH=$WORKDIR/Chimp:$WORKDIR/Chimp/hessioxxx/lib:$LD_LIBRARY_PATH
export PATH=$WORKDIR/Chimp:$PATH
```
* Run (you might need to set also ```export OSTYPE=$OSTYPE```):
```
cd Chimp
make
```


 <br /> 

<br />

**Go to [Home](Home)**