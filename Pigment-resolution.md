# Pigment resolution

When importing a data base, is important to recognize the HPLC method used and the the pigments that are not resolved by the method. This allow proper interpretation of data into the correct pigment or pigment sums in the database. In many cases this is not important for HPLC determinations of unialgal cultures, since overlapping pigments do not co-occur in a taxonomic group. The possible overlap is checked against a pigment distribution table, available on the ancillary (anc) directory. For application of chemical taxonomy, however, the resolution is important since in environmental samples likely many groups are present. A R script will be available in a future version to aggregate the database to the resolution of the most common HPLC methods in phytoplankton pigment research.

The description of the limitations and comparative performance of different HPLC methods was taken from [Wright & Jeffrey (2006)](https://link.springer.com/chapter/10.1007%2F698_2_003). 

The HPLC method of [Wright et al. (1991)](http://doi.org/10.3354/meps077183), recommended in Jeffery et al. (1997) does not separate monovinyl from divinyl forms, therefore those pigments are summed (if co-occuring):
* Chl _a_, DVChl _a_;
* Chl _b_, DVChl _b_;
* Chl _c_<sub>1</sub>, Chl _c_<sub>2</sub>, MgDVP;
* Chl _c_<sub>3</sub>, MVChl _c_<sub>3</sub>;
* But-Fuco, Siph;
* _c_-But-Fuco, _t_-Neo;
* Hex-Fuco, Hex-kFuco, _c_-Neo;

Not much information is available on the resolution of [Garrido & Zapata (1997)](http://link.springer.com/10.1007/BF02466514). It allows separation of Chl _c_ forms but at expense of resolution in the carotenoids.

The HPLC method of [Zapata et al. (2000)](http://doi.org/10.3354/meps195029) separate many forms of Chl _c_, which is particularly important for Haptophytes. The few unresolved pigments are:
* Chl _b_, DVChl _b_;
* Micral, Diadchr;

The method of [van Heukelem and Thomas (2001)](http://linkinghub.elsevier.com/retrieve/pii/S0378434700006034) does not separate the following pigments:
* MgDVP, Chl _c_<sub>2</sub>;
* Chl _c_<sub>1</sub>, Chlide _a_;
* Hex-kFuco, _c_-Neo;
* β,ε-Car, β,β-Car (= Car);
