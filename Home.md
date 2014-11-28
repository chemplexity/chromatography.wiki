## Table of Contents

###Methods
   1. [Initialize](https://github.com/chemplexity/chromatography/wiki#initialize)
   2. [Import](https://github.com/chemplexity/chromatography/wiki#import)
   3. [Baseline](https://github.com/chemplexity/chromatography/wiki#baseline)
   4. [Integration](https://github.com/chemplexity/chromatography/wiki#integration)
   5. [Visualization](https://github.com/chemplexity/chromatography/wiki#visualization)

##Initialize

To get started, load the `Chromatography` class.

````matlab
obj = Chromatography
````

##Import

Import raw instrument data files in the MATLAB workspace with the `import` method. 

####Syntax
````matlab
obj.import(filetype)
obj.import(filetype, 'OptionName', optionvalue...)
````

####Baseline

Perform baseline correction of chromatographic data.

####Syntax
````matlab
obj.baseline(data)
obj.baseline(data, 'OptionName', optionvalue...)
````

####Integrate

Perform peak detection and calculate peak area.

####Syntax
````matlab
obj.integrate(data)
obj.integrate(data, 'OptionName', optionvalue...)
````

####Visualization

Plot chromatograms, baselines, and curve fitting results

####Syntax
````matlab
obj.visualize(data)
obj.visualize(data, 'OptionName', optionvalue...)
````
