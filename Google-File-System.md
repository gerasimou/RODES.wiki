### Description
The Google File System (GFS) represents the replicated file system used by 
<a href="http://static.googleusercontent.com/media/research.google.com/en//archive/gfs-sosp2003.pdf" target="_blank">Google’s search engine</a>. GFS partitions files into chunks of equal size, and stores copies of each chunk on multiple chunk servers. A master server monitors the locations of these copies and the chunk servers, replicating the chunks as needed. During normal operation, GFS stores _CMAX_ copies of each chunk. However, as servers fail and are repaired, the number _c_ of copies for a chunk may vary from 0 to CMAX.

We adapted the 
<a href="https://www.cambridge.org/core/journals/mathematical-structures-in-computer-science/article/model-checking-for-performability/9F67B4F4F593311F8D214C378272A3DE" target="_blank">CTMC model of the lifecycle of a GFS chunk</a> by considering several continuous and discrete parameters that a designer of the system needs to decide. 
To evaluate our design synthesis method, we assume that GFS designers must select the hardware failure and repair rates <i>cHardFail</i> and 
<i>cHardRepair</i> of the chunk servers, and the maximum number of chunks <i>NC</i> stored on a chunk server within the designer-specified ranges. 

These parameters reflect the fact that designers can choose from a range of physical servers, can select different levels of service offered by a hardware repair workshop, and can decide a maximum workload for chunk servers. 
<br/><br/>

### Parametric CTMC model

The [GFS model](models/GFS/gfs.sm) is encoded in the [PRISM modelling language](http://www.prismmodelchecker.org) extended with [evolve constructs](http://www-users.cs.york.ac.uk/simos/EvoChecker/#evoCheckerLanguage).

[[images/gfs.png]]

<br/>

### Objectives and Constraints

We specify two maximisation objectives (f<sub>1</sub>, f<sub>2</sub>) and one constraint (c<sub>1</sub>):
<table>
<tr>
    <th>ID</th>
    <th>Description</th>
</tr>
              <tr>
                <td><strong>f<sub>1</sub></strong></td>
                <td>&phi;<sub>1</sub>1 = &not;SL1 &#85;[10,60] SL1, where SL1 = M_up &and; c &gt; 0 holds in states where service level 1 (master up and at 
                    least one chunk copy available) is provided</td>
              </tr>
              <tr>
                <td><strong>f<sub>2</sub></strong></td>
                <td>&phi;<sub>2</sub> = C&le;60, where a reward of 1 is assigned to the states where the number of running chunk servers is at least 0.5M.</td>
              </tr>
              <tr>
              <tr>
                 <td> <strong>c<sub>1</sub></strong></td>
                 <td>&psi;<sub>1</sub> = C&leq;60 with threshold  ~<sub>1</sub> r<sub>1</sub> ≡ '&le; 5', where a transition reward of 1 is assigned to each 
                     chunk replication transition.
                  </td>  
              </tr>
            </table>

<br/>

### Running RODES

We used RODES to generate Pareto-optimal design sets for the Google File system and with tolerances <i>&gamma; &isin; {0.01, 0.02, 0.05}</i> for the evolvable parameters of the pCTMC, and parameters <i>&epsilon;<sub>1</sub> = &epsilon;<sub>2</sub> = &epsilon; &isin; {0, 0.05, 0.1}</i>. 

The figure below shows the Pareto fronts obtained using the "lower bound" definition for the objective functions f<sub>1</sub> (x-axis) and f<sub>2</sub> (y-axis) over candidate designs, and parameters <i>&epsilon;<sub>1</sub> = &epsilon;<sub>2</sub> = &epsilon; &isin; {0, 0.05, 0.1}</i>. 

Boxes represent quality-attribute regions, coloured by sensitivity (red: sensitive, blue: robust). Red-bordered boxes and arrows indicate the sub-optimal robust designs. For each front, we report mean sensitivity and mean volume.    

[[images/paretoFrontGFS.png|width=800px]]

The figure below shows the corresponding synthesised sensitivity-aware Pareto-optimal designs set. Rectangles in x-y plane correspond to the continuous parameter regions (cHWF: hardware failure rate; cHWR: hardware repair rate) induced by the tolerance &gamma;. The box heights show the value of the discrete parameter NC. Boxes are coloured by sensitivity.

[[images/paretoSetGFS.png]]

