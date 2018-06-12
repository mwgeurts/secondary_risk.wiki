Risk dependence on exposed age can be optionally modeled by selecting the "Consider Age" checkbox. When enabled, the risk for each anatomic site is scaled for changes in the progression phase of carcinogenic risk according to the following equation [[(Daşu 2017)|References]], where `GammaE` and `GammaA` are model parameters. `AgeX` is the age of exposure, and `AgeA` is the attained or follow up date, both in years. Note, this equation differs slightly from Equation 10 in [[(Daşu 2017)|References]] because `GammaE` is defined here as the percent change in risk per decade increase, as it is defined in ICRP 103 [[(ICRP, 2007)|References]].

`mu = exp(GammaE * (AgeE - 30)/10 + GammaA * ln(AgeA / 70))`

Essentially, this equation assumes that the other risk parameters assume an individual exposed at age 30 and followed up at age 70. This is precisely what is assumed in risk parameters published in ICRP 103 [[(ICRP, 2007)|References]], for example.
