#[Integrate](#integrate)

The integrate method provides information about peaks such as: retention time, area, width, height and the curve fitting results. This information is determined through curve fitting analysis with an <a href="#integrate_references">exponential-gaussian hybrid model</a>.

##Contents
1. <a href="#integrate_syntax">Syntax</a>
2. <a href="#integrate_input">Input</a>
3. <a href="#integrate_options">Options</a>
4. <a href="#integrate_examples">Examples</a>
5. <a href="#integrate_references">References</a>

##<a name="integrate_syntax">Syntax</a>

````matlab
data = obj.integrate(data, 'OptionName', optionvalue,...)
````

##<a name="integrate_input">Input</a>

<table border="0" align="center" width="100%">
<th>Name</th>
<th>Value</th>
<th>Description</th>

<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="data">'data'</a></code>
</td>

<td align="center">
<i>structure</i>
</td>

<td align="justify">
Structure containing chromatography data
</td>

</tr>
</table>

##<a name="integrate_options">Options</a>

<table border="0" align="center" width="100%">

<th width="15%">Name</th>
<th width="20%">Value</th>
<th>Description</th>

<tr></tr>
<tr>

<td align="center" rowspan="3">
<code><a name="samples">'samples'</a></code>
</td>

<td align="center">
<code>'all'</code>
</td>

<td align="justify">
Selects all <code>samples</code> in <code><a href="#data">data</a></code>
</td>

</tr>
<tr></tr>
<tr>

<td align="center">
<i>index</i>
</td>

<td align="justify">
Row index of <code>samples</code> in <code><a href="#data">data</a></code>
</td>

</tr>
<tr></tr>
<tr>

<td align="center" rowspan="5">
<code><a name="ions">'ions'</a></code>
</td>

<td align="center">
<code>'all'</code>
</td>

<td align="justify">
Selects all <code>ion chromatograms</code> in <code><a href="#samples">samples</a></code>
</td>

</tr>
<tr></tr>
<tr>

<td align="center">
<code>'tic'</code>
</td>

<td align="justify">
Selects all <code>total ion chromatograms</code> in <code><a href="#samples">samples</a></code>
</td>

</tr>
<tr></tr>
<tr>

<td align="center">
<i>index</i>
</td>

<td align="justify">
Column index of <code>ion chromatograms</code> in <code><a href="#samples">samples</a></code>
</td> 

</tr>
<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="center">'center'</a></code>
</td>

<td align="center">
<i>value</i>
</td>

<td align="justify">
Sets the <code>center</code> of window to search for peaks
</td>

</tr>

<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="width">'width'</a></code>
</td>

<td align="center">
<i>value</i>
</td>

<td align="justify">
Sets the <code>width</code> of window to search for peaks
</td>

</tr>
<tr></tr>
<tr>

<td align="center" rowspan="5">
<code><a name="results">'results'</a></code>
</td>

<td align="center">
<code>'reset'</code>
</td>

<td align="justify">
Clears existing peak data before saving results
</td>

</tr>
<tr></tr>
<tr>

<td align="center">
<code>'append'</code>
</td>

<td align="justify">
Appends results to existing peak data
</td>

</tr>
<tr></tr>
<tr>

<td align="center">
<code>'replace'</code>
</td>

<td align="justify">
Replace last results with most recent peak data
</td>

</tr>
</table>

##<a name="integrate_examples">Examples</a>

<table border="0" align="center" style="width:100%">

<th width="5%">Name</th>
<th width="5%">Value</th>
<th>Output</th>

<tr></tr>
<tr>

<td align="center" colspan="1">
<code><a href="#samples">'samples'</a></code><br>
<code><a href="#ions">'ions'</a></code><br>
<code><a href="#center">'center'</a></code>
</td>

<td align="center">
<code>1</code><br>
<code>'tic'</code><br>
<code>18.5</code>
</td>

<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chemplexity.github.io/master/_includes/images/Integrate/defaultintegrate.png" width="70%"/></td>

</tr>
<tr></tr>

<tr>

<td align="center" colspan="1">
<code><a href="#samples">'samples'</a></code><br>
<code><a href="#ions">'ions'</a></code><br>
<code><a href="#center">'center'</a></code>
</td>

<td align="center">
<code>1</code><br>
<code>'tic'</code><br>
<code>19.5</code>
</td>

<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chemplexity.github.io/master/_includes/images/Integrate/integratecenter.png" width="70%"/></td>

</tr>
<tr></tr>
<tr>

<td align="center" colspan="1">
<code><a href="#samples">'samples'</a></code><br>
<code><a href="#ions">'ions'</a></code><br>
<code><a href="#center">'center'</a></code><br>
<code><a href="#center">'width'</a></code>
</td>

<td align="center">
<code>1</code><br>
<code>'tic'</code><br>
<code>20.5</code><br>
<code>1.0</code>
</td>

<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/chemplexity/chemplexity.github.io/master/_includes/images/Integrate/integratecenterwidth.png" width="70%"/></td>

</tr>
<tr></tr>

</table>

##<a name="integrate_references">References</a>

* <a href="http://www.sciencedirect.com/science/article/pii/S0021967301005945"> K. Lan, et. al. Journal of Chromatography A, 915 (2001) 1</a>
