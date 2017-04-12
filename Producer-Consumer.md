### Description
We consider a simple producer-consumer system with a two-way buffering. The system comprises a producer generating requests. Each request is being transferred to a consumer via a slow buffer with a larger capacity or via a fast buffer with a smaller capacity. We consider two designs of the producer-consumer model:

1. each request is probabilistically sent to one of the buffers (no redirections)
2. redirections to the slow buffer occur with probability proportional to the fast buffer occupancy


We further consider two system parameters (with continuous domains) controlling the request production rate and the probability the request is sent to the fast buffer. The figure below depicts a stochastic Petri net describing the model and the evolvable constructs for the parameter and alternative module definitions. 

[[images/bufferArchitecture.png]]


### Parametric CTMC model

The [Producer-Consumer model](models/Buffer/buffer.sm) is encoded in the [PRISM modelling language](http://www.prismmodelchecker.org) extended with [evolve constructs](http://www-users.cs.york.ac.uk/simos/EvoChecker/#evoCheckerLanguage).

[[images/buffer.png]]

<br/>

### Objectives and Constraints

We specify two maximisation objectives (f<sub>1</sub>, f<sub>2</sub>):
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

