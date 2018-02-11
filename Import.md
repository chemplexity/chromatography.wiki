
# [Import](#import)

Use the <code>import</code> method to load raw data into the MATLAB workspace. Supported file extensions are listed in the chart <a href="#import_compatibility">below</a>.

## Contents
1. <a href="#import_syntax">Syntax</a></b>
2. <a href="#import_input">Input</a></b>
3. <a href="#import_options">Options</a></b>
4. <a href="#import_compatibility">Compatibility</a></b>

## <a name="import_syntax">Syntax</a>

````matlab
data = obj.import(filetype, 'OptionName', optionvalue,...)
````

## <a name="import_input">Input (required)</a>

<table border="0" align="center" width="100%">
<th>Name</th>
<th>Value</th>
<th>Description</th>

<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="filetype">filetype</a></code>
</td>

<td align="center">
<i>string</i>
</td>

<td align="justify">
Supported <a href="#import_compatibility">file extensions</a> (e.g. <code>'.CDF'</code>, <code>'.D'</code>, <code>'.RAW'</code>)
</td>

</tr>
</table>

## <a name="import_options">Options</a>

<table border="0" align="center" width="100%">

<th width="15%">Name</th>
<th width="20%">Value</th>
<th>Description</th>

<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="append">'append'</a></code>
</td>

<td align="center">
<i>structure</i>
</td>

<td align="justify">
Append new data to an existing data structure
</td>

</tr>

<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="append">'precision'</a></code>
</td>

<td align="center">
<i>integer</i>
</td>

<td align="justify">
Maximum number of decimal places allowed for m/z values
</td>

</tr>

<tr></tr>
<tr>

<td align="center" rowspan="1">
<code><a name="progress">'progress'</a></code>
</td>

<td align="center">
<code>'on'</code>, <code>'off'</code>
</td>

<td align="justify">
Displays import progress in the command window
</td>

</tr>
</table>

## <a name="import_compatibility">Compatibility</a>

<table border="0" align="center" style="width:100%">

<th width="15%" align="center">Type</th>
<th width="15%" align="center">Extension</th>
<th align="center" colspan="2">Instrument</th>
<th align="center">Model<sup>*</sup></th>

<tr></tr>
<tr>

<td align="center" valign="middle" rowspan="3">
<code>Agilent</code>
</td>



<td align="center" valign="middle" rowspan="3">
<code>.D</code>
</td>

<td align="center">HPLC</td>
<td align="center" valign="middle" rowspan="3">MS</td>
<td align="center"><code>6100 Series</code></td>

</tr>
<tr></tr>
<tr>

<td align="center">GC</td>
<td align="center"><code>5970 Series</code></td>

</tr>
<tr></tr>
<tr>

<td align="center" valign="middle" rowspan="3">
	<code>Thermo</code>
</td>

<td align="center" valign="middle" rowspan="3">
	<code>.RAW</code>
</td>

<td align="center" valign="middle" rowspan="3">HPLC</td>
<td align="center" valign="middle" rowspan="1">MS</td>

<td align="center" valign="middle" rowspan="3">
	<code>LCQ XP</code>, <code>LTQ XL</code>
</td>

</tr>
<tr></tr>
<td align="center" valign="middle" rowspan="1">MS/MS</td>
</tr>
<tr></tr>
<tr>

<td align="center" valign="middle" rowspan="3">
	<code>netCDF</code>
</td>

<td align="center" valign="middle" rowspan="3">
	<code>.CDF</code>
</td>

<td align="center">HPLC</td>
<td align="center" valign="middle" rowspan="3">MS</td>

<td align="center" valign="middle" rowspan="3">
	<code>Agilent</code>, <code>Thermo</code>, <code>Bruker</code>, <code>Waters</code>
</td>

</tr>
<tr></tr>
<tr>

<td align="center">GC</td>

</tr>
</table>
  *Compatibility confirmed, but potentially not limited to. Please submit any issues or file type requests <a href="https://github.com/chemplexity/chromatography/issues">here</a>.