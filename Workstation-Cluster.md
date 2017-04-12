Workstation Cluster
---
### Description
We extend the CTMC models of a [cluster availability management system](https://www.cse.iitb.ac.in/~johncf/prism.pdf). This CTMC models a system comprising two sub-clusters, each with _N_ workstations and a switch that connects the workstations to a central backbone. For each component, we consider failure, inspection and repair rates (where repairs are initiated only after an inspection detects failures), and we assume that designers must decide these rates for workstations, i.e., the real-valued parameters _wsFail_, _wsFail_ and _wsRepair_ for our pCTMC, respectively. Additionally, we assume that designers must select the sub-cluster size _N_, and must choose between an expensive repair implementation (i.e., pCTMC module) with a 100% success probability and a cheaper repair module with 50% success probability.



### Parametric CTMC model
The [WC pCTMC model](models/Cluster/cluster.sm) is encoded in the [PRISM modelling language](http://www.prismmodelchecker.org) extended with [evolve constructs](http://www-users.cs.york.ac.uk/simos/EvoChecker/#evoCheckerLanguage).

[[images/gfs.png]]

### Objectives and Constraints
We specify two maximisation objectives (f<sub>1</sub>, f<sub>2</sub>) and one constraint (c<sub>1</sub>):
<table>
<tr>
    <th>ID</th>
    <th>Description</th>
</tr>
<tr>
   <td><strong>f<sub>1</sub></strong></td>
   <td>&phi;<sub>1</sub> = &not;premium &#85;[20,100] premium, where premium denotes a system service where at least 1.25N workstations are connected and operating
   </td>
</tr>
<tr>
     <td><strong>f<sub>2</sub></strong></td>
     <td>&phi;<sub>2</sub> = C&le;100, where the reward 1 is assigned only to the states where the number of operation clusters is between 1.2N and1.6N.
     </tr>
<tr>
    <td> <strong>c<sub>1</sub></strong></td>
    <td>&psi;<sub>1</sub> = C&leq;100 with threshold  ~<sub>1</sub> r<sub>1</sub> ≡ '&le; 80', where transition rewards are associated with repair actions of the workstations, switches and backbone.
     </td> 
</tr>
</table>                    


### Running RODES

We used RODES to generate Pareto-optimal design sets for the Workstation Cluster system and with tolerances <i>&gamma; &isin; {0.01, 0.02, 0.05}</i> for the evolvable parameters of the pCTMC, and parameters <i>&epsilon;<sub>1</sub> = &epsilon;<sub>2</sub> = &epsilon; &isin; {0, 0.05, 0.1}</i>. 

The figure below shows the Pareto fronts obtained using the "lower bound" definition for the objective functions f1 (x-axis) and f2 (y-axis) over candidate designs, and parameters <i>&epsilon;<sub>1</sub> = &epsilon;<sub>2</sub> = &epsilon; &isin; {0, 0.05, 0.1}</i>.

Boxes represent quality-attribute regions, coloured by sensitivity (red: sensitive, blue: robust). Red-bordered boxes and arrows indicate the sub-optimal robust designs. For each front, we report mean sensitivity and mean volume.

[[images/paretoFrontCluster.png|width=800px]]

The figure below shows the corresponding synthesised sensitivity-aware Pareto-optimal designs set. Rectangles in x-y plane correspond to the continuous parameter regions (cHWF: hardware failure rate; cHWR: hardware repair rate) induced by the tolerance &gamma;. The box heights show the value of the discrete parameter NC. Boxes are coloured by sensitivity.

[[images/paretoSetCluster.png]]




