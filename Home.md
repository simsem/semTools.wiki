# semTools: Useful tools for structural equation modeling

The goal of this package is to collect useful functions for structural equation modeling in a single, easily accessible place. Everyone is invited to send functions to us and we will maintain the functions for you. Currently, this package has functions for computing additional fit indices (e.g., AGFI or AIC\*), automating multiple imputation in conjunction with lavaan, model evaluation by the modification indices and their power approach, and orthogonalization. We plan to add more functions later, such as

* Multivariate normality test
* Checking whether a specified model is identified
* Latent interaction and probing interaction
* Quantifying Parsimony

## Announcement

### [June 05, 2012] Latest Update: semTools, Version 0.1-4

This version is available on KRAN only. Add the **monteCarloMed** function to takes an expression for an indirect effect, the parameters and standard errors associated with the expression and returns a confidence interval based on a Monte Carlo test of mediation (MacKinnon, Lockwood, & Williams, 2004).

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

`install.packages("semTools")`

If you are interested in the source code, please click the code tab. You may install the testing recently developed version by copying this line into R program:

`install.packages("semTools", repos="http://rweb.quant.ku.edu/kran")`

Please report any bugs or give me any suggestions by [email](mailto:psunthud@ku.edu).

## Materials

* [The semTools R documentaion](https://github.com/simsem/semTools/raw/master/semTools.Rcheck/semTools-manual.pdf)

## Version History

* [Version History](https://github.com/simsem/semTools/wiki/Version-History)

## Acknowledgement

The development of _semTools_ has been supported by the University of Kansas Center for Research Methods and Data Analysis.