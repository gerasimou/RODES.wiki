### Description
We consider a simple producer-consumer system with a two-way buffering. The system comprises a producer generating requests. Each request is being transferred to a consumer via a slow buffer with a larger capacity or via a fast buffer with a smaller capacity. We consider two designs of the producer-consumer model:

1. each request is probabilistically sent to one of the buffers (no redirections)
2. redirections to the slow buffer occur with probability proportional to the fast buffer occupancy


We further consider two system parameters (with continuous domains) controlling the request production rate and the probability the request is sent to the fast buffer. The figure below depicts a stochastic Petri net describing the model and the evolvable constructs for the parameter and alternative module definitions. 

[[images/bufferArchitecture.png]]


### Parametric CTMC model

The [Producer-Consumer model](models/Buffer/buffer.sm) is encoded in the [PRISM modelling language](http://www.prismmodelchecker.org) extended with [evolve constructs](http://www-users.cs.york.ac.uk/simos/EvoChecker/#evoCheckerLanguage).

<!--[[images/buffer.png]]-->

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
        <td>&phi;<sub>2</sub> = C&le;25, which maximises the throughput of the system (i.e. the number max
of requests transferred to the consumer in a given time)
</tr>
<tr>
   <td><strong>f<sub>2</sub></strong></td>
   <td>&phi;<sub>2</sub> = G[20,25]BU, where BU holds in states where both buffers are utilised at between 20–80% of their capacity</td>
</tr>
<tr>
</tr>
</table>

<br/>

### Running RODES

We used RODES to generate Pareto-optimal design sets for the Producer-Consumer system and with tolerances <i>&gamma; &isin; {0.01, 0.02}</i> for the evolvable parameters of the pCTMC, and parameters <i>&epsilon;<sub>1</sub> = &epsilon;<sub>2</sub> = &epsilon; &isin; {0, 0.1, 0.2}</i>. 

The figure below shows the sensitivity-aware Pareto fronts (top) for the producer-consumer model, and corresponding synthesised Pareto-optimal designs (bottom). Boxes represent quality-attribute regions, coloured by sensitivity (yellow: sensitive, blue: robust). Red-bordered boxes indicate sub-optimal robust designs. Designs are compared based on the worst- case quality attribute value (i.e. lower-left corner of each box).


[[images/paretoBuffer.png|width=800px]]

<!--[[images/paretoSetBuffer.png]]-->

