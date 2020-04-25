This page documents in some detail the import of each source.

# Zapata et al. (2012)

[Zapata et al. (2012)](http://www.int-res.com/abstracts/meps/v465/p33-52/) provide HPLC measurements for 64 species  of dinoflagellates. The authors used a modified HPLC method from [Zapata et al. (2000)](http://www.int-res.com/abstracts/meps/v195/p29-45/), that has good separation in most pigments, in partiuclar in Chl _c_ forms. It has somewhat poorer resolution between Chl _b_ and DVChl _b_, however, DVChl _b_ is not known to occur in Dinoflagellates, and measurements can be attributed to Chl _b_. Data is provided as molar ratios.

Numerical values of Tables 3, 4 and 5 were imported, noting that "Neo" corresponds to _c_-Neo, as per Table 1. Qualitative information on Table 2 on on the pigment distribution table (aux directory) is used to set pigment ratios to zero were appropriate (absence).

[Zapata et al. (2012)](http://www.int-res.com/abstracts/meps/v465/p33-52/) provides one additional pigment group than Jeffrey et al (2011), but mainly based on pigments that are not included in this database. Zapata's groups 2 and 3 were merged as DINO_2 in Jeffrey's, since those correspond to Dinoflagellates containing Chl _c_<sub>3</sub>. The other groups are easy to assign based on the correspondence between their classifications and on the obvious pigment patterns in the dinoflagellate pigment groups.

# Zapata et al. (2004)

[Zapata et al. (2004)](http://www.int-res.com/abstracts/meps/v270/p83-102/) provide HPLC measurements for 37 species  of Haptophytes. The authors used HPLC methods of [Zapata et al. (2000)](http://www.int-res.com/abstracts/meps/v195/p29-45/) and [Garrido & Zapata (1997)](http://link.springer.com/10.1007/BF02466514). Data is provided as molar ratios. The Chl named "Chl _c_<sub>2</sub> _P. gyr_ type" and Chl _c_<sub>2</sub>-MGDG[14/14] were not imported.

# Lauridsen et al. (2011)
[Lauridsen et al. (2011)](http://doi.wiley.com/10.1111/j.1365-2427.2011.02588.x) provide HPLC measurements for 15 species of oligo-mesotrophic freshwater lakes. The HPLC system used is that of [van Heukelem and Thomas (2001)](http://linkinghub.elsevier.com/retrieve/pii/S0378434700006034) and data is provided as mass ratios.

For Clorophytes, the values of Chlide _b_ and Chl _b_ were summed for the Chl _b_ entry in the database and the value of β,β-Car attributed to Caro (= β,ε-Car + β,β-Car) since β,ε-Car and β,β-Car co-elude in the HPLC method used and Chlorophytes present both pigments. The taxa _Stichococcus sp._ was changed to Trebouxiophytes, according to taxonomy in WoRMS.

# Liu et al. (2014)

[Liu et al. (2014)](http://link.springer.com/10.1007/s11802-014-2448-1) provide HPLC measurements of 31 species known to form harmful algal blooms (HABs). The HPLC method used in this study is the one from [Zapata et al. (2000)](http://doi.org/10.3354/meps195029). It is not clear from the methods if the pigment ratios concern mass ratios of molar ratios. The authors state that molar extinction coefficients were used to retrieve pigment (molar?) concentration from absorbance, but use mass concentrations in other parts of the study. Data is inferred to be molar ratios since it matches in magnitude species in common in the study of [Zapata et al. (2012)](http://www.int-res.com/abstracts/meps/v465/p33-52/).

Numerical information from Table 4 is imported, with blanks interpreted as zeros. Absences as per the pigment distribution table (aux directory) as added as zeros.

# Schlüter et al. (2000, 2004, 2006)

[Schlüter et al. (2000)](http://www.int-res.com/abstracts/meps/v192/p49-63/) provide HPLC measurements over 16 species of different taxonomic groups in a thorough cultivation study at different light intensities. The "spectral quality" treatments with blue light or green light were not imported in the current version. [Schlüter et al. (2004)](https://www.int-res.com/abstracts/meps/v275/p69-78/) provide HPLC measurements for 3 species of cyanobacteria. [Schlüter et al. (2006)](http://doi.wiley.com/10.1111/j.1365-2427.2006.01582.x) provide HPLC measurements for 20 species of various groups from freshwater habitats. Measurements in "stationray growth" were added per the corresponding light treatment (medium light). The HPLC method used is that of [Wright et al. (1991)](http://doi.org/10.3354/meps077183) which does not separate mono and divinyl forms. The method description of the first two studies does not make clear if molar or mass ratios are used, but mass ratios are specified in [Schlüter et al. (2006)](http://doi.wiley.com/10.1111/j.1365-2427.2006.01582.x), which compares numerical values directly with the previous studies, from which we infer that all studies provide mass ratios. 

Carotenes were provided as a sum of all carotenes and it is attributed to Car, despite the database definition of Car as only the combination of β,ε-Car and β,β-Car. While the resolution between But-Fuco and Siph is not large, authors provide independent values for those pigments and no adjustment is made. The same is true for the separation between MgDVP and Chl _c_<sub>1,2</sub>. For pigments that are not resolved by the HPLC method used, the combined pigment form was added when part of the pigment set of the database (e.g., there is no pigment combination of Hex-Fuco and Hex-kFuco in the database) and also attributed to individual pigments if it was possible to resolve it from the known pigment distribution (e.g., attribution of Chl _c_<sub>1,2</sub> to Chl _c_<sub>1</sub> or Chl _c_<sub>2</sub> depending on taxonomic and pigment group, when possible). For the pigment groups that contain both Hex-Fuco and Hex-kFuco (e.g., `HAPTO_6`, `HAPTO_7` and `HAPTO_8`), the values provided were attributed to Hex-Fuco.