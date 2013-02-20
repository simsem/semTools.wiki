# semTools: Useful tools for structural equation modeling

The goal of this package is to collect useful functions for structural equation modeling in a single, easily accessible place. Everyone is invited to send functions to us and we will maintain the functions for you. Click [here](https://github.com/simsem/semTools/wiki/Functions) for the list of all current functionality of this package and the near future development.

## Announcement

### [February 15, 2013] Latest Update: semTools, Version 0.3-1

This version is available in KRAN only. The problem in the **lisrel2lavaan** function has been fixed. 

### [February 11, 2013] Bugs report: semTools, Version 0.3-0

We have found a major bug in the **lisrel2lavaan** function. Potential users please wait until we have fixed the issues.

### [February 10, 2013] Latest Update: semTools, Version 0.3-0

This version is available in CRAN and KRAN. The **lisrel2lavaan** function is added to translate LISREL syntax to lavaan parameter table with an option to analyze data directly. Many useful functions are added as supplementary functions for _OpenMx_: **standardizeMx** to standardize parameters in a RAM model, **fitMeasuresMx** to find fit measures for an OpenMx output, **nullMx** to analyze null model, and **saturateMx** to analyze saturate model. The **auxiliary** function is fixed to take care all possible models with continuous indicators, is designed to handle the script directly (instead of taking the lavaan output), and is designed to forcefully change the missing option as "fiml". The **tukeySEM** function is added to Ccalculate Tukey's WSD post-hoc test for multiple group means comparison. The **runMI** function is fixed to appropriately handle the models with categorical variables and with scaled chi-square values. The **runMI** function is also fixed to provide the standard errors of standardized solutions for the lavaan 0.5-12 or higher. The **fmi** function is added to calculate fraction missings of means and variances of data with missing values.

### [January 1, 2013] Latest Update: semTools, Version 0.2-12

This version is available in CRAN and KRAN. The **runMI** function is fixed to report the accurate standardized solutions. The **reliability** function report coefficient alpha, coefficient omega using model-implied indicator variances, and coefficient omega using observed indicator variances. The **reliabilityL2** is added to calculate the reliability of a higher-order factor.

## Developers
Everyone is invited to be a developer! [Here](https://github.com/simsem/semTools/wiki/Developers) is the list of current developers.

## Maintainers
[Sunthud Pornprasertmanit](http://people.ku.edu/~s044p855/)

Patrick Miller

[Alexander Schoemann] (https://sites.google.com/site/alexandermschoemann/home)

## Program
The project is still under development. The package can be installed by copying this line into the R program:

    install.packages("semTools")

If you are interested in the source code, please click the code tab. You may install the testing recently developed version from KRAN (KU R Archive Network) by 1) making sure you have the `lavaan` package in your personal library and 2) copying this line into R program:

    install.packages("semTools", repos="http://rweb.quant.ku.edu/kran", type="source")

Some functions require the `OpenMx` package. This package is not available on CRAN. Please follow this [link](http://openmx.psyc.virginia.edu/) to see the download instruction.

Please report any bugs or give me any suggestions by [email](mailto:psunthud@ku.edu).

## Materials

* [The semTools R documentaion](https://github.com/simsem/semTools/raw/master/semTools.Rcheck/semTools-manual.pdf)

## Version History

* [Version History](https://github.com/simsem/semTools/wiki/Version-History)

## Acknowledgement

The development of _semTools_ has been supported by the University of Kansas Center for Research Methods and Data Analysis.