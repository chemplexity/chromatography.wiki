#[Visualization](#visualization)

Use the <code>visualize</code> method to generate publication quality figures of your chromatography dataset. A number of 


##[Syntax](#visualization_syntax)

````matlab
obj.visualize(data, 'OptionName', optionvalue)
````

##[Input](#visualization_input)

<table width="100%">
<th>Name</th>
<th>Value</th>
<th>Description</th>

<tr><td colspan="3"></td></tr>

<tr>

<td align="center" rowspan="1"><code><a name="data">'data'</a></code></td>

<td align="center"><i>structure</i></td>
<td align="justify">Structure containing a chromatography dataset</td>

</tr>

</table>

##[Options](#visualization_options)

<table border="0" align="center" width="100%">

<th width="20%">Name</th>
<th width="20%">Value</th>
<th>Description</th>

<tr>

<td colspan="3"></td>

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
<td align="justify" nowrap>Row index of <code>samples</code> in <code><a href="#data">data</a></code></td> 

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
<td align="justify">Displays a legend containing names of <code>chromatograms</code></td>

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

<td align="center">{<i>file</i>, <i>format</i>, <i>dpi</i>}</td>
<td align="justify" nowrap>Exports figure as an image file (<a href="http://www.mathworks.com/help/matlab/ref/print.html">see MATLAB documentation</a>)</td>

</tr>
<tr></tr>
</table>

##[Examples](#visualization_examples)


<table border="0" align="center" style="width:100%">

<th width="5%">Name</th>
<th width="5%">Value</th>
<th>Output</th>

<tr>

<td colspan="3"></td>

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

<td colspan="3"></td>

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
<tr></tr>

</table>
