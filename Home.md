Our RODES (RObust-DEsign Synthesis) tool builds on the theoretical foundation introduced in our ICSA'17 paper [Designing Robust Systems through Synthesis of Parametric Markov Chains](http://www-users.cs.york.ac.uk/simos/RODES). RODES synthesises probabilistic systems that satisfy strict reliability and performance requirements, are Pareto-optimal with respect to a set of optimisation criteria, and are robust to variations in the system parameters. The high-level RODES architecture is shown below.

![RODES](https://www-users.cs.york.ac.uk/simos/RODEStool/architecture.png)


RODES users should provide the following inputs:
1) a parametric CTMC (pCTMC) model expressed in the 
<a href="http://www.prismmodelchecker.org/manual/ThePRISMLanguage/Introduction" target="_blank">high-level modelling language of PRISM</a> extended with 
<a href="http://www-users.cs.york.ac.uk/~simos/EvoChecker">evolvable constructs</a> (i.e., ranges for double and integer parameters, and alternative module definitions) that denote the design space of the system under development;
2) a set of [CSL formulae expressing constraints and objectives](http://www-users.cs.york.ac.uk/~simos/RODES/#rodes), i.e., QoS at-tributes that must be satisfied and optimised, respectively;
3) a set of configuration parameters for initialising the metaheuristic algorithm and instantiating the sensitivity-aware Pareto dominance relation.

RODES generates a sensitivity-aware Pareto front and a corresponding Pareto-optimal set of continuous-time Markov chains (CTMCs). These Pareto sets can be depicted graphically using MATLAB/Octave scripts included in the tool.
