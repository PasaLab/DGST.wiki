## Configuration File

The default configuration file of DGST is [conf/conf.properties](https://github.com/PasaLab/DGST/blob/master/conf/conf.properties). 

## Core Parameters

The core parameters required by DGST are：

<table>
    <tr>
	<td><b>Parameter Name</b></td>
        <td><b>Default</b></td>
        <td><b>Meaning</b></td>
    </tr>
    <tr>
	<td>alphabet.num</td>
        <td>128</td>
        <td>Size of alphabet</td>
    </tr>
    <tr>
	<td>div.start</td>
        <td>2</td>
        <td>Initial count window size in sub-tree partitioning</td>
    </tr>
    <tr>
	<td>div.step</td>
        <td>4</td>
        <td>Count window step size in sub-tree partitioning</td>
    </tr>
    <tr>
	<td>root.max.count</td>
        <td>2000000</td>
        <td>Maximum sub-tree size (i.e., maximum S-prefix frequency)</td>
    </tr>
   <tr>
	<td>fs.extra.len</td>
        <td>1024</td>
        <td>Tail length of input split</td>
    </tr>
    <tr>
	<td>first.buffer</td>
        <td>10</td>
        <td>Number of symbols in the first element of the local LCP-Range array</td>
    </tr>
    <tr>
	<td>lcp.range</td>
        <td>128</td>
        <td>Size of range in the LCP-Range structure</td>
    </tr>
    <tr>
	<td>sorting.method</td>
        <td>java</td>
        <td>Element-wise sorting method </td>
    </tr>
    <tr>
	<td>grouping.method</td>
        <td>bfhg</td>
        <td>Sub-tree construction task allocation strategy</td>
    </tr>
    <tr>
	<td>spark.partitions</td>
        <td>96</td>
        <td>Computation parallelism on Spark</td>
    </tr>
    <tr>
	<td>input.dir</td>
        <td>hdfs://master:9000/input</td>
        <td>The input data path on HDFS or local file system</td>
    </tr>
    <tr>
	<td>output.location</td>
        <td>hdfs://master:9000/output</td>
        <td>The output data path on HDFS or local file system</td>
    </tr>
    <tr>
	<td>working.dir</td>
        <td>hdfs://master:9000/tmp</td>
        <td>The tempoaray data path on HDFS or local file system</td>
    </tr>
    <tr>
	<td>merged.filename</td>
        <td>merged</td>
        <td>Name of the merged string</td>
    </tr>
</table>
