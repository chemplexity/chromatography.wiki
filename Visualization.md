##[Visualization](#visualization)

Use the visualize method to quickly generate publication quality figures from your chromatography data.

##Syntax

````matlab
obj.visualize(data, 'OptionName', optionvalue)
````

##Examples

<table border="0" align="center" style="width:100%">

<th width="17.5%">Name</th>
<th width="17.5%">Value</th>
<th>Output</th>

<tr><td colspan="3"></td></tr>

<tr>
<td align="center" colspan="1"><code>'samples'</code></td>
<td align="center">
	<code>'all'</code>
</td>
<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/samples.png" width="100%"/>
</td>
</tr>

<tr></tr>

<tr>
<td align="center" colspan="1"><code>'samples'</code></td>
<td align="center">
	<code>[2,4]</code>
</td>
<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/tic.png" width="100%"/>
</td>	
</tr>

<tr><td colspan="3"></td></tr>

<tr>
<td align="center" colspan="1"><code>'ions'</code></td>
<td align="center">
	<code>'all'</code>
</td>
<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/ions.png" width="100%"/>
</td>
</tr>

<tr></tr>

<tr>
<td align="center" colspan="1"><code>'ions'</code></td>
<td align="center">
	<code>[4,10]</code>
</td>
<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/xic.png" width="100%"/>
</td>	
</tr>

<tr><td colspan="3" align="center">
<b>Axes Layout</b>
</td></tr>

<tr>
<td align="center" colspan="1"><code>'layout'</code></td>
<td align="center">
	<code>'stacked'</code>
</td>
<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/stacked.png" width="100%"/>
</td>
</tr>

<tr></tr>

<tr>
<td align="center" colspan="1"><code>'layout'</code></td>
<td align="center">
	<code>'overlaid'</code>
</td>
<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/full.png" width="100%"/>
</td>	
</tr>

<tr><td colspan="3" align="center">
<b>Axes Scale</b>
</td></tr>

<tr>
<td align="center" colspan="1"><code>'scale'</code></td>
<td align="center">
	<code>'normalized'</code>
</td>
<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/normalized.png" width="100%"/>
</td>
</tr>

<tr></tr>

<tr>
<td align="center" colspan="1"><code>'scale'</code></td>
<td align="center">
	<code>'full'</code>
</td>
<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/full.png" width="100%"/>
</td>	
</tr>

<tr><td colspan="3" align="center">
<b>Axes Limits</b>
</td></tr>

<tr>
<td align="center" colspan="1"><code>'xlim'</code></td>
<td align="center">
	<code>[10,30]</code>
</td>
<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/xlim.png" width="100%"/>
</td>		
</tr>

<tr></tr>

<tr>
<td align="center" colspan="1"><code>'ylim'</code></td>
<td align="center">
	<code>[2000, 20000]</code>
</td>
<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/ylim.png" width="100%"/>
</td>
</tr>

<tr><td colspan="3" align="center">
<b>Axes Legend</b>
</td></tr>

<tr>
<td align="center" colspan="1"><code>'legend'</code></td>
<td align="center">
	<code>'on'</code>
</td>
<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/legend.png" width="100%"/>
</td>
</tr>

<tr><td colspan="3" align="center">
<b>Axes Colormap</b>
</td></tr>

<tr>
<td align="center" colspan="1"><code>'colormap'</code></td>
<td align="center">
	<code>'gray'</code>
</td>
<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/colorgray.png" width="100%"/>
</td>
</tr>

<tr></tr>

<tr>
<td align="center" colspan="1"><code>'colormap'</code></td>
<td align="center">
	<code>'copper'</code>
</td>

<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/colorcopper.png" width="100%"/>
</td>
</tr>

<tr></tr>

<tr>
<td align="center" colspan="1"><code>'colormap'</code></td>
<td align="center">
	<code>'winter'</code>
</td>

<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/colorwinter.png" width="100%"/>
</td>
</tr>

<tr></tr>

<tr>
<td align="center" colspan="1"><code>'colormap'</code></td>
<td align="center">
	<code>'hsv'</code>
</td>

<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/colorhsv.png" width="100%"/>
</td>	
</tr>

<tr></tr>

<tr>
<td align="center" colspan="1"><code>'colormap'</code></td>
<td align="center">
	<code>'jet'</code>
</td>

<td valign="middle" align="center">
	<img src="https://raw.githubusercontent.com/chemplexity/chromatography/master/Documentation/Images/Visualization/colorjet.png" width="100%"/>
</td>
</tr>

<tr></tr>
	
</table>
