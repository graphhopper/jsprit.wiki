### Dependencies
jsprit-core depends on the following artifacts and their dependencies. If you do not use Maven managing your dependencies, you need to put these jars into your project's classpath. 

#### compile

The following dependencies are required to compile and run jsprit.

<table>
<tr>
<th>groupId</th>
<th>artifactId</th>
<th>version</th>
<th>type</th>
<th>license</th>
</tr>
<tr>
<td>org.apache.logging.log4j</th>
<td><a href="http://logging.apache.org/log4j/2.x/">log4j-api</a></th>
<td>2.0.2</th>
<td>jar</th>
<td><a href="http://logging.apache.org/log4j/2.x/license.html">Apache Software License, Version 2.0</a></th>
</tr>
<tr>
<td>org.apache.logging.log4j</th>
<td><a href="http://logging.apache.org/log4j/2.x/">log4j-core</a></th>
<td>2.0.2</th>
<td>jar</th>
<td><a href="http://logging.apache.org/log4j/2.x/license.html">Apache Software License, Version 2.0</a></th>
</tr>
<tr>
<td>org.apache.commons</th>
<td><a href="http://commons.apache.org/proper/commons-math2/">commons-math</a></th>
<td>2.2</th>
<td>jar</th>
<td><a href="http://www.apache.org/licenses/">Apache Software License, Version 2.0</a></th>
</tr>
<tr>
<td>org.apache.commons</th>
<td><a href="http://commons.apache.org/proper/commons-configuration/">commons-configurations</a></th>
<td>1.9</th>
<td>jar</th>
<td><a href="http://www.apache.org/licenses/">Apache Software License, Version 2.0</a></th>
</tr>
<tr>
<td>org.apache.commons</th>
<td><a href="http://commons.apache.org/proper/commons-lang/">commons-lang2</a></th>
<td>2.6</th>
<td>jar</th>
<td><a href="http://www.apache.org/licenses/">Apache Software License, Version 2.0</a></th>
</tr>
<tr>
<td>commons-logging</th>
<td><a href="http://commons.apache.org/proper/commons-logging/">commons-logging</a></th>
<td>1.1.1</th>
<td>jar</th>
<td><a href="http://www.apache.org/licenses/">Apache Software License, Version 2.0</a></th>
</tr>
<tr>
<td>xerces</th>
<td><a href="http://xerces.apache.org/">xerces</a></th>
<td>2.4.0</th>
<td>jar</th>
<td><a href="http://www.apache.org/licenses/">Apache Software License, Version 2.0</a></th>
</tr>

</table> 

#### test

The following dependencies are required to compile and run jsprit's unit tests.

<table>
<tr>
<th>groupId</th>
<th>artifactId</th>
<th>version</th>
<th>type</th>
<th>license</th>
</tr>
<tr>
<td>junit</th>
<td><a href="http://junit.org/">junit</a></th>
<td>4.10</th>
<td>jar</th>
<td><a href="https://github.com/junit-team/junit/blob/master/LICENSE-junit.txt">Eclipse Public License - v 1.0
</a></th>
</tr>
<tr>
<td>mockito</th>
<td><a href="http://code.google.com/p/mockito/">mockito</a></th>
<td>1.9.5</th>
<td>jar</th>
<td><a href="http://opensource.org/licenses/mit-license.php">MIT License
</a></th>
</tr>
</table>

### [jsprit-core bins](https://github.com/jsprit/mvn-rep/tree/master/releases/jsprit/jsprit-core)

### Maven Installation
<pre><code>&lt;dependency&gt;
   &lt;groupId&gt;jsprit&lt;/groupId&gt;
   &lt;artifactId&gt;jsprit-core&lt;/artifactId&gt;
   &lt;version&gt;release/snapshot-version&lt;/version&gt;
&lt;/dependency&gt;
</code></pre>

See also [Getting Started](https://github.com/jsprit/jsprit/wiki/Getting-Started).