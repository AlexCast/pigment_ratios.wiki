This page documents in some detail the import of each source.

# Zapata et al. (2012)

[Zapata et al. (2012)](http://www.int-res.com/abstracts/meps/v465/p33-52/) provide HPLC measurements for 64 species  of dinoflagellates. The authors used a modified HPLC method from [Zapata et al. (2000)](http://www.int-res.com/abstracts/meps/v195/p29-45/), that has good separation in most pigments, in partiuclar in Chl _c_ forms. It has somewhat poorer resolution between Chl _b_ and DVChl _b_, however, DVChl _b_ is not known to occur in Dinoflagellates, and measurements can be attributed to Chl _b_. Data is provided as molar ratios.

Numerical values of Tables 3, 4 and 5 were imported, noting that "Neo" corresponds to _c_-Neo, as per Table 1. Qualitative information on Table 2 is used to set pigment ratios to zero were indicated. Pigments listed as present or sometimes present but not quantified and all other pigments not specifically mentioned (other than some obvious ones, like DVChl _a_, DVChl _b_) are set to zero. For example, MgDVP is present in trace amounts, but is only described quantitatively for a few taxa and all other are set to `NA` (of no consequence since MgDVP is wide spread and has little classification power). It is assumed that MVChl _c_<sub>3</sub> is not present, since the method is able to resolve this pigment, which is nevertheless restricted to some Haptophytes.

[Zapata et al. (2012)](http://www.int-res.com/abstracts/meps/v465/p33-52/) provides one additional pigment group than Jeffrey et al (2011), but mainly based on pigments that are not included in this database. Zapata's groups 2 and 3 were merged as DINO_2 in Jeffrey's, since those correspond to Dinoflagellates containing Chl _c_<sub>3</sub>. The other groups are easy to assign based on the correspondence between their classifications and on the obvious pigment patterns in the dinoflagellate pigment groups.

# Liu et al. (2014)

It is not clear from the methods if the pigment ratios concern mass ratios of molar ratios. [Liu et al. (2014)](http://link.springer.com/10.1007/s11802-014-2448-1) state that molar extinction coefficients were used to retrieve pigment (molar?) concentration from absorbance, but use mass concentrations in other parts of the study. It is assumed that the pigment ratios are molar ratios. The HPLC method used in this study is the one from [Zapata et al. (2000)](http://doi.org/10.3354/meps195029).

For some species with simple chromatograms, addition absence information was retrieved visually. Chl _b_ was set to zero in diatoms and dinoflagellates, the last with Perid and therefore `DINO_1`.

# Schlüter et al. (2000, 2006)

The method description of [Schlüter et al. (2000)](http://www.int-res.com/abstracts/meps/v192/p49-63/) does not make clear if molar or mass ratios are used, but mass ratios are specified in [Schlüter et al. (2006)](http://doi.wiley.com/10.1111/j.1365-2427.2006.01582.x),  which compares numerical values directly with the previous study, from which we infer that both studies provide mass ratios. Those are converted to molar ratios with molar mass information on the data sheets of [Jeffrey et al. (1997)](https://unesdoc.unesco.org/ark:/48223/pf0000105485) and [Egeland et al. (2011)](https://www.cambridge.org/be/academic/subjects/earth-and-environmental-science/oceanography-and-marine-science/phytoplankton-pigments-characterization-chemotaxonomy-and-applications-oceanography?format=HB&utm_source=shortlink&utm_medium=shortlink&utm_campaign=phytoplankton). The HPLC method used is that of [Wright et al. (1991)](http://doi.org/10.3354/meps077183) which does not separate mono and divinyl forms. Additionally, authors provide all carotenes combined in a single parameter, which is here assigned to Caro (β,ε-Car + β,β-Car).
