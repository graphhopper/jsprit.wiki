It is assumed that you know the basics of the ruin-and-recreate algorithm. In the recreation-step each
removed job is re-inserted into the ruined solution again. To actually insert a job, the algorithm
calculates its "best" insertion position. This implies also to check feasibility of the insertion step 
which is in turn depends on constraints (such as capacity constraint and time-window constraints). 
jsprit knows hard and soft constraints. Whereas hard constraints must be met and cannot be broken, soft contraints
are always fulfilled but uses penalties to express "good" and "bad" insertions. 

jsprit comes with build-in or default constraints (such as capacity and time-window constraints) and allows you to add 
custom constraints (you can also disable the default constraints). To add custom constraints use
<code>core.algorithm.VehicleRoutingAlgorithmBuilder</code> instead of creating and reading an algorithm through 
<code>core.algorithm.VehicleRoutingAlgorithms</code>.

Note that 

<pre><code>VehicleRoutingAlgorithmBuilder vraBuilder = new VehicleRoutingAlgorithmBuilder(routingProblem, "yourAlgorithmConfig");
vraBuilder.addCoreConstraints();
vraBuilder.addDefaultCostCalculators();
VehicleRoutingAlgorithm vra = vraBuilder.build();
</code></pre>

is equivalent to 

<pre><code>VehicleRoutingAlgorithm vra = VehicleRoutingAlgorithms.readAndCreateAlgorithm(routingProblem, "yourAlgorithmConfig");;
</code></pre>

To add custom constraints add the following lines:
<pre><code>VehicleRoutingAlgorithmBuilder vraBuilder = new VehicleRoutingAlgorithmBuilder(routingProblem, "yourAlgorithmConfig");
vraBuilder.addCoreConstraints(); //remove this line to disable default constraints, i.e. capacity and time-window constraints
vraBuilder.addDefaultCostCalculators(); //remove this line to disable built-in objective function and insertion calculators

//add custom constraint
StateManager stateManager = new StateManager(routingProblem.getTransportCosts());
ConstraintManager constraintManager = new ConstraintManager(routingProblem, stateManager);
constraintManager.addConstraint(customConstraint);

vraBuilder.setStateAndConstraintManager(stateManager, constraintManager);
VehicleRoutingAlgorithm vra = vraBuilder.build();
</code></pre>


### Hard constraints

There are hard constraints at two levels: at route and activity level.

Hard constraints must be met and cannot be broken. There are hard constraints at two levels: at route and activity level.


A route is basically a sequence of activities. Each route has a Start and an End activity, and in between other activities of type TourActivity.

### core.problem.constraints.HardRouteLevelConstraint
Indicates whether a specified job can be inserted into a route. To define such a constraint you need to implement the according interface, i.e. the following method:

<pre><code>HardRouteLevelConstraint constraint = new HardRouteLevelConstraint(){

    @Override
    public boolean fulfilled(JobInsertionContext arg0) {
        return true;		
	};

};
</code></pre>

The JobInsertionContext tells you the context of the insertion step, i.e. which job is to be inserted in which route.

Example stateless access-constraint:
Stateless constraints requires no further information and can entirely interpreted by the constraint-definition, i.e. no additional context/states need to be calculated to apply this constraints.

<pre><code>VehicleRoutingProblem.Builder vrpBuilder = VehicleRoutingProblem.Builder.newInstance();
new VrpXMLReader(vrpBuilder).read("cordeau01.xml");
final VehicleRoutingProblem vrp = vrpBuilder.build();
		
String algorithmConfig = "input/schrimpf.xml";
VehicleRoutingAlgorithmBuilder vraBuilder = new VehicleRoutingAlgorithmBuilder(vrp, algorithmConfig);
vraBuilder.addCoreConstraints();
vraBuilder.addDefaultCostCalculators();
		
final StateManager stateManager = new StateManager(vrp.getTransportCosts());
		
/*
 * vehicle-id starting with 1 are not allowed to serve customer 7
 */
final Job jobWithAccessConstraint = vrp.getJobs().get("40");
HardRouteStateLevelConstraint accessConstraint = new HardRouteStateLevelConstraint() {
			
    @Override
    public boolean fulfilled(JobInsertionContext arg0) {
        if(arg0.getNewVehicle().getId().startsWith("1")){
            if(arg0.getJob().getId().equals("40") || arg0.getRoute().getTourActivities().servesJob(jobWithAccessConstraint)){
                return false;
            }
        }
        return true;
    }
			
};
		
ConstraintManager cManager = new ConstraintManager(vrp, stateManager);
cManager.addConstraint(accessConstraint);
vraBuilder.setStateAndConstraintManager(stateManager, cManager);
		
VehicleRoutingAlgorithm vra = vraBuilder.build();
		
Collection<VehicleRoutingProblemSolution> solutions = vra.searchSolutions();
</code></pre>
 
