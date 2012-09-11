# semTools: Useful tools for structural equation modeling

The goal of this package is to collect useful functions for structural equation modeling in a single, easily accessible place. Everyone is invited to send functions to us and we will maintain the functions for you. Click [here](https://github.com/simsem/semTools/wiki/Functions) for the list of all current functionality of this package and the near future development.

## Announcement

### [July 15, 2012] Latest Update: semTools, Version 0.2-6

This version is available in both CRAN and KRAN. The **auxiliary** function is created to automatically handle auxiliary variables. All fit indices are handled correctly when the auxiliary variable is added. The output is still a lavaan object (technically, it is a child class of the lavaan object). All commands can still be used in the provided output. The **runMI** function is also rewritten to provide the Meng & Rubin (1992) and Mplus styles for pooling the chi-square values across imputations. The Mplus one is used as default. The **cfa.mi**, **growth.mi**, **sem.mi**, and **lavaan.mi** are also wrote to an easy use of the **runMI** function. The output is provided in the lavaan object as well. We renamed the **copy** function to **clipboard** function. We wrote the **clipboard** function for an appropriate use in Mac and Linux. However, from testing, the **clipboard** function in Mac is unstable. Also, the xclip application is needed for Linux, which is unstable too. Alternatively, we wrote the **saveFile** function to save the lavaan output to a file. Finally, the **moreFitIndices** function currently provides the scaled fit-indices if the scaled chi-squared value is request in running lavaan (e.g., estimator = "mlr").

### [July 15, 2012] Latest Update: semTools, Version 0.2-2

This version is available in KRAN only. As the new function, the **copy** function is created to copy the attributes of the lavaan output into a clipboard, which can be pasted into other programs such as Excel for any further editing. The attributes include parameter estimates, standard errors, fit indices, the result from the _summary_ method, and many other attributes. By not many further adjustments, the copied result should be similar to published articles. Please refer to the documentation of the **copy** function for further details. In addition, the parameter estimates of the indirect effect is also added in the output of the **monteCarloMed** function. 

### [July 11, 2012] Latest Update: semTools, Version 0.2-1

This version is available in KRAN only. The _AGFI\*_ formula in the **moreFitIndices** function is adjusted for the multiple-group SEM (Dudgeon, 2004). The **plotRMSEAdist**, **findRMSEApower**, **findRMSEAsamplesize**, and **plotRMSEApower** are also adjusted for the multiple-group context based on the Dudgeon's (2004) guideline by adjusting the RMSEA formula provided by Steiger (1998). 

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