The UNSCEAR LQ model is a Linear-Quadratic (LQ) competition model referenced by the United Nations Scientific Committee on the Effects of Atomic Radiation (UNSCEAR), modified for the effects of fractionation by Alexandru Daşu and colleagues [[(Daşu 2005a, 2005b, 2017)|References]]. The risk is computed according to the following equation, where `Alpha1` and `Beta1` are Linear-Quadratic parameters associated with the risk of cancer induction, while `Alpha2` and `Beta2` represent the competing effects of cell survival. `n` is the number of fractions.

`Risk = (Alpha1 * Dose + Beta1 * Dose^2 / n) * exp(-Alpha2 * Dose - Beta2 * Dose^2 / n)`

The value of `Dose` may be considered uniform across a given anatomical site, such as in the case of [[Head Leakage]], or it may be heterogenous as described by a structure-delineated region of the DICOM RT dose volume. In the latter case, the risk is weighted by weighting the risk from each voxel [[(Daşu 2005a, Schneider 2005)|References]], according to the following equation where `D_i` and `w_i` are the dose and volume for voxel `i`, respectively, summed across `i`:

`Risk = sum(w_i * Risk(D_i))/sum(w_i)`