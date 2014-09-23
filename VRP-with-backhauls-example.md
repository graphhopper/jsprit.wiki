This example assumes that you know [SimpleExample](https://github.com/jsprit/jsprit/wiki/Simple-Example) and covers:
- defining pickups and deliveries

The only difference compared to SimpleExample is the creation of pickups and deliveries instead of the more general services. However, you define them much like you define services:
<pre><code>/*
 * build pickups and deliveries at the required locations, each with a capacity-demand of 1.
 */
Pickup pickup1 = (Pickup) Pickup.Builder.newInstance("1").addSizeDimension(0,1).setCoord(Coordinate.newInstance(5, 7)).build();
Delivery delivery1 = (Delivery) Delivery.Builder.newInstance("2", 1).setCoord(Coordinate.newInstance(5, 13)).build();
		
Pickup pickup2 = (Pickup) Pickup.Builder.newInstance("3").addSizeDimension(0,1).setCoord(Coordinate.newInstance(15, 7)).build();
Delivery delivery2 = (Delivery) Delivery.Builder.newInstance("4", 1).setCoord(Coordinate.newInstance(15, 13)).build();

VehicleRoutingProblem.Builder vrpBuilder = VehicleRoutingProblem.Builder.newInstance();
vrpBuilder.addVehicle(vehicle);

/*
 * add pickups and deliveries to the problem
 */
vrpBuilder.addJob(pickup1).addJob(pickup2).addJob(delivery1).addJob(delivery2);
</code></pre>

If you now want to restrict your problem to the VRP with backhauls, i.e. deliveries have to be conducted first, just add the following constraint to your problem

<pre><code>vrpBuilder.addProblemConstraint(Constraint.DELIVERIES_FIRST);
</code></pre>

and build the problem.

<pre><code>VehicleRoutingProblem problem = vrpBuilder.build();
</code></pre>

Now proceed with what you know from SimpleExample. The entire code of the example can be found <a href="https://github.com/jsprit/jsprit/blob/master/jsprit-examples/src/main/java/examples/SimpleVRPWithBackhaulsExample.java" target="blank_">here</a>.

The entire code of more advanced examples dealing with VRP with backhauls can be found here:
- <a href="https://github.com/jsprit/jsprit/blob/v1.4/jsprit-examples/src/main/java/jsprit/examples/VRPWithBackhaulsExample2.java" target="blank_">Example 1</a> which is an adopted problem from Christophides vrpnc1 with random pickups and deliveries and a vehicle capacity of 50
- <a href="https://github.com/jsprit/jsprit/blob/v1.4/jsprit-examples/src/main/java/jsprit/examples/VRPWithBackhaulsExample.java" target="blank_">Example 2</a> which is an adopted problem from Solomon R101 with random pickups and deliveries with time-windows yielding to the results below. Additionally, the impact of the backhaul-constraint and time-windows are illustrated.

R101 without time-windows and without backhaul-constraint:
<img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/pd_solomon_r101_withoutTWs_solution.png">

The first customer in a route is marked with a red circle to indicate the orientation of the route. The labels represent the size of the pickup and delivery respectively. 

R101 without time-windows and <strong>with</strong> backhaul-constraint:
<img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/vrpwbh_solomon_r101_withoutTWs_solution.png">

R101 <strong>with</strong> time-windows and <strong>with</strong> backhaul-constraint:
<img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/vrpwbh_solomon_r101_solution.png">

