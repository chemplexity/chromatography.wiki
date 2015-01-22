#[Visualization](#visualization)

Use the <code>visualize</code> method to generate publication quality figures from your chromatography data. See the documentation below for more information about getting started.

##Contents
1. <a href="#visualization_syntax">Syntax</a></b>
2. <a href="#visualization_input">Input</a></b>
3. <a href="#visualization_options">Options</a></b>
4. <a href="#visualization_examples">Examples</a></b>

##<a name="visualization_syntax">Syntax</a>

````matlab
fig = obj.visualize(data, 'OptionName', optionvalue,...)
````

##<a name="visualization_input">Input</a>

<table border="0" align="center" width="100%">
<th>Name</th>
<th>Value</th>
<th>Description</th>

<tr></tr>

<tr>

<td align="center" rowspan="1"><code><a name="data">'data'</a></code></td>

<td align="center"><i>structure</i></td>
<td align="justify">Structure containing a chromatography dataset</td>

</tr>

</table>

##<a name="visualization_options">Options</a>

<table border="0" align="center" width="100%">

<th width="15%">Name</th>
<th width="18%">Value</th>
<th>Description</th>

<tr>
</tr>
<tr>

<td align="center" rowspan="3">
<code><a name="samples">'samples'</a></code>
</td>

<td align="center"><code>'all'</code></td>
<td align="justify">Selects all <code>samples</code> in <code><a href="#data">data</a></code></td>

</tr>
<tr></tr>
<tr>

<td align="center"><i>index</i></td>
<td align="justify">Row index of <code>samples</code> in <code><a href="#data">data</a></code></td> 

</tr>
<tr></tr>
<tr>

<td align="center" rowspan="5">
	<code><a name="ions">'ions'</a></code>
</td>

<td align="center"><code>'all'</code></td>
<td align="justify">Selects all <code>ion chromatograms</code> in <code><a href="#samples">samples</a></code></td>

</tr>
<tr></tr>
<tr>

<td align="center"><code>'tic'</code></td>
<td align="justify">Selects all <code>total ion chromatograms</code> in <code><a href="#samples">samples</a></code></td>

</tr>
<tr></tr>
<tr>

<td align="center"><i>index</i></td>
<td align="justify">Column index of <code>ion chromatograms</code> in <code><a href="#samples">samples</a></code></td> 

</tr>
<tr></tr>
<tr>

<td align="center" rowspan="3">
<code><a name="layout">'layout'</a></code>
</td>

<td align="center"><code>'overlaid'</code></td>
<td align="justify">Overlays all <code>chromatograms</code> on a single axes</td>

</tr>
<tr></tr>
<tr>

<td align="center"><code>'stacked'</code></td>
<td align="justify">Stacks <code>chromatograms</code> on multiple axes by <code><a href="#samples">samples</a></code></td>

</tr>
<tr></tr>
<tr>

<td align="center" rowspan="3">
<code><a name="scale">'scale'</a></code>
</td>

<td align="center"><code>'full'</code></td>
<td align="justify">Scales <code>chromatograms</code> relative to y-max in <code><a href="#samples">samples</a></code></td> 

</tr>
<tr></tr>
<tr>

<td align="center"><code>'normalized'</code></td>
<td align="justify">Scales <code>chromatograms</code> relative to y-max in <code><a href="#ions">ions</a></code></td>

</tr>
<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="xlim">'xlim'</a></code>
</td>

<td align="center">[<i>xmin</i>, <i>xmax</i>]</td>
<td align="justify">Sets x-axis limits to <code>xmin</code> and <code>xmax</code></td>

</tr>
<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="ylim">'ylim'</a></code>
</td>

<td align="center">[<i>ymin</i>,<i>ymax</i>]</td>
<td align="justify">Sets y-axis limits to <code>ymin</code> and <code>ymax</code></td>

</tr>
<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="legend">'legend'</a></code>
</td>

<td align="center"><code>'on'</code> | <code>'off'</code></td>
<td align="justify">Display legend with names of <code>chromatograms</code></td>

</tr>
<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="colormap">'colormap'</a></code>
</td>

<td align="center"><i>name</i></td>
<td align="justify">Selects colormap to apply to <code>chromatograms</code></td>

</tr>
<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="export">'export'</a></code>
</td>

<td align="center"><i>cell</i></td>
<td align="justify">Export image of figure (<a href="http://www.mathworks.com/help/matlab/ref/print.html">MATLAB documentation</a>)</td>

</tr>
<tr></tr>
</table>

##<a name="visualization_examples">Examples</a>

