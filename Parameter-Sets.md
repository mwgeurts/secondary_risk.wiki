Model parameter presets can be stored as Comma Separated Values (.csv) files in the parameters folder (or other folder specified in the [[Configuration Options]]). The format of this file is described below. A given parameter file may contain parameters for multiple models at once; only the applicable parameters will be used when the parameter set is displayed. The order of the columns in the parameter file can also vary.

For an example of the format of this file, see the default parameter set file [Default_Parameters_(EAR).csv](https://github.com/mwgeurts/secondary_risk/blob/master/parameters/Default_Parameters_(EAR).csv).

## Contents

* [Header Row](#header-row)
* [Exposed Age](#exposed-age)
* [Gender Ratio](#gender-ratio)
* [UNSCEAR LQ](#unscear-lq)
* [Other File Formats](#other-file-formats)

## Header Row

The first line of the parameter file must contain the variable names for each column. It is required that one column be named `Site` and populated with strings containing different body sites/organs for which risk will be computed.

## Exposed Age

To apply the exposed/attained age model, the parameter set file must contain columns named `GammaE` and `GammaA`, with values for each site. See [[Exposed Age]] for a description of the these variables. The [Default Parameters](https://github.com/mwgeurts/secondary_risk/blob/master/parameters/Default_Parameters_(EAR).csv) values for `GammaE` and `GammaA` are taken from Table A.4.7 of ICRP 103 [[(ICRP, 2007)|References]], columns 4 and 5, respectively. Where multiple values are listed in Table A.4.7 for different age groups, the largest is used. The units of `GammaE` are per decade, while values for `GammaA` are unit less.

## Gender Ratio

To apply gender-specific model parameters, the parameter set file can include a `GenderRatio` column. If present, the stored parameters correspond to the Male values, while the ratio scales the risk variable `Alpha1` if the gender is set to Female. If a given site applies only to Females (such as ovaries), enter the Female values in the file and specify `Inf` as the `GenderRatio`. Alternatively, if a site applies only to males, enter `0` for `GenderRatio`. The [Default Parameters](https://github.com/mwgeurts/secondary_risk/blob/master/parameters/Default_Parameters_(EAR).csv) values for `GenderRatio` are taken from Table A.4.7 of ICRP 103 [[(ICRP, 2007)|References]], column 6. Note, these values are unit less.

## UNSCEAR LQ

The following variables must be specified when using the UNSCEAR LQ model: `Alpha1`, `Beta1`, `Alpha2`, `Beta2`. See the [[UNSCEAR LQ]] model page for more information. The [Default Parameters](https://github.com/mwgeurts/secondary_risk/blob/master/parameters/Default_Parameters_(EAR).csv) values for `Alpha1` are taken from Table A.4.7 of ICRP 103 [[(ICRP, 2007)|References]], column 3 Male values (except for Breast and Ovary). Values for `Beta1` are 0, as insufficient data exists to model this parameter at this time. Units of `Alpha1` are risk per person per year-Gray, while `Beta1` are per year-Gray<sup>2</sup>. Units for `Alpha2` and `Beta2` are per Gray and per Gray<sup>2</sup>, respectively. The generic estimates of 0.25 Gray<sup>-1</sup> and 0.025 Gray<sup>-2</sup> for `Alpha2` and `Beta2` are adopted from Lindsay and colleagues [[(Lindsay 2001)|References]].

## Other File Formats

This tool uses the MATLAB [readtable()](https://www.mathworks.com/help/matlab/ref/readtable.html) function with Column headings to load the parameter set files. As such, the parameter set files can be in any format supported by this function, including .txt, .dat, or .csv text files or .xls, .xlsb, .xlsm, .xlsx, .xltm, .xltx, or .ods spreadsheet files.