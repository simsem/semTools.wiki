# semTools: Useful tools for structural equation modeling

The goal of this package is to collect useful functions for structural equation modeling in a single, easily accessible place. Everyone is invited to send functions to us and we will maintain the functions for you. Click [here](https://github.com/simsem/semTools/wiki/Functions) for the list of all current functionality of this package and the near future development.

## Announcement

### [December 31, 2012] Latest Update: semTools, Version 0.2-11

This version is available in CRAN and KRAN. The **runMI** function is fixed to report the accurate standardized solutions. The **reliability** function report coefficient alpha, coefficient omega using model-implied indicator variances, and coefficient omega using observed indicator variances. The **reliabilityL2** is added to calculate the reliability of a higher-order factor.

### [November 14, 2012] Latest Update: semTools, Version 0.2-9

This version is available in KRAN only. The **nullRMSEA** function is added to calculate the RMSEA of the null (baseline) model. This value will be useful for any people who use David Kenny's [guideline](http://davidakenny.net/cm/fit.htm). The null RMSEA value is also provided in the **moreFitIndices** function. Furthermore, the **reliability** function is created to compute the point estimate of coefficient omega using Raykov's (2001) formula.

### [October 15, 2012] Latest Update: semTools, Version 0.2-7

This version is available in both CRAN and KRAN. This package is only the maintenance package. The names of contributors are listed in the package description and some documentations are edited.

## Developers
Everyone is invited to be a developer! [Here](https://github.com/simsem/semTools/wiki/Developers) is the list of current developers.

## Maintainers
[Sunthud Pornprasertmanit](http://people.ku.edu/~s044p855/)

Patrick Miller

[Alexander Schoemann] (https://sites.google.com/site/alexandermschoemann/home)

Terry Jorgensen

Scott Drotar

## Program
The project is still under development. The package can be installed by copying this line into the R program:

    install.packages("semTools")

If you are interested in the source code, please click the code tab. You may install the testing recently developed version from KRAN (KU R Archive Network) by copying this line into R program:

    install.packages("semTools", repos="http://rweb.quant.ku.edu/kran")

Please report any bugs or give me any suggestions by [email](mailto:psunthud@ku.edu).

## Materials

* [The semTools R documentaion](https://github.com/simsem/semTools/raw/master/semTools.Rcheck/semTools-manual.pdf)

## Version History

* [Version History](https://github.com/simsem/semTools/wiki/Version-History)

## Acknowledgement

The development of _semTools_ has been supported by the University of Kansas Center for Research Methods and Data Analysis.