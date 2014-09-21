###Importing Data

Use the `FileIO` class to import data into the MATLAB workspace. Initialize the `FileIO` class with the following command:

````matlab
obj = FileIO
```

Import files using the `import` method. For example, the following command will prompt you to select Agilent (.D) files to import into the MATLAB workspace:

````matlab
data = obj.import('FileType', '.D')
````

Append an existing data structure with additional files of any supported file type. Just include the name of your data structure when using the `import` method.

````matlab
data = obj.import('FileType', '.D', 'Data', data)
````

Need more help using the `FileIO` class? Use the `help` method on the MATLAB command line to print available methods and syntax for the `FileIO` class.

````matlab
obj.help
````

###Baseline Correction

Use the `BaselineCorrection` class for baseline correction. Intialize the `BaselineCorrection` class with the command:

````matlab
obj = BaselineCorrection
````

Calculate baselines with the `baseline` method. For example, determine the baseline for all ion chromatograms in your LC/MS dataset:

````matlab
data = obj.baseline(data, 'Samples', 'all', 'Ions', 'all')
````

Refine the baseline calculation by adjusting the parameters `Smoothness` and `Asymmetry`. Typical values for `Smoothness` range from 1E3 to 1E9, and `Asymmetry` from 1E-1 to 1E-5.

````matlab
data = obj.baseline(data, 'Samples', 'all', 'Ions', 'all', 'Smoothness', 10^7, 'Asymmetry', 10^-3)
````

Use the `help` method on the MATLAB command line to print available methods and syntax for the `BaselineCorrection` class.

````matlab
obj.help
````