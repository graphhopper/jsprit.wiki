<table><tr>
<th>algorithm</th>
<th>runs</th>
<th>&Oslash; time [sec]</th>
<th colspan="4">results</th><th colspan="4">vehicles</th></tr>
<tr>
<th></th>
<th></th>
<th></th>
<th>best [in m]</th>
<th>avg [in m]</th>
<th>worst [in m]</th>
<th>stdev</th>
<th>best</th>
<th>avg</th>
<th>worst</th>
<th>stdev</th>
</tr>
<tr>
<td>rr_ta</td>
<td>50</td>
<td>126.4</td>
<td>103740.0</td>
<td>106793.3</td>
<td>109893.0</td>
<td>1661.46</td>
<td>4</td>
<td>4</td>
<td>4</td>
<td>0</td>
</tr>
<tr>
<td>rr_greedy</td>
<td>50</td>
<td>35.93</td>
<td>106185.0</td>
<td>111760.26</td>
<td>118943.0</td>
<td>2912.77</td>
<td>4</td>
<td>4</td>
<td>4</td>
<td>0</td>
</tr>
<tr>
<td>rr_greedy_time</td>
<td>50</td>
<td>10.04</td>
<td>109569.0</td>
<td>112749.66</td>
<td>117613.0</td>
<td>1920.72</td>
<td>4</td>
<td>4</td>
<td>4</td>
<td>0</td>
</tr>
</table>

Running the algorithms is as simple as coding the following lines:

<pre><code>VehicleRoutingTransportCostsMatrix.Builder matrixBuilder = VehicleRoutingTransportCostsMatrix.Builder.newInstance(false);
new CostMatrixReader(matrixBuilder).read("Dima.xml");
VehicleRoutingTransportCostsMatrix matrix = matrixBuilder.build();

VehicleRoutingProblem.Builder vrpBuilder = VehicleRoutingProblem.Builder.newInstance();
new VrpXMLReader(vrpBuilder).read("omd_withoutTW.xml");
vrpBuilder.setRoutingCost(matrix);
VehicleRoutingProblem vrp = vrpBuilder.build();
		
VehicleRoutingAlgorithm vra = VehicleRoutingAlgorithms.readAndCreateAlgorithm(vrp, "rr_ta.xml");
		
Collection<VehicleRoutingProblemSolution> solutions = vra.searchSolutions();
		
SolutionPrinter.print(vrp, Solutions.bestOf(solutions), Print.VERBOSE);
		
new Plotter(vrp,Solutions.bestOf(solutions)).setScalingFactor(1000.).setLabel(Label.NO_LABEL).plot("solution.png", "solution");
</code></pre>
