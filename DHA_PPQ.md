Dihydroartemisinin-piperaquine (DHA-PPQ) is an artemisinin-based combination therapy (ACT) used to treat malaria patients. Several mutations in _pfkelch13_ gene have been reported as a marker for artemisinin-derivative resistance (see [Artemisinin](Artemisinin)), while amplification of _pfplasmepsin 2_ and _pfplasmepsin 3_ genes have been associated with piperaquine resistance (see [Piperaquine](Piperaquine)).

Recently, the parasites with a particular combination between _pfplasmepsin 2_ gene amplification and _pfKelch13_ mutation C580Y have emerged and spread rapidly across the Greater Mekong subregion. DHA-PPQ treatment failure has been associated with these parasites ([**Imwong**](#reference), et al, 2017, _Lancet Infect Dis_; [**Amato R**](#reference), et al, 2018, _Lancet Infect Dis_).

## Phenotype predicting rules

### Input

* The following rules are derived from predicted phenotypes of Artemisinin and Piperaquine.
* **Field utilized:** pred_ART-R, pred_PPQ-R

### Mapping

|Change|	Coding|	Interpretation|Phenotype|
|:---|:---|:---|:---|
|Absence of resistance marker(s) for Artemisinin and/or Piperaquine| any(pred_ART-R == "Sensitive", pred_PPQ-R == "Sensitive")| Sensitive to at least one drug| Sensitive|
|Presence of resistance markers for both Artemisinin and Piperaquine| all(pred_ART-R == "Resistance", pred_PPQ-R == "Resistance")| Resistant to both drugs| Resistance|
|Otherwise|Otherwise|Undetermined|Undetermined|

### Workflow

<img width="743" alt="dhappq" src="https://user-images.githubusercontent.com/28484350/41850880-5c31fc12-78b0-11e8-893f-6f0742305b3b.png">

## Reference


1. **Imwong M**, Suwannasin K, Kunasol C, Sutawong K, Mayxay M, Rekol H, et al. [The spread of artemisinin-resistant _Plasmodium falciparum_ in the Greater Mekong subregion: a molecular epidemiology observational study](https://www.ncbi.nlm.nih.gov/pubmed/28161569). _Lancet Infect Dis_. 2017;17(5):491-7.

2. **Amato R**, Pearson RD, Almagro-Garcia J, Amaratunga C, Lim P, Suon S, et al. [Origins of the current outbreak of multidrug-resistant malaria in southeast Asia: a retrospective genetic study](https://www.ncbi.nlm.nih.gov/pubmed/29398391). _Lancet Infect Dis_. 2018;18(3):337-45.


## See also

* [Artemisinin](Artemisinin)
* [Piperaquine](Piperaquine)
