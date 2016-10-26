## List of all current functionality

_Note: The bold words represent the function names in the package_

### Script Translator

* Translate LISREL syntax to lavaan parameter table with an option to analyze data directly -- **lisrel2lavaan**

### Output Handling

* Copy the attributes of the _lavaan_ object into the clipboard, which can be pasted in other programs such as Excel -- **clipboard**
* Save the attributes of the _lavaan_ object into a file -- **saveFile**
* Compare fit measures across multiple nested or nonnested lavaan outputs -- **compareFit**

### Data Diagnosis

* Univariate skewness and excessive kurtosis -- **skew**, **kurtosis**
* Mardia's multivariate skewness and kurtosis -- **mardiaSkew**, **mardiaKurtosis**

### Model Fit Evaluation

* Calculate fit measures for an Mx model result -- **fitMeasuresMx**
* Calculate a null model given a data set using OpenMx -- **nullMx**
* Calculate a saturate model given a data set using OpenMx -- **saturateMx**
* Calculate more fit indices: Gamma Hat (GFI\*), Adjusted Gamma Hat (AGFI\*), Corrected Akaike Information Criterion (AICc), Stochastic Information Criterion (SIC), Corrected Bayesian Information Criterion (BIC\*), Hannan-Quinn Information Criterion (HQC), and the RMSEA of the null model -- **moreFitIndices**, **nullRMSEA**
* Model evaluation method provided by Satorra, Saris, & van der Weld (2009) that uses modification indices and the power of modification indices -- **miPowerFit**
* Test each constraint that defines the differences between nested models -- **singleParamTest**

### Measurement Invariance

* Multiple-group measurement invariance Test -- **measurementInvariance**, **measurementInvarianceCat** (for categorical indicators)
* Partial invariance test across multiple groups -- **partialInvariance**, **partialInvarianceCat** (for categorical indicators)
* Longitudinal Measurement Invariance Test. This function currently can test only one factor in different timepoints -- **longInvariance**
* Find the null hypothesis distribution of fit indices in measurement invariance across groups using the permutation method -- **permuteMeasEq**

### Power Analysis

* Find the power of rejecting bad models or retaining good models using RMSEA given sample size (MacCallum, Browne, & Suguwara, 1996) -- **findRMSEApower**
* Plot the power of rejecting bad models or retaining good models using RMSEA given a range of sample size -- **plotRMSEApower**
* Visualize the sampling distribution of RMSEA -- **plotRMSEAdist**
* Find the minimum sample size given the desired power using RMSEA -- **findRMSEAsamplesize**
* Power analysis for each parameter using Satorra and Bentler's (1985) method -- **SSpower**

### Power Analysis for Nested Model Comparison

* Find the power of rejecting a pair of different models or retaining a pair of models similar models using a pair of RMSEA values given sample size (MacCallum, Browne, & Cai, 2006) -- **findRMSEApowernested**
* Plot the power of rejecting a pair of different models or retaining a pair of models similar models using a pair of RMSEA values given a range of sample size -- **plotRMSEApowernested**
* Find the minimum sample size given the desired power using a pair of RMSEA -- **findRMSEAsamplesizenested**

### Missing Data Analysis

* Multiple imputation in structural equation modeling. The current function will multiply impute missing values in the data (or users can feed the imputed data directly), run lavaan on each imputed dataset, and combine the results -- **runMI**
* Two-stage maximum likelihood in SEM. The current function will implement 2-stage ML (optionally using auxiliary variables) using lavaan to fit the model(s) in each step -- **twostage**
* Find fractions of missing for means and variances from a data set -- **fmi**
* Automatically handle auxiliary variables in full information maximum likelihood -- **auxiliary**
* Bollen-Stine bootstrap with the existence of missing observations -- **bsBootMiss**
* Principal component method to reduce the number of auxiliary variables -- **quark**

### Latent Interaction

* Creating indicator products without centering, with mean centering (Marsh, Wen, & Hau, 2004), with double mean centering (Lin et al., 2010), or with residual centering (Little, Bovaird, & Widaman, 2006) by all possible combinations or match-paired methods (Marsh et al., 2004) -- **indProd** and **orthogonalize**
* Probing two-way latent interaction with mean or double-mean centering -- **probe2WayMC**
* Probing three-way latent interaction with mean or double-mean centering -- **probe3WayMC**
* Probing two-way latent interaction with residual centering -- **probe2WayRC**
* Probing three-way latent interaction with residual centering -- **probe3WayRC**
* Plot the simple intercepts and slopes of latent interaction -- **plotProbe**

### Exploratory Factor Analysis (EFA)

* Fitting an unrotated EFA model -- **efaUnrotate**
* Orthogonal or oblique rotating the standardized loadings obtained from the unrotated solution -- **orthRotate**, **oblqRotate**, and **funRotate** 

### Reliability of a Composite Score

* Reliability of unweighted summed score for each latent variable using coefficient alpha, coefficient omega (Raykov, 2001), hierarchical omega (McDonald, 1999), averaged total variance extracted. Items could be continuous or categorical (Green & Yang, 2009) -- **reliability**, **reliabiltyL2** (for higher-order factor)
* Maximal reliability, which is the reliability of weighted summed scores such that the weights provide the maximum value of reliability (Li, 1997) -- **maximalRelia**

### Parcelling

* Parcel allocation variability investigation (Sterba, 2011; Sterba & MacCallum, 2010; Sterba & Rights, 2016) -- **parcelAllocation**, **PAVranking**, **poolMAlloc**

### Miscellaneous

* Use parameter estimates from a lavaan output as starting values of another analysis model -- **imposeStart**
* Multivariate Wald statistics for one or more linear combinations of model parameters -- **wald**
* Standardize an OpenMx result given the RAM objective is used -- **standardizeMx**
* Mediation analysis using the Monte Carlo method (Selig & Preacher, 2012) -- **monteCarloMed**
* Randomly split samples into two different halves -- **splitSample**
* Find model-implied means and covariances among factors -- **impliedFactorStat**
* Estimate standardized factor loadings given a coefficient alpha when factor loadings are equally constrained (tau-equivalence) -- **loadingFromAlpha**
* Calculate Tukey's WSD post-hoc test for multiple group means comparison -- **tukeySEM**
* Generate data based on the Kaiser-Dickman (1962) algorithm -- **kd**
* Convenience function to generate nonnormal data using Vale and Maurelli (1983) method -- **mvrnonnorm**
* Test whether models are equivalent or nested -- **net**
* Correct standard errors in the presence of spatial autocorrelation using Moran's I -- **spatialCorrect**
* Investigate the discriminant validity using Heterotrait-Monotrait Ratio -- **htmt**
