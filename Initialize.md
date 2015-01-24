#[Initialize](#initialize)

Initialize the <code>Chromatography</code> class to use any of the following methods: <a href="https://github.com/chemplexity/chromatography/wiki/Import"><code>import</code></a>, <a href="https://github.com/chemplexity/chromatography/wiki/Baseline"><code>baseline</code></a>, <a href="https://github.com/chemplexity/chromatography/wiki/Integrate"><code>integrate</code></a>, <a href="https://github.com/chemplexity/chromatography/wiki/Visualize"><code>visualize</code></a>.

##<a name="initialize_syntax">Syntax</a>

````matlab
obj = Chromatography
````

##<a name="initialize_methods">Methods</a>

###<a href="https://github.com/chemplexity/chromatography/wiki/Import">1. Import</a>  
Import data into the MATLAB workspace with the <code>import</code> method.

````matlab
data = obj.import(filetype, 'OptionName', optionvalue)
````

###<a href="https://github.com/chemplexity/chromatography/wiki/Baseline">2. Baseline</a>  
Perform baseline correction with the <code>baseline</code> method.

````matlab
data = obj.baseline(data, 'OptionName', optionvalue)
````

###<a href="https://github.com/chemplexity/chromatography/wiki/Integrate">3. Integrate</a>  
Find peaks and determine peak area using the <code>integrate</code> method.

````matlab
data = obj.integrate(data, 'OptionName', optionvalue)
````

###<a href="https://github.com/chemplexity/chromatography/wiki/Visualize">4. Visualize</a>  
Plot data and export high quality figures using the <code>visualize</code> method.

````matlab
fig = obj.visualize(data, 'OptionName', optionvalue)
````