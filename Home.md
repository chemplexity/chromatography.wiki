## Table of Contents

###Methods
   1. [Initialize](https://github.com/chemplexity/chromatography/wiki#initialize)
   2. [Import](https://github.com/chemplexity/chromatography/wiki/Import)
   3. [Baseline](https://github.com/chemplexity/chromatography/wiki#baseline)
   4. [Integration](https://github.com/chemplexity/chromatography/wiki#integration)
   5. [Visualization](https://github.com/chemplexity/chromatography/wiki/Visualization)

##Initialize

To get started, load the `Chromatography` class.

````matlab
obj = Chromatography
````

##Baseline

Perform baseline correction of chromatographic data.

####Syntax
````matlab
obj.baseline(data)
obj.baseline(data, 'OptionName', optionvalue...)
````

##Integrate

Perform peak detection and calculate peak area.

####Syntax
````matlab
obj.integrate(data)
obj.integrate(data, 'OptionName', optionvalue...)
````