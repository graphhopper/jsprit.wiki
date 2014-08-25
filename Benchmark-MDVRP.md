This benchmark is based on the instances defined by:

<em>Cordeau, J.-F., Gendreau, M. and Laporte, G. (1997), A tabu search heuristic for periodic and multi-depot vehicle routing problems. Networks, 30: 105–119.</em>

Instances and best-known solutions are collected from http://neo.lcc.uma.es/vrp/vrp-instances/multiple-depot-vrp-instances/.

<table>
<tr>
<th>config file</th>
<th>remark</th>
<th>inst</th>
<th>computer</th>
<th>&Oslash; time [sec]</th>
<th>&Oslash; result</th>
<th>&Oslash; &Delta; best* [in %]
<th>details</th>
</tr>
<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/mdvrp_algorithmConfig_1.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>extensive search</td>
<td>P01-12</td>
<td>2.26 GHz Intel Core 2 Duo</td>	 	
<td align="right">47.22</td>
<td align="right">1894.76</td>
<td align="right">2.98</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=mdvrp%5D%5Binst=cordeau,p%5D%5Balgo=1%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td align="center"></td>
<td></td>
<td>PR01-10</td>
<td></td> 	
<td align="right">119.48</td>
<td align="right">1941.37</td>
<td align="right">2.24</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=mdvrp%5D%5Binst=cordeau,pr%5D%5Balgo=1%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/mdvrp_algorithmConfig_2.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>greedy search</td>
<td>P01-12</td>
<td></td>
<td align="right">17.85</td>
<td align="right">1951.98</td>
<td align="right">6.09</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=mdvrp%5D%5Binst=cordeau,p%5D%5Balgo=2%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td align="center"></td>
<td></td>
<td>PR01-10</td>
<td></td>
<td align="right">35.89</td>
<td align="right">2045.39</td>
<td align="right">7.72</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=mdvrp%5D%5Binst=cordeau,pr%5D%5Balgo=2%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/mdvrp_algorithmConfig_time.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>2 seconds search</td>
<td>P01-12</td>
<td></td>
<td align="right">2.05</td>
<td align="right">2174.94</td>
<td align="right">18.21</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=mdvrp%5D%5Binst=cordeau,p%5D%5Balgo=2sec%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td align="center"></td>
<td></td>
<td>PR01-10</td>
<td></td>
<td align="right">2.09</td>
<td align="right">2365.01</td>
<td align="right">24.55</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=mdvrp%5D%5Binst=cordeau,pr%5D%5Balgo=2sec%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>

</table>

Loading and using one of the above algorithms is as simple as taking the following two steps: 

1. Download config-file (open config-file in Browser (just click on config-icon), right click 'Raw' and save target as) and
2. Code <code>VehicleRoutingAlgorithm vra = VehicleRoutingAlgorithms.readAndCreateAlgorithm(yourProblem,"yourPath/downloadedConfigFile.xml")</code>

If you do not know yet how to set up a problem and run an algorithm, please visit <a href="https://github.com/jsprit/jsprit/wiki/Simple-Example">Simple Example</a>.
