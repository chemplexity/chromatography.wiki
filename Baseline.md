
#[Baseline](#baseline)

The <code>baseline</code> method uses an <a href="#baseline_references">asymmetric least squares</a> approach for baseline correction. The <code>baseline</code> method accepts chromatograms from your chromatography <code>data</code> and returns a global baseline for each signal.

##Contents
1. <a href="#baseline_syntax">Syntax</a>
2. <a href="#baseline_input">Input</a>
3. <a href="#baseline_options">Options</a>
4. <a href="#baseline_examples">Examples</a>
5. <a href="#baseline_references">References</a>

##<a name="baseline_syntax">Syntax</a>

````matlab
data = obj.baseline(data, 'OptionName', optionvalue,...)
````

##<a name="baseline_input">Input</a>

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

##<a name="baseline_options">Options</a>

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
<code><a name="smoothness">'smoothness'</a></code>
</td>

<td align="center">
<i>value</i>
</td>

<td align="justify">
Sets the <code>smoothness</code> parameter to desired value
</td>

</tr>

<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="asymmetry">'asymmetry'</a></code>
</td>

<td align="center">
<i>value</i>
</td>

<td align="justify">
Sets the <code>asymmetry</code> parameter to desired value
</td>

</tr>
</table>

##<a name="baseline_examples">Examples</a>

Manually set the parameters used for baseline calculation using the <a href="#smoothness"><code>smoothness</code></a> and <a href="#asymmetry"><code>asymmetry</code></a> options. Suggested ranges for these parameters are given below.

<table border="0" align="center" style="width:100%">

<th align="center">Parameter</th>
<th align="center">Lower</th>
<th align="center">Upper</th>
<th align="center">Default</th>

<tr></tr>
<tr>

<td align="center">
<a href="#smoothness"><code>'smoothness'</code></a>
</td>

<td align="center"><b>10<sup>3</sup></b></td>
<td align="center"><b>10<sup>9</sup></b></td>
<td align="center"><b>10<sup>6</sup></b></td>

</tr>
<tr></tr>
<tr>

<td align="center">
<a href="#asymmetry"><code>'asymmetry'</code></a>
</td>

<td align="center"><b>10<sup>-6</sup></b></td>
<td align="center"><b>10<sup>-1</sup></b></td>
<td align="center"><b>10<sup>-3</sup></b></td>

</tr>
</table>

<table border="0" align="center" style="width:100%">
<tr>

<td colspan="2" rowspan="3" align="center" width="1%"><b>Parameter</b></td>
<td colspan="3" align="center"><a href="#smoothness"><code>'smoothness'</code></a></td>

</tr>
<tr></tr>
<tr>

<td align="center"><b>10<sup>3</sup></b></td>
<td align="center"><b>10<sup>6</sup></b></td>
<td align="center"><b>10<sup>9</sup></b></td>

</tr>
<tr></tr>
<tr>

<td rowspan="5" align="center"><a href="#asymmetry"><code>'asymmetry'</code></a></td>

<td align="center"><b>10<sup>-1</sup></b></td>
<td align="center" valign="middle"><img src="https://raw.githubusercontent.com/chemplexity/chemplexity.github.io/master/_includes/images/Baseline/s3a-1.png" width="100%"/></td>
<td align="center" valign="middle"><img src="https://raw.githubusercontent.com/chemplexity/chemplexity.github.io/master/_includes/images/Baseline/s6a-1.png" width="100%"/></td>
<td align="center" valign="middle"><img src="https://raw.githubusercontent.com/chemplexity/chemplexity.github.io/master/_includes/images/Baseline/s9a-1.png" width="100%"/></td>

</tr>
<tr></tr>
<tr>

<td align="center"><b>10<sup>-3</sup></b></td>
<td align="center" valign="middle"><img src="https://raw.githubusercontent.com/chemplexity/chemplexity.github.io/master/_includes/images/Baseline/s3a-3.png" width="100%"/></td>
<td align="center" valign="middle"><img src="https://raw.githubusercontent.com/chemplexity/chemplexity.github.io/master/_includes/images/Baseline/s6a-3.png" width="100%"/></td>
<td align="center" valign="middle"><img src="https://raw.githubusercontent.com/chemplexity/chemplexity.github.io/master/_includes/images/Baseline/s9a-3.png" width="100%"/></td>

</tr>
<tr></tr>
<tr>

<td align="center"><b>10<sup>-6</sup></b></td>
<td align="center" valign="middle"><img src="https://raw.githubusercontent.com/chemplexity/chemplexity.github.io/master/_includes/images/Baseline/s3a-6.png" width="100%"/></td>
<td align="center" valign="middle"><img src="https://raw.githubusercontent.com/chemplexity/chemplexity.github.io/master/_includes/images/Baseline/s6a-6.png" width="100%"/></td>
<td align="center" valign="middle"><img src="https://raw.githubusercontent.com/chemplexity/chemplexity.github.io/master/_includes/images/Baseline/s9a-6.png" width="100%"/></td>

</tr>
</table>

##<a name="baseline_references">References</a>

* <a href="http://pubs.acs.org/doi/abs/10.1021/ac034173t">P.H.C. Eilers, Analytical Chemistry, 75 (2003) 3631</a>

