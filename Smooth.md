
# [Smooth](#smooth)

The <code>smooth</code> function uses an <a href="#smoothing_references">asymmetric least squares</a> method for signal smoothing.  

## Contents
1. <a href="#smoothing_syntax">Syntax</a>
2. <a href="#smoothing_input">Input</a>
3. <a href="#smoothing_options">Options</a>
4. <a href="#smoothing_references">References</a>

## <a name="smoothing_syntax">Syntax</a>

````matlab
data = obj.smooth(data, 'OptionName', optionvalue)
````

## <a name="smoothing_input">Input</a>

<table border="0" align="center" width="100%">
<th>Name</th>
<th>Value</th>
<th>Description</th>

<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="data">data</a></code>
</td>

<td align="center">
<i>structure</i>
</td>

<td align="justify">
Structure containing chromatography data
</td>

</tr>
</table>

## <a name="smoothing_options">Options</a>

<table border="0" align="center" width="100%">

<th width="15%">Name</th>
<th width="20%">Value</th>
<th>Description</th>

<tr></tr><tr>

<td align="center" rowspan="3"><code><a name="samples">'samples'</a></code></td>
<td align="center"><code>'all'</code></td>
<td align="justify">Select all <code>samples</code> in <code><a href="#data">data</a></code></td>

</tr><tr></tr><tr>

<td align="center"><i>index</i></td>
<td align="justify">Row index of <code>samples</code> in <code><a href="#data">data</a></code></td>

</tr><tr></tr><tr>

<td align="center" rowspan="5"><code><a name="ions">'ions'</a></code></td>
<td align="center"><code>'all'</code></td>
<td align="justify">Select all <code>ion chromatograms</code> in <code><a href="#samples">samples</a></code></td>

</tr><tr></tr><tr>

<td align="center"><code>'tic'</code></td>
<td align="justify">Select all <code>total ion chromatograms</code> in <code><a href="#samples">samples</a></code></td>

</tr><tr></tr><tr>

<td align="center"><i>index</i></td>
<td align="justify">Column index of <code>ion chromatograms</code> in <code><a href="#samples">samples</a></code></td> 

</tr><tr></tr><tr>

<td align="center" rowspan="1"><code><a name="smoothness">'smoothness'</a></code></td>
<td align="center"><i>value</i></td>
<td align="justify">Sets the <code>smoothness</code> parameter to <i>value</i> (range: <code>1E0</code> to <code>1E4</code>)</td>

</tr><tr></tr><tr>

<td align="center" rowspan="1"><code><a name="asymmetry">'asymmetry'</a></code></td>
<td align="center"><i>value</i></td>
<td align="justify">Sets the <code>asymmetry</code> parameter to <i>value</i> (default: <code>0.5</code>)</td>

</tr></table>

## <a name="smoothing_references">References</a>

* <a href="http://pubs.acs.org/doi/abs/10.1021/ac034173t">P.H.C. Eilers, Analytical Chemistry, 75 (2003) 3631</a>
