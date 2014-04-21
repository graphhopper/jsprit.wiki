#### The Meta-Heuristic
The meta-heuristic that is applied to solve the various vehicle routing problems with jsprit was developed by <a href="http://www.sciencedirect.com/science/article/pii/S0021999199964136" target="_blank">Schrimpf et al. (2000) [Record Breaking Optimization Results Using the Ruin and Recreate Principle]</a>  who formulated the <em>ruin-and-recreate</em> principle. It is a large neighborhood search that combines elements of simulated annealing and threshold-accepting algorithms (Schrimpf et al. [2000, pg. 142]). Essentially, it works as follows: starting with an initial solution, it disintegrates parts of the solution leading to (i) a set of jobs that are not served by a vehicle anymore and to (ii) a partial solution containing all other jobs. Thus, this step is called <em>ruin</em> step. Based on the partial solution (ii) all jobs from (i) are re-integrated again, which is therefore referred to as <em>recreation</em> yielding to a new solution. If the new solution has a certain quality, it is accepted as new best solution, whereupon a new <em>ruin-and-recreate</em> iteration starts. These steps are repeated over and over again until a certain termination criterion is met (e.g. computation time, #iterations, etc.). The basic approach is scetched again in the pseudo-code below.

![overallStrategyBuildingBlock](https://github.com/jsprit/misc-rep/raw/master/wiki-images/algo_pseudoCode_v2.png)

<b>Why this approach?</b>
* it is best suited for complex problems that have many constraints and a discontinue solution space (Schrimpf et al. [2000, pg. 142]),
* it is an all-purpose meta-heuristic that can be used to solve a number of classical VRP types, 
* it provides good results to these types (see [Benchmarks](https://github.com/jsprit/jsprit/wiki/Benchmarks)), 
* it can be computed concurrently in an intuitive way, 
* basic search strategies (or local moves) can be easily varied to small and large moves according to the complexity of the problem,
* it can generate whole new neighborhood structures,
* the number of search strategies can be kept low and thus 
* it is appealing simple in structure and comparably easy to understand (no one-point move, n-point-move, inter/intra-route two-opt, n-opt, 2-edge-exchange, n-edge-exchange, cross-exchange and their various combinations "just" <em>ruin</em> and <em>recreate</em>) and 
* there is a clear distinction between these two steps which - the author thinks - makes constraint checking simpler.


#### Ruin
The ruin strategies implemented here are random and radial ruin which are adopted from Schrimpf et al. (2000). But the implementation allows you to apply an arbitrary number of ruin strategies.

##### Random Ruin
The random ruin strategy ruins a feasible solution of the vehicle routing problem randomly, i.e. a number of jobs are identified according to a random number generator, and are removed from the solution. 

##### Radial Ruin
The radial ruin strategy ruins a given solution more systematically. One job is randomly selected as target job. This job and its neighboring jobs are then removed from the solution. The neighborhood is defined as jobs that are closest to the target job in terms of whatever distance measure is used, e.g. Euclidean distance.

#### Recreation
The basic idea of the implemented recreation strategy is adopted from Schrimpf et al. (2000) either. It is the simplest recreation strategy. The unassigned jobs are shuffled and subsequently inserted into the existing solution. Let k be the job to be inserted next. For each route r in the existing solution, the best insertion position for k is determined such that the constraints are met and insertion costs are minimal. This strategy is further called <em>BestInsertion</em>.

#### Acceptance
The acceptance function compares the generated solution with the current best solution. If the new solution has a certain quality in terms of how the function defines quality, the new solution becomes the current best solution. Here, the Schrimpf-Acceptance and a Greedy-Acceptance are implemented. However, implementing your own function is fairly straightforward.

#### XML-Configuration

The overall meta-heuristics can be extended by an arbitrary number of additional ruin and recreation strategies, and it can be configured via a xml-configuration file. Here you can find a typical [algo-config.xml](https://github.com/jsprit/jsprit/blob/master/jsprit-core/src/main/resources/schrimpf.xml). Copy this file locally to play with the algorithm config. 

The algorithm config building blocks can be described with the following figures:

![configBuildingBlock](https://github.com/jsprit/misc-rep/raw/master/wiki-images/config1.png)

What is the structure of the overall search strategy?

![overallStrategyBuildingBlock](https://github.com/jsprit/misc-rep/raw/master/wiki-images/config2.png)

How does the individual modules look like?

![searchStrategyBuildingBlock](https://github.com/jsprit/misc-rep/raw/master/wiki-images/config3.png)

Now that you know the algorithm config, discover the effects of a config-change - and thus different algorithm - for your own. Try out and change for example
- the share of jobs to be removed,
- the probability of search strategies or
- even copy a searchStrategy and add it to the overall strategy such that you have three searchStrategies.
If you try out the latter, note that you have to change the probabilities then. 

If you have finnished modifying the algorithm-config, read and create the algorithm as follows:
<pre><code>VehicleRoutingAlgorithm vra = VehicleRoutingAlgorithms.readAndCreateAlgorithm(yourProblem,"yourPath/yourAlgorithmConfig.xml");
</code></pre>



<img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/algorithm.png" style="width: 50%; height: 50%"/>

