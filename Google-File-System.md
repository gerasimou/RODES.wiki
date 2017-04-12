Google File System

---

The Google File System (GFS) represents the replicated file system used by 
<a href="http://static.googleusercontent.com/media/research.google.com/en//archive/gfs-sosp2003.pdf" target="_blank">Google’s search engine</a>. GFS partitions files into chunks of equal size, and stores copies of each chunk on multiple chunk servers. A master server monitors the locations of these copies and the chunk servers, replicating the chunks as needed. During normal operation, GFS stores _CMAX_ copies of each chunk. However, as servers fail and are repaired, the number _c_ of copies for a chunk may vary from 0 to CMAX.

We adapted the 
<a href="https://www.cambridge.org/core/journals/mathematical-structures-in-computer-science/article/model-checking-for-performability/9F67B4F4F593311F8D214C378272A3DE" target="_blank">CTMC model of the lifecycle of a GFS chunk</a> by considering several continuous and discrete parameters that a designer of the system needs to decide. 
To evaluate our design synthesis method, we assume that GFS designers must select the hardware failure and repair rates <i>cHardFail</i> and 
<i>cHardRepair</i> of the chunk servers, and the maximum number of chunks <i>NC</i> stored on a chunk server within the designer-specified ranges. 

These parameters reflect the fact that designers can choose from a range of physical servers, can select different levels of service offered by a hardware repair workshop, and can decide a maximum workload for chunk servers. 

The [GFS model](http://www-users.cs.york.ac.uk/simos/models/GFS/gfs.sm) is encoded in the [PRISM modelling language](http://www.prismmodelchecker.org) extended with [evolve constructs](http://www-users.cs.york.ac.uk/simos/EvoChecker/#evoCheckerLanguage).
![Google File System pCTMC](http://www-users.cs.york.ac.uk/simos/RODEStool/gfs.png)


            We formulate a <a href="#problem">pCTMC synthesis problem</a> for <a href="#qualityRequirement">quality requirements</a> given by two maximising 
            <a href="#objective">objective functions</a> and one <a href="#constraint">constraint</a>: 
