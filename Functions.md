## List of all current functionality

_Note: The bold words represent the function names in the package_

### Output Handling

* Copy the attributes of the _lavaan_ object into the clipboard, which can be pasted in other programs such as Excel -- **clipboard**
* Save the attributes of the _lavaan_ object into a file -- **saveFile**

### Data Diagnosis

* Univariate skewness and excessive kurtosis -- **skew**, **kurtosis**
* Mardia's multivariate skewness and kurtosis -- **mardiaSkew**, **mardiaKurtosis**

### Model Fit Evaluation

* Calculate more fit indices: Normed Fit Index (NFI), Incremental Fit Index (IFI), Gamma Hat (GFI\*), Adjusted Gamma Hat (AGFI\*), Corrected Akaike Information Criterion (AICc), Expected Value of Cross-Validation Index (ECVI), Stochastic Information Criterion (SIC), Corrected Bayesian Information Criterion (BIC\*), Hannan-Quinn Information Criterion (HQC), and the RMSEA of the null model -- **moreFitIndices**, **nullRMSEA**
* Model evaluation method provided by Satorra, Saris, & van der Weld (2009) that uses modification indices and the power of modification indices -- **miPowerFit**

### Measurement Invariance

* Multiple-group Measurement Invariance Test -- **measurementInvariance**
* Longitudinal Measurement Invariance Test. This function currently can test only one factor in different timepoints -- **longInvariance**

### Power Analysis

* Find the power of rejecting bad models or retaining good models using RMSEA given sample size (MacCallum, Browne, & Suguwara, 1996) -- **findRMSEApower**
* Plot the power of rejecting bad models or retaining good models using RMSEA given a range of sample size -- **plotRMSEApower**
* Visualize the sampling distribution of RMSEA -- **plotRMSEAdist**
* Find the minimum sample size given the desired power using RMSEA -- **findRMSEAsamplesize**

### Missing Data Analysis

* Multiple imputation in structural equation modeling. The current function will multiply impute missing values in the data (or users can feed the imputed data directly), run lavaan on each imputed dataset, and combine the results -- **runMI**
* Automatically handle auxiliary variables in full information maximum likelihood -- **auxiliary**

### Latent Interaction

* Creating indicator products without centering, with mean centering (Marsh, Wen, & Hau, 2004), with double mean centering (Lin et al., 2010), or with residual centering (Little, Bovaird, & Widaman, 2006) by all possible combinations or match-paired methods (Marsh et al., 2004) -- **indProd** and **orthogonalize**
* Probing two-way latent interaction with mean or double-mean centering -- **probe2WayMC**
* Probing three-way latent interaction with mean or double-mean centering -- **probe3WayMC**
* Probing two-way latent interaction with residual centering -- **probe2WayRC**
* Probing three-way latent interaction with residual centering -- **probe3WayRC**
* Plot the simple intercepts and slopes of latent interaction -- **plotProbe**

### Miscellaneous

* Reliability of latent variables by coefficient alpha, coefficient omega using model-implied total variance, and coefficient omega using observed total variance (Raykov, 2001) -- **reliability**, **reliabiltyL2** (for higher-order factor)
* Mediation analysis using the Monte Carlo method (Selig & Preacher, 2012) -- **monteCarloMed**
* Parcel allocation variability investigation (Sterba, 2011; Sterba & MacCallum, 2010) -- **parcelAllocation**
* Randomly split samples into two different halves -- **splitSample**

## Future improvement in a shortlist

* Checking whether a specified model is identified
* Quantifying Parsimony
* Power analysis on nested model comparison
* Invariance testing for categorical indicators
