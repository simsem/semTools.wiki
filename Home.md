# semTools: Useful tools for structural equation modeling

The goal of this package is to collect useful functions for structural equation modeling in a single, easily accessible place. Everyone is invited to send functions to us and we will maintain the functions for you. Click [here](https://github.com/simsem/semTools/wiki/Functions) for the list of all current functionality of this package and the near future development.

## Announcement

### [July 6, 2012] Latest Update: semTools, Version 0.2-0

This version is available in both CRAN and KRAN. The Mardia's multivariate skewness and kurtosis are available by the **mardiaSkew** and **mardiaKurtosis** functions. The power analysis using RMSEA is more comprehensive. The **plotRMSEAdist** is added to visualize the sampling distribution of RMSEA. The **findRMSEApower** is used to find a statistical power from the RMSEA sampling distribution given a sample size. The **findRMSEAsamplesize** is used to find the minimum sample size for a desired power in rejecting bad models or retaining good models using RMSEA. We also add the **indProd** function to create the two- or three-way products of indicators without centering, with mean centering, with double-mean centering, or with residual centering by either all possible combination or match-paired method. The **probe2WayMC**, **probe2WayRC**, **probe3WayMC**, and **probe3WayRC** are also added for probing two- or three-way latent interaction by mean or residual centering approach. The probing result can be plotted by the **plotProbe** function.

### [June 29, 2012] Latest Update: semTools, Version 0.1-5

This version is available on KRAN only. The **longInvariance** function is added to automatically test the measurement invariance sequence in longitudinal context, as well as similar context (e.g., dyadic data). The **splitSample** function is also added to randomly split a sample into two halves. Finally, the **runMI** function can combine multiple group results.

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