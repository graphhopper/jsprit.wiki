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
 