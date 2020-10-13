# Pigment resolution

When importing a data base, is important to recognize the HPLC method used and the the pigments that are not resolved by the method (co-elution). This allow proper interpretation of data into the correct pigment or pigment sums in the database. In many cases this is not important for HPLC determinations of unialgal cultures, since overlapping pigments do not co-occur in a taxonomic groups (e.g, Fuco and derivatives only present in the red lineage and Neo only present in the green lineage). The possible overlap is checked against a pigment distribution table, available on the ancillary (anc) directory. For application of chemical taxonomy, however, the resolution is important since in environmental samples likely many groups are present. A R script will be available in a future version to aggregate the database to the resolution of the most common HPLC methods in phytoplankton pigment research.

The description of the limitations and comparative performance of different HPLC methods was taken from [Wright & Jeffrey (2006)](https://link.springer.com/chapter/10.1007%2F698_2_003). 

The HPLC method of [Wright et al. (1991)](http://doi.org/10.3354/meps077183), recommended in Jeffery et al. (1997) does not separate monovinyl from divinyl forms, therefore those pigments are summed (if co-occuring):
* Chl _a_, DVChl _a_ (not known to co-occur in the same organism);
* Chl _b_, DVChl _b_ (= TChl _b_, but only co-occur in `CYANO_4`);
* Chl _c_<sub>1</sub>, Chl _c_<sub>2</sub>, MgDVP (= Chl _c_<sub>1,2</sub>, except for `PRASINO_3`);
* Chl _c_<sub>3</sub>, MVChl _c_<sub>3</sub> (only known to co-occur in `HAPTO_6` and possibly Chrysophytes);
* But-Fuco, Siph (not known to co-occur in the same organism);
* _c_-But-Fuco, _t_-Neo (not known to co-occur in the same organism);
* Hex-Fuco, Hex-kFuco, _c_-Neo (the first two not known to co-occur with _c_-Neo in the same organism).

Not much information is available on the resolution of [Garrido & Zapata (1997)](http://link.springer.com/10.1007/BF02466514). It allows separation of Chl _c_ forms but at expense of resolution in the carotenoids.

The HPLC method of [Zapata et al. (2000)](http://doi.org/10.3354/meps195029) separate many forms of Chl _c_, which is particularly important for Haptophytes. The few unresolved pigments are:
* Chl _b_, DVChl _b_ (= TChl _b_, but only co-occur in `CYANO_4`);
* Micral, Diadchr (both pigments only occur in `PRASINO_3`);
* Loro, _c_-Neo (both pigments can occur in some `CHLORO_1`, `CHLORO_2` and `PRASINO_1`).

The method of [van Heukelem and Thomas (2001)](http://linkinghub.elsevier.com/retrieve/pii/S0378434700006034) does not separate the following pigments. Note, however, that Chl _c_<sub>1</sub> and Chlide _a_ can be separated with a dichromatic equation and that MgDVP is present in trace concentrations for most organisms, being abundant only in `PRASINO_3`. The list of co-eluted pigments is:
* MgDVP, Chl _c_<sub>2</sub> (= Chl _c_<sub>2</sub>, except for `PRASINO_3`);
* Chl _c_<sub>1</sub>, Chlide _a_;
* Hex-kFuco, _c_-Neo (not known to co-occur in the same organism);
* Pras, Microl (both pigments only co-occur in `PRASINO_3B`);
* β,ε-Car, β,β-Car (= Car, but many algal groups present only one of the two).
