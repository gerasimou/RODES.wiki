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




