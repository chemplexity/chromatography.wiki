<b>Chromatography Toolbox</b> (<code>v0.1.51</code>) provides command line data processing methods for chromatography and mass spectrometry data in MATLAB.

### Table of Contents
   1. [Initialize](#initialize)
   2. [Import](#import)
   3. [Baseline](#baseline)
   4. [Smooth](#smooth)
   5. [Integrate](#integrate)
   6. [Visualize](#visualize)

### <a name="initialize">Initialize</a>
Initialize the <code>Chromatography</code> class to use any of the following methods: <a href="https://github.com/chemplexity/chromatography/wiki/Import"><code>import</code></a>, <a 
href="https://github.com/chemplexity/chromatography/wiki/Centroid"><code>centroid</code></a>, <a href="https://github.com/chemplexity/chromatography/wiki/Baseline"><code>baseline</code></a>, <a href="https://github.com/chemplexity/chromatography/wiki/Smooth"><code>smooth</code></a>, <a href="https://github.com/chemplexity/chromatography/wiki/Integrate"><code>integrate</code></a>, <a href="https://github.com/chemplexity/chromatography/wiki/Visualize"><code>visualize</code></a>.

````matlab
obj = Chromatography
````

### <a name="import" href="https://github.com/chemplexity/chromatography/wiki/Import">Import</a>  
Import raw data into the MATLAB workspace with the <code>import</code> method. Supported formats include: Agilent (.D), Thermo (.RAW), and netCDF (.CDF).

````matlab
data = obj.import(filetype, 'OptionName', optionvalue)
````

### <a name="baseline" href="https://github.com/chemplexity/chromatography/wiki/Baseline">Baseline</a>  
Perform baseline correction with the <code>baseline</code> method.

````matlab
data = obj.baseline(data, 'OptionName', optionvalue)
````

### <a name="smooth" href="https://github.com/chemplexity/chromatography/wiki/Smooth">Smooth</a>  
Smooth raw data with the <code>smooth</code> method.

````matlab
data = obj.smooth(data, 'OptionName', optionvalue)
````

### <a name="integrate" href="https://github.com/chemplexity/chromatography/wiki/Integrate">Integrate</a>  
Find peaks and determine peak area using the <code>integrate</code> method.

````matlab
data = obj.integrate(data, 'OptionName', optionvalue)
````

### <a name="visualize" href="https://github.com/chemplexity/chromatography/wiki/Visualize">Visualize</a>  
Plot data and export high quality figures using the <code>visualize</code> method.

````matlab
fig = obj.visualize(data, 'OptionName', optionvalue)
````