The figures below were generated from the <code>[example data](https://github.com/chemplexity/chromatography/tree/master/Examples/Data)</code> included with this toolbox.

<table border="0" align="center" style="width:100%">

<th width="5%">Name</th>
<th width="5%">Value</th>
<th>Output</th>

<tr>

<td colspan="3" align="center"><b>Sample Selection</b></td>

</tr>
<tr>

<td align="center" colspan="1">
<code><a href="#samples">'samples'</a></code>
</td>

<td align="center"><code>'all'</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/samples.png" width="100%"/></td>

</tr>
<tr></tr>
<tr>

<td align="center" colspan="1">
<code><a href="#samples">'samples'</a></code>
</td>

<td align="center"><code>[2,4]</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/tic.png" width="100%"/></td>	

</tr>
<tr>

<td colspan="3" align="center"><b>Ion Selection</b></td>

</tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#ions">'ions'</a></code>
</td>

<td align="center"><code>'all'</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/ions.png" width="100%"/></td>

</tr>
<tr></tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#ions">'ions'</a></code>
</td>

<td align="center"><code>[4,10]</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/xic.png" width="100%"/></td>

</tr>
<tr>

<td colspan="3" align="center"><b>Axes Layout</b></td>

</tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#layout">'layout'</a></code>
</td>

<td align="center"><code>'stacked'</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/stacked.png" width="100%"/></td>

</tr>
<tr></tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#layout">'layout'</a></code>
</td>

<td align="center"><code>'overlaid'</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/full.png" width="100%"/></td>	

</tr>
<tr>

<td colspan="3" align="center"><b>Axes Scale</b></td>

</tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#scale">'scale'</a></code>
</td>

<td align="center"><code>'normalized'</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/normalized.png" width="100%"/></td>

</tr>
<tr></tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#scale">'scale'</a></code>
</td>

<td align="center"><code>'full'</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/full.png" width="100%"/></td>	

</tr>
<tr>

<td colspan="3" align="center"><b>Axes Limits</b></td>

</tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#xlim">'xlim'</a></code>
</td>

<td align="center"><code>[10,30]</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/xlim.png" width="100%"/></td>		

</tr>
<tr></tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#ylim">'ylim'</a></code>
</td>

<td align="center"><code>[2000,20000]</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/ylim.png" width="100%"/></td>

</tr>
<tr>

<td colspan="3" align="center"><b>Axes Legend</b></td>

</tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#legend">'legend'</a></code>
</td>

<td align="center"><code>'on'</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/legend.png" width="100%"/></td>

</tr>
<tr>

<td colspan="3" align="center"><b>Axes Colormap</b></td>

</tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#colormap">'colormap'</a></code>
</td>

<td align="center"><code>'gray'</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/colorgray.png" width="100%"/></td>

</tr>
<tr></tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#colormap">'colormap'</a></code>
</td>

<td align="center"><code>'copper'</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/colorcopper.png" width="100%"/></td>

</tr>
<tr></tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#colormap">'colormap'</a></code>
</td>

<td align="center"><code>'winter'</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/colorwinter.png" width="100%"/></td>

</tr>
<tr></tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#colormap">'colormap'</a></code>
</td>

<td align="center"><code>'hsv'</code></td>
<td valign="middle" align="center" style="width:65%"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/colorhsv.png" width="100%"/></td>	

</tr>
<tr></tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#colormap">'colormap'</a></code>
</td>

<td align="center"><code>'jet'</code></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/colorjet.png" width="100%"/></td>

</tr>

<tr>

<td colspan="3" align="center"><b>Multiple Options</b></td>

</tr>
<tr>

<td align="center" colspan="1">	
<code><a href="#layout">'layout'</a></code><br>
<code><a href="#scale">'scale'</a></code><br>
<code><a href="#legend">'legend'</a></code>
</td>

<td align="center">
<code>'stacked'</code><br>
<code>'normalized'</code><br>
<code>'on'</code>
</td>

<td valign="middle" align="center" style="width:65%"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/stacked_normalized_legend.png" width="100%"/></td>	

</tr>
<tr></tr>

<tr>

<td align="center" colspan="1">	
<code><a href="#ions">'ions'</a></code><br>
<code><a href="#xlim">'xlim'</a></code><br>
<code><a href="#legend">'legend'</a></code><br>
<code><a href="#colormap">'colormap'</a></code>
</td>

<td align="center">
<code>[4,7,10]</code><br>
<code>[15,25]</code><br>
<code>'on'</code><br>
<code>'hsv'</code>
</td>

<td valign="middle" align="center" style="width:65%"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/ions_xlim_legend_hsv.png" width="100%"/></td>	

</tr>
<tr></tr>

<tr>

<td align="center" colspan="1">	
<code><a href="#ions">'ions'</a></code><br>
<code><a href="#scale">'scale'</a></code><br>
<code><a href="#xlim">'xlim'</a></code><br>
<code><a href="#legend">'legend'</a></code><br>
<code><a href="#colormap">'colormap'</a></code>
</td>

<td align="center">
<code>[4,10]</code><br>
<code>'normalized'</code><br>
<code>[15,25]</code><br>
<code>'on'</code><br>
<code>'copper'</code><br>
</td>

<td valign="middle" align="center" style="width:65%"><img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/ions_scale_xlim_legend_colormap.png" width="100%"/></td>	

</tr>
<tr></tr>
</table>
