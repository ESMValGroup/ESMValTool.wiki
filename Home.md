# Welcome to the ESMValTool wiki!

## What is the ESMValTool?

The Earth System Model Evaluation Tool ([ESMValTool](http://www.esmvaltool.org/), Eyring et al., 2016a) is a community diagnostics and performance metrics tool for the evaluation of Earth System Models (ESMs) that allows for routine comparison of single or multiple models, either against predecessor versions or against observations. The priority of the effort has initially been to target specific scientific themes focusing on selected Essential Climate Variables, a range of known systematic biases common to ESMs, such as coupled tropical climate variability, monsoons, Southern Ocean processes, continental dry biases and soil hydrology-climate interactions, as well as atmospheric CO2 budgets, tropospheric and stratospheric ozone, and tropospheric aerosols. The collection of standard namelists for example allows to reproduce the figures from the climate model evaluation chapter of IPCC AR5 (Chapter 9, Flato et al. (2013)) and parts of the projection chapter (Chapter 12, Collins et al., 2013). It also includes other well-established model evaluation packages such as the NCAR Climate Variability Diagnostics Package (CVDP, Phillips et al. (2014)). The tool is being developed in such a way that additional analyses can easily be added and is rapidly expanding. A set of standard namelists for each scientific topic reproduces specific sets of diagnostics or performance metrics that have demonstrated their importance in ESM evaluation in the peer-reviewed literature. The ESMValTool is a community effort open to both users and developers encouraging open exchange of diagnostic source code and evaluation results from the CMIP ensemble. This will facilitate and improve ESM evaluation beyond the state-of-the-art and aims at supporting such activities within the Coupled Model Intercomparison Project (CMIP) and at individual modeling centers. Ultimately, we envisage running the ESMValTool alongside the Earth System Grid Federation (ESGF) as part of a more routine evaluation of CMIP model simulations while utilizing observations available in standard formats (obs4MIPs) or provided by the user. 

## ESMValTool User's and Developer's Guide

An updated version of the ESMValTool User’s and Developer’s Guide now fully based on SPHINX is available on Read The Docs at http://esmvaltool.readthedocs.io/en/latest/. In particular the “Developer’s Guide” and “Annex B” (development environment) have been completely reworked and now include, for instance, new sections on provenance and working with GitHub. General do-s and don’t-s are described under “Annex B 1.4”. “Annex C” includes an overview of the namelists so far included which will be automatically updated once new reStructuredText format files for new namelists will be added (see 2.1 of Developer’s Guide).

In order to ensure provenance of the ESMValTool results a set of tags is added to all namelists and diagnostics. These tags are written as meta data to all figures produced by the ESMValTool and can be used for reporting and visualization (see Section 2.3 of the ESMValTool User’s and Developer’s Guide). There are two kinds of tags: tags included in the namelist (“namelist tags”) and tags in the individual diagnostics (“diagnostic tags”). Namelist tags include global tags such as “main reference” and “project” as well as diagnostic specific tags for each individual diagnostic block such as “theme” and “realm”. Diagnostic tags include “domain”, “plot type” and “statistics”. We have added these tags for most of the namelists included in the official release ESMValTool version, but for newly developed diagnostics and namelists this is now part of the coding guidelines.

## Join the ESMValTool Development Team
We encourage experts to provide additional diagnostic codes that would enhance the ESMValTool capability for CMIP. If you are interested to join the ESMValTool Development Team, please contact the core development team (see below).

## Main Features

* Facilitates the complex evaluation of ESMs and their simulations submitted to international Model Intercomparison Projects (e.g., CMIP).
* Standardized model evaluation can be performed against observations, against other models or to compare different versions of the same model.
* Wide scope: includes many diagnostics and performance metrics covering different aspects of the Earth System (dynamics, radiation, clouds, carbon cycle, chemistry, aerosol, sea-ice, etc.) and their interactions.
* Well-established analysis: standard namelists reproduce specific sets of diagnostics or performance metrics that have demonstrated their importance in ESM evaluation in the peer-reviewed literature.
* Broad documentation: user guide ([see ESMVal GitHub repository](https://github.com/ESMValGroup)); SPHINX; a log-file is written containing all the information of a specific call of the main script: creation date of running the script, version number, analyzed data (models and observations), applied diagnostics and variables, and corresponding references. This helps to increase the traceability and reproducibility of the results.
* High flexibility: new diagnostics and more observational data can be easily added.
* Multi-language support: Python, NCL, R... other open-source languages are possible.
* CF/CMOR compliant: data from many different projects can be handled (CMIP, obs4mips, ana4mips, CCMI, CCMVal, AEROCOM, etc.). Routines are provided to CMOR-ize non-compliant data.
* Integration in modeling workflows: for EMAC, NOAA-GFDL and NEMO, can be easily extended

## ESMValTool contribution to CMIP6

We argue that the CMIP community has reached a critical juncture at which many baseline aspects of model evaluation need to be performed much more efficiently to enable a systematic and rapid performance assessment of the large number of models participating in CMIP, and we announce our intention to implement such an evaluation system for CMIP6 (Eyring et al., 2016c). The ESMValTool will be used to produce a broad characterization of CMIP DECK and historical simulations as soon as new CMIP6 model experiments are published to the ESGF.  

Within the German CMIP6 project, an ESMValTool result website has been created (see http://cmip-esmvaltool.dkrz.de/) This website currently shows results produced with the ESMValTool for CMIP5 simulations. This website will be updated with CMIP6 results as soon as the model output is submitted to the ESGF. The result browser includes a search function that allows you to sort the results by (a) ESMValTool namelist, (b) Projects, (c) CMIP6 Realms, (d) Themes, (e) Domain, (f) Plot Type, (g) Statistics, (h) References, (i) Variables, (j) Models, and (k) Results. Each figure includes a figure caption that is displayed alongside with the figure, and also includes metadata that are displayed when you click on the figure. These metadata include the ESMValTool configuration used to calculate and plot the figure, Program's output, Notes, and Results. This is possible via the newly introduced tags that are mentioned above. It would be great if you could check this for the namelists you have developed and let us know in case you spot anything that is wrong.

The CMIP6 evaluation results produced with the ESMValTool are made publically available on this website. Initially this website shows CMIP5 results that are already published. Newly produced results for CMIP6 will initially be water-marked and will only be made available without water-mark once quality control has happened and possible papers have been written. This strategy has been supported, encouraged, and approved by the WCRP Working Group of Coupled Modelling (WGCM). Therefore, all CMIP6 results presented on this website are strictly confidential as long as they are water-marked and should not be used in publications. We encourage all CMIP6 modelling groups to quality control the results for their models. Please follow the CMIP6 Terms of Use. 

We emphasize that this newly established routine evaluation of the ESMs cannot and is not meant to replace the cutting-edge and in-depth explorative analysis and research that makes use of CMIP output which will remain essential to close gaps in our scientific understanding. Rather we suggest to make the well-established parts of ESM evaluation that have demonstrated their value in the peer-reviewed literature more routine.

## ESMValTool Development Team

**ESMValTool Core Development Team**

1. Deutsches Zentrum für Luft- und Raumfahrt (DLR), Institut für Physik der Atmosphäre, Germany (PI)
2. Alfred-Wegener-Institute Bremerhaven (AWI), Germany (overseeing EU Horizon 2020 APPLICATE and TRR181 ESMValTool work)
3. Barcelona Computing Center (BSC), Spain (overseeing EU Horizon 2020 PRIMAVERA ESMValTool work)
4. Ludwig Maximilian University of Munich, Germany (overseeing EU Horizon 2020 CRESCENDO ESMValTool work)
5. Netherlands e-Science Center (NLeSC) (overseeing C3S-MAGIC technical ESMValTool work)
6. University of Reading, United Kingdom (overseeing C3S-MAGIC technical ESMValTool work)
7. Plymouth Marine Laboratory, Plymouth, UK (overseeing ocean diagnostics)

**ESMValTool Development Team**

7. British Atmospheric Data Centre (BADC), UK
8. Colorado State University, USA
9. Deutsches Klimarechenzentrum (DKRZ), Germany
10. Agenzia nazionale per le nuove tecnologie, l’energia e lo sviluppo economico sostenibile (ENEA), Italy
11. ETH Zurich, Switzerland
12. Finnish Meteorological Institute (FMI), Finland
13. GERICS Climate Service Center, Hamburg, Germany
14. Geophysical Fluid Dynamics Laboratory (GFLD) NOAA, USA
15. Instituto Nacional de Pesquisas Espaciais (INPE), Brazil 
16. Institute of Atmospheric Sciences and Climate – Consiglio Nazionale delle Ricerche (ISAC-CNR), Italy
17. IPSL, France
18. Max-Planck-Institute (MPI) for Meteorology, Hamburg, Germany  
19. MPI for Biogeochemistry, Jena, Germany  
20. Met Office Hadley Centre, UK
21. Meteo France, France
22. MetNorway, Norway 
23. New Mexico Tech, USA
24. Nansen Environmental and Remote Sensing Center, Norway
25. National Center for Atmospheric Research (NCAR), USA
26. Royal Netherlands Meteorological Institute (KNMI), The Netherlands
27. Swedish Meteorological and Hydrological Institute (SMHI), Norrköping, Sweden
28. Tyndall Centre, UK
29. University of Arizona, USA
30. University of East Anglia (UEA), UK
31. University of Exeter, Exeter, UK
32. University of Hamburg, Germany
33. University of Leeds, UK
34. University of Reading, UK
35. Wageningen University, The Netherlands

## Projects funding the ESMValTool Development
1. Federal Ministry of Education and Research (BMBF) CMIP6-DICAD project
2. Copernicus Climate Change Service (C3S) "Metrics and Access to Global Indices for Climate Projections (C3S-MAGIC)" projects 
3. Deutsche Forschungsgemeinschaft "TRR181 – Energy transfers in Atmosphere and Ocean" project
4. DLR "Earth System Model Evaluation (ESMVal)" project until 2015
5. DLR "Klimarelevanz von atmosphärischen Spurengasen, Aerosolen und Wolken: Auf dem Weg zu EarthCARE und MERLIN (KliSAW)" project
6. ESA Climate Change Initiative Climate Model User Group (ESA CCI CMUG)
7. EU Horizon 2020 project "Advanced Prediction in Polar regions and beyond: Modelling, observing system design and LInkages associated with a Changing Arctic climate (APPLICATE)"
8. EU Horizon 2020 project "Coordinated Research in Earth Systems and Climate: Experiments, kNowledge, Dissemination and Outreach (CRESCENDO)"
9. EU FP7 project "Earth system Model Bias Reduction and assessing Abrupt Climate change (EMBRACE)" until 2016
10. EU Horizon 2020 "PRocess-based climate sIMulation: AdVances in high-resolution modelling and European climate Risk Assessment (PRIMAVERA)"
11. Helmholtz Society project "Advanced Earth System Model Evaluation for CMIP (EVal4CMIP)"
12. National Environmental Research Council (NERC) National Capability Science Multi-Centre (NCSMC) funding for the U.K. Earth System Modelling project (Grant NE/N018036/1).
13. NWO project "eWaterCycle II"
14. EU Horizon 2020 project "European Climate Prediction system (EUCP)"

## Contact and Support
**ESMValTool PI**
* [Veronika Eyring (DLR, Germany)](mailto:veronika.eyring@dlr.de) ESMValTool PI: contact for requests to use the ESMValTool and for collaboration with the development team, access to the PRIVATE GitHub repositories 
* [Axel Lauer (DLR, Germany)](mailto:axel.lauer@dlr.de) ESMValTool Core Developer: contact for technical and scientific questions, access to the PRIVATE GitHub repositories
* [Mattia Righi (DLR, Germany)](mailto:mattia.righi@dlr.de) ESMValTool Core Developer: contact for technical and scientific questions
* [Björn Brötz (DLR, Germany)](mailto:björn.broetz@dlr.de) ESMValTool Core Developer: contact for technical questions

**ESMValTool Core Development Team**
* ESMValTool PI Team at DLR (see above)
*  [Bouwe Andela (NLesc, The Netherlands)](mailto:b.andela@esciencecenter.nl) Core developer, responsible for C3S-MAGIC ESMValTool work.
*  [Lee de Mora (Plymouth Marine Laboratory, UK)](mailto:ledm@pml.ac.uk) Core developer, responsible for ocean diagnotsics and regridding.
*  [Valeriu Predoi](mailto:valeriu.predoi@ncas.ac.uk) Core developer, responsible for the UK, MetOffice AutoAssess, and EU Horizon 2020 CRESCENDO ESMValTool work.
*  [Javier Vegas (BSC, Spain)](mailto:javier.vegas@bsc.es), Core developer, responsible for the EU Horizon 2020 PRIMAVERA and HighResMIP ESMValTool work.

**Project Specific Support**
*  [Nikolay Koldunov (AWI, Germany)](mailto:nikolay.koldunov@awi.de) for the EU Horizon 2020 APPLICATE and TRR181 ESMValTool work.
*  [Ben Mueller (LMU, Germany)](mailto:B.Mueller@iggf.geo.uni-muenchen.de) for C3S-511 ESMValTool work.
*  [Klaus Zimmermann (SMHI, Sweden)](mailto:klaus.zimmermann@smhi.de) for the implementation of CRESCDNO RT1 diagnostics in the ESMValTool.

**ESMValTool Diagnostics**
Contacts for specific diagnostic sets are the respective authors, as listed in the corresponding diagnostic documentation (including the ESMValTool development team wiki) and in the source code.

## References

Collins, M., R. Knutti, J. Arblaster, J.-L. Dufresne, T. Fichefet, P. Friedlingstein, X. Gao, W.J. Gutowski, T. Johns, G. Krinner, M. Shongwe, C. Tebaldi, A.J. Weaver and Wehner, M., 2013. Long-term Climate Change: Projections, Commitments and Irreversibility. In: T.F. Stocker, D. Qin, G.-K. Plattner, M. Tignor, S.K. Allen, J. Boschung, A. Nauels, Y. Xia, V. Bex and P.M. Midgley (Editor), Climate Change 2013: The Physical Science Basis. Contribution of Working Group I to the Fifth Assessment Report of the Intergovernmental Panel on Climate Change. Cambridge University Press, Cambridge, United Kingdom and New York, NY, USA, pp. 1029–1136.

Eyring, V., Righi, M., Lauer, A., Evaldsson, M., Wenzel, S., Jones, C., Anav, A., Andrews, O., Cionni, I., Davin, E.L., Deser, C., Ehbrecht, C., Friedlingstein, P., Gleckler, P., Gottschaldt, K.D., Hagemann, S., Juckes, M., Kindermann, S., Krasting, J., Kunert, D., Levine, R., Loew, A., Mäkelä, J., Martin, G., Mason, E., Phillips, A.S., Read, S., Rio, C., Roehrig, R., Senftleben, D., Sterl, A., van Ulft, L.H., Walton, J., Wang, S. and Williams, K.D., 2016a. ESMValTool (v1.0) – a community diagnostic and performance metrics tool for routine evaluation of Earth system models in CMIP. Geosci. Model Dev., 9(5): 1747-1802.

Eyring, V., Bony, S., Meehl, G.A., Senior, C.A., Stevens, B., Stouffer, R.J. and Taylor, K.E., 2016b. Overview of the Coupled Model Intercomparison Project Phase 6 (CMIP6) experimental design and organization. Geosci. Model Dev., 9(5): 1937-1958.

Eyring, V., Gleckler, P.J., Heinze, C., Stouffer, R.J., Taylor, K.E., Balaji, V., Guilyardi, E., Joussaume, S., Kindermann, S., Lawrence, B.N., Meehl, G.A., Righi, M. and Williams, D.N., 2016c. Towards improved and more routine Earth system model evaluation in CMIP. Earth Syst. Dynam., 7(4): 813-830.

Flato, G., Marotzke, J., Abiodun, B., Braconnot, P., Chou, S.C., Collins, W., Cox, P., Driouech, F., Emori, S., Eyring, V., Forest, C., Gleckler, P., Guilyardi, E., Jakob, C., Kattsov, V., Reason, C. and Rummukainen, M., 2013. Evaluation of Climate Models. In: T.F. Stocker, D. Qin, G.-K. Plattner, M. Tignor, S.K. Allen, J. Boschung, A. Nauels, Y. Xia, V. Bex and P.M. Midgley (Editor), Climate Change 2013: The Physical Science Basis. Contribution of Working Group I to the Fifth Assessment Report of the Intergovernmental Panel on Climate Change. Cambridge University Press, Cambridge, United Kingdom and New York, NY, USA, pp. 741–866.

Phillips, A.S., Deser, C. and Fasullo, J., 2014. Evaluating Modes of Variability in Climate Models. Eos Trans. AGU, 95(49): 453-455.
