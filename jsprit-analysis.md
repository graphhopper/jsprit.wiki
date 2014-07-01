### Dependencies 
jsprit-analysis depends on the following artifacts and their dependencies. If you do not use Maven managing your dependencies, you need to put these jars into your project's classpath.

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
<td>jfreechart</td>
<td><a href="http://www.jfree.org/jfreechart/">jfreechart</a></td>
<td>1.0.14</td>
<td>jar</td>
<td><a href="http://www.jfree.org/jfreechart/">LGPLv3</a></td>
</tr>
<tr>
<td>graphstream</td>
<td><a href="http://graphstream-project.org/download/">gs-core</a></td>
<td>1.2</td>
<td>jar</td>
<td><a href="http://www.jfree.org/jfreechart/">LGPLv3</a></td>
</tr>
<tr>
<td>graphstream</td>
<td><a href="http://graphstream-project.org/download/">gs-ui</a></td>
<td>1.2</td>
<td>jar</td>
<td><a href="http://www.jfree.org/jfreechart/">LGPLv3</a></td>
</tr>
</table> 

Note that jfreechart's dependencies can be downloaded along with jfreechart.

#### provided

The following dependencies are required to compile and run jsprit but is provided (since it is assumed that at this point your already have jsprit-core in your classpath).

<table>
<tr>
<th>groupId</th>
<th>artifactId</th>
<th>version</th>
<th>type</th>
<th>license</th>
</tr>
<tr>
<td>jsprit</td>
<td>jsprit-core</td>
<td>{version}</td>
<td>jar</td>
<td><a href="https://github.com/jsprit/jsprit/blob/master/license.txt">LGPLv3</a></td>
</tr>
</table>


- [jfreechart](http://www.jfree.org/jfreechart/) (v1.0.14) - its dependencies can be downloaded along with jfreechart -
- [graphstream gs-core](http://graphstream-project.org/download/) (v1.2)
- [graphstream gs-ui](http://graphstream-project.org/download/) (v1.2)

### [analysis-release binaries](https://github.com/jsprit/mvn-rep/tree/master/releases/jsprit/jsprit-analysis)

### Maven Installation
<pre><code>&lt;dependency&gt;
   &lt;groupId&gt;jsprit&lt;/groupId&gt;
   &lt;artifactId&gt;jsprit-analysis&lt;/artifactId&gt;
   &lt;version&gt;release/snapshot-version&lt;/version&gt;
&lt;/dependency&gt;
</code></pre>

See also [Getting Started](https://github.com/jsprit/jsprit/wiki/Getting-Started).