This benchmark is based on the instances defined by:

<em>N. Christofides, A. Mingozzi, and P. Toth. The vehicle routing problem. In N. Christofides, A. Mingozzi, P. Toth, and C. Sandi, editors, Combinatorial Optimization. John Wiley, Chichester, 1979.</em> (instances taken from http://neo.lcc.uma.es/vrp/vrp-instances/capacitated-vrp-instances/ (2.07.2013)).

All best-known solutions are collected from http://neo.lcc.uma.es/vrp/known-best-results/.

<table>
<tr>
<th>config-file</th>
<th>remark</th>
<th>inst</th>
<th>computer</th>
<th>&Oslash; compTime [sec]</th>
<th>&Oslash; result</th>
<th>&Oslash; &Delta; best-known [in %]
<th>detailed results</th>
</tr>
<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/cvrp_algorithmConfig_1.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>extensive search</td>
<td>vrpnc1-14</td>
<td>2.26 GHz Intel Core 2 Duo</td>	 	
<td align="right">24.16</td>
<td align="right">1016.95</td>
<td align="right">4.2</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=cvrp%5D%5Binst=chritofides%5D%5Balgo=1%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/cvrp_algorithmConfig_greedy.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>greedy search</td>
<td></td>
<td></td>
<td align="right">1.7</td>
<td align="right">1070.7</td>
<td align="right">9.7</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bprblm=cvrp%5D%5Binst=christofides%5D%5Balgo=greedy%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/cvrp_algorithmConfig_0.5sec.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>0.5 seconds search</td>
<td></td>
<td></td>
<td align="right">0.52</td>
<td align="right">1128.84</td>
<td align="right">15.66</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bprblm=cvrp%5D%5Binst=christofides%5D%5Balgo=0.5sec%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
</table> 

Loading and using one of the above algorithms is as simple as taking the following two steps: 

1. Download config-file (open config-file in Browser (just click on config-icon), right click 'Raw' and save target as) and
2. Code <code>VehicleRoutingAlgorithm vra = VehicleRoutingAlgorithms.readAndCreateAlgorithm(yourProblem,"yourPath/downloadedConfigFile.xml")</code>

If you do not know yet how to set up a problem and run an algorithm, please visit <a href="https://github.com/jsprit/jsprit/wiki/Simple-Example">Simple Example</a>.

Did you find a better configuration? Report it and you will find yourself in the tables above.