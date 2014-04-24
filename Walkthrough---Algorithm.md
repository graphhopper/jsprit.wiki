There are basically three ways to configure and create an algorithm:

1. configure it in config.xml file
2. configure it in-code
3. build it from scratch 

If you just want to read a configured algorithm, code the following line:

<code>VehicleRoutingAlgorithm vra = VehicleRoutingAlgorithms.readAndCreate(problem, myAlgorithmConfig.xml);</code>

The same algorithm can be configured in-code like this:



![algorithmListeners](https://github.com/jsprit/misc-rep/raw/master/wiki-images/algorithm_v3.png)