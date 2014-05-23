This benchmark is based on the instances defined by:

<em>Li, H.; Lim, A., "A metaheuristic for the pickup and delivery problem with time windows," Tools with Artificial Intelligence, Proceedings of the 13th International Conference on , vol., no., pp.160,167, 7-9 Nov 2001
doi: 10.1109/ICTAI.2001.974461</em>

Instances and best-known solutions are collected from http://www.sintef.no/Projectweb/TOP/PDPTW/Li--Lim-benchmark/.

<table>
<tr>
<th>config file</th>
<th>remark</th>
<th>inst</th>
<th>computer</th>
<th>&Oslash; time [sec]</th>
<th>&Oslash; result</th>
<th>&Oslash; veh</th>
<th>&Oslash; &Delta; best* [in %]
<th>&Oslash; &Delta; veh* [abs.]
<th>details</th>
</tr>

<tr>
<td align="center"><a href="https://github.com/jsprit/misc-rep/blob/master/algorithms/vrppd_algorithmConfig_extSearch.xml" target="_blank"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/xml-file-24.png" title="config-file"></a></td>
<td>extensive search</td>
<td>lc1</td>
<td>3.2 GHz Intel Core i3</td>
<td align="right">25.46</td>
<td align="right">829.77</td>
<td align="right">9.96</td>
<td align="right">-5.07</td>
<td align="right">0.29</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrppd%5D%5Binst=lilim,lc1%5D%5Balgo=extensive%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td align="center"></td>
<td></td>
<td>lc2</td>
<td></td>
<td align="right">44.97</td>
<td align="right">589.86</td>
<td align="right">3.0</td>
<td align="right">0.12</td>
<td align="right">0.0</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrppd%5D%5Binst=lilim,lc2%5D%5Balgo=extensive%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td align="center"></td>
<td></td>
<td>lr1</td>
<td></td>
<td align="right">22.92</td>
<td align="right">1220.81</td>
<td align="right">12.0</td>
<td align="right">0.1</td>
<td align="right">0.08</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrppd%5D%5Binst=lilim,lr1%5D%5Balgo=extensive%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td align="center"></td>
<td></td>
<td>lr2</td>
<td></td>
<td align="right">82.51</td>
<td align="right">970.37</td>
<td align="right">2.85</td>
<td align="right">-0.05</td>
<td align="right">0.13</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrppd%5D%5Binst=lilim,lr2%5D%5Balgo=extensive%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td align="center"></td>
<td></td>
<td>lrc1</td>
<td></td>
<td align="right">22.44</td>
<td align="right">1387.63</td>
<td align="right">11.58</td>
<td align="right">0.06</td>
<td align="right">0.08</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrppd%5D%5Binst=lilim,lrc1%5D%5Balgo=extensive%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
<tr>
<td align="center"></td>
<td></td>
<td>lrc2</td>
<td></td>
<td align="right">48.05</td>
<td align="right">1137.97</td>
<td align="right">3.48</td>
<td align="right">0.43</td>
<td align="right">0.23</td>
<td align="center"><a href="https://github.com/jsprit/jsprit/wiki/Benchmark%5Bpblm=vrppd%5D%5Binst=lilim,lrc2%5D%5Balgo=extensive%5D"><img src="https://github.com/jsprit/misc-rep/raw/master/wiki-images/zoom.png" title="show detailed results"></a></td>
</tr>
</table>

Loading and using one of the above algorithms is as simple as taking the following two steps: 

1. Download config-file (open config-file in Browser (just click on config-icon), right click 'Raw' and save target as) and
2. Code <code>VehicleRoutingAlgorithm vra = VehicleRoutingAlgorithms.readAndCreateAlgorithm(yourProblem,"yourPath/downloadedConfigFile.xml")</code>

If you do not know yet how to set up a problem and run an algorithm, please visit <a href="https://github.com/jsprit/jsprit/wiki/Simple-Example">Simple Example</a>.