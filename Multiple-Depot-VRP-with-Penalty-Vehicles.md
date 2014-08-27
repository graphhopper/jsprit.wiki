This example covers:
- defining and creating different 'depots', vehicles and their types
- defining a problem with finite fleet-size
- adding penalty-vehicles to allow invalid solutions temporarily
- reading and creating an algorithm
- plotting the solution

It is based on the problem instance P08 defined by 

<em>Cordeau, J.-F., Gendreau, M. and Laporte, G. (1997), A tabu search heuristic for periodic and multi-depot vehicle routing problems. Networks, 30: 105–119.</em> 

Please visit for example <a href="http://neo.lcc.uma.es/vrp/vrp-flavors/multiple-depot-vrp/" target="_blank">this site</a> to get more information on Multiple Depot VRP.

Before you start, [add the latest release to your pom](https://github.com/jsprit/jsprit/wiki/Add-latest-release-to-your-pom). Additionally, create an output folder in your project directory. Either do it manually or add the following lines to your code:
<pre><code>File dir = new File("output");
// if the directory does not exist, create it
if (!dir.exists()){
	System.out.println("creating directory ./output");
	boolean result = dir.mkdir();  
	if(result) System.out.println("./output created");  
}
</code></pre>

All services of P08 are stored in an xml-file called vrp_cordeau_08.xml (you can find it [here](https://github.com/jsprit/jsprit/tree/master/jsprit-examples/input)). You read them into your problemBuilder as follows

<pre><code>VehicleRoutingProblem.Builder vrpBuilder = VehicleRoutingProblem.Builder.newInstance();
/*
 * Read cordeau-instance p08, BUT only its services without any vehicles 
 */
new VrpXMLReader(vrpBuilder).read("input/vrp_cordeau_08.xml");
</code></pre>

Define depots and vehicles:

<pre><code>/*
 * add vehicles with its depots
 * 2 depots with the following coordinates:
 * (-33,33), (33,-33)
 * 
 * each with 14 vehicles each with a capacity of 500 and a maximum duration of 310
 */
int nuOfVehicles = 14;
int capacity = 500;
double maxDuration = 310;
Coordinate firstDepotCoord = Coordinate.newInstance(-33, 33);
Coordinate second = Coordinate.newInstance(33, -33);		
int depotCounter = 1;

for(Coordinate depotCoord : Arrays.asList(firstDepotCoord,second)){
&nbsp;&nbsp;&nbsp;&nbsp;for(int i=0;i&lt;nuOfVehicles;i++){
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;String typeId = depotCounter + "_type";
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VehicleType vehicleType = VehicleTypeImpl.Builder.newInstance(typeId).addCapacityDimension(0,capacity).setCostPerDistance(1.0).build();
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;String vehicleId = depotCounter + "_" + (i+1) + "_vehicle";
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VehicleImpl.VehicleBuilder vehicleBuilder = VehicleImpl.Builder.newInstance(vehicleId);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vehicleBuilder.setStartLocationCoordinate(depotCoord);  //defines the location of the vehicle and thus the depot
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vehicleBuilder.setType(vehicleType)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vehicleBuilder.setLatestArrival(maxDuration);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vehicle vehicle = vehicleBuilder.build();
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vrpBuilder.addVehicle(vehicle);
	}
	depotCounter++;
}
</code></pre>

If you then build the problem, and define and run an algorithm like this:
<pre><code>
/*
 * define problem with finite fleet
 */
vrpBuilder.setFleetSize(FleetSize.FINITE);
		
/*
 * build the problem
 */
VehicleRoutingProblem vrp = vrpBuilder.build();
/*
 * solve the problem
 */
VehicleRoutingAlgorithm vra = VehicleRoutingAlgorithms.readAndCreateAlgorithm(vrp,"input/algorithmConfig.xml");
Collection<VehicleRoutingProblemSolution> solutions = vra.searchSolutions();
</code></pre>

you will end up with an IllegalStateException (see below) basically indicating that your fleet is too tight and no valid solution can be found.
<pre><samp>2013-06-18 12:26:36,664  INFO VehicleRoutingAlgorithm:123 algorithm starts
2013-06-18 12:26:36,665  INFO CreateInitialSolution:69 create initial solution.
Exception in thread "main" java.lang.IllegalStateException: given the vehicles, could not insert job
	[id=231][locationId=231][coord=[x=-72.0][y=-87.0]][size=14][serviceTime=0.0][timeWindow=[start=0.0][end=1.7976931348623157E308]]
	this might have the following reasons:
	- no vehicle has the capacity to transport the job [check whether there is at least one vehicle that is capable to transport the job]
	- the time-window cannot be met, even in a commuter tour the time-window is missed [check whether it is possible to reach the time-window on the shortest path or make hard time-windows soft]
	- if you deal with finite vehicles, and the available vehicles are already fully employed, no vehicle can be found anymore to transport the job [add penalty-vehicles]
</samp></pre>

To avoid this, just give your algorithm some space to search for a valid solution by allowing invalid solutions temporarily. Just add the following line before you build the problem.

<pre><code>vrpBuilder.addPenaltyVehicles(3, 50);
</code></pre>

This adds penalty vehicles with 3 times higher variable transport costs and additional fixed costs of 50.
The problem will be looking like this:

![p08](https://github.com/jsprit/misc-rep/raw/master/wiki-images/problem08.png)

Running <a href="https://github.com/jsprit/jsprit/blob/master/jsprit-examples/input/algorithmConfig.xml" target="_blank">this algorithm</a> yields to the following solution:

![solution_p08](https://github.com/jsprit/misc-rep/raw/master/wiki-images/p08_solution.png)

You can find the entire code <a href="https://github.com/jsprit/jsprit/blob/v1.3.1/jsprit-examples/src/main/java/jsprit/examples/MultipleDepotExampleWithPenaltyVehicles.java" target="_blank">here</a>.