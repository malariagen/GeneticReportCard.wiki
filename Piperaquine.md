Piperaquine (PPQ) is a bisquinoline antimalarial drug with unknown mechanism of action. It has been used in combination with an artemisinin derivative, dihydroartemisinin (DHA), as artemisinin-based combination therapies (ACTs). Reduced susceptibility to piperaquine in _Plasmodium falciparum_ has been associated with multiple copies of _pfplasmepsin 2_ and _pfplasmepsin 3_ genes. 

* Multiple copies of _pfplasmepsin 2-3_ genes are associated with increased in piperaquine IC<sub>50</sub> ([**Amato**](#association-study), et al, 2017, _Lancet Infect Dis_) and recrudescence at day 42 following DHA-PPQ treatment ([**Witkowski B**](#association-study), et al, 2017, _Lancet Infect Dis_).
* Recently, the parasites with a particular combination between _pfplasmepsin 2_ gene amplification and _pfKelch13_ mutation C580Y have emerged and spread rapidly across the Greater Mekong subregion. DHA-PPQ treatment failure has been associated with these parasites ([**Imwong**](#reference), et al, 2017, _Lancet Infect Dis_; [**Amato R**](#reference), et al, 2018, _Lancet Infect Dis_).

## Phenotype predicting rules

### Input 

* Amplification of PF3D7_1408000 (_plasmepsin 2_) and PF3D7_1408100 (_plasmepsin 3_)
* **Field utilized** : geno_plasmepsin23_amp

### Mapping

|Amino acid change|	Coding|	Interpretation|Phenotype|
|:---|:---|:---|:---|
|Single| geno_plasmepsin23_amp == "WT"| Wild-type|Sensitive|
|Multiple| geno_plasmepsin23_amp == "Amplified"| Mutant| Resistant|
|Missing| geno_plasmepsin23_amp == "-"| Missing| Undetermined|

### Workflow 

<img width="771" alt="pip" src="https://user-images.githubusercontent.com/28484350/41902747-6b91ecd6-795e-11e8-9937-1e91368a9de4.png">


## Evidence of piperaquine resistance resistance

### Association study
|Reference|Method|Location/Sample size/Genetic background|Finding summary|
|:---|:---|:---|:---|
|**Amato R**, Lim P, Miotto O, Amaratunga C, Dek D, Pearson RD, et al.[ Genetic markers associated with dihydroartemisinin-piperaquine failure in _Plasmodium falciparum_ malaria in Cambodia: a genotype-phenotype association study](https://www.ncbi.nlm.nih.gov/pubmed/27818095). _Lancet Infect Dis_. 2017;17(2):164-73.|- Genome-wide association study (GWAS) of _P. falciparum_ isolates was performed to investigate the association between SNPs/CNVs and the piperaquine IC<sub>50</sub> (_ex vivo_ or after short term culture _in vitro_). <br><br> - Whole-genome sequencing of the parasites was performed using Illumina HiSeq platform. <br><br> - Piperaquine IC<sub>50</sub> was determined by using a standard 72-h SYBR Green I-based staining method. <br><br> - Piperaquine survival assay was performed by using a flow cytometry-based method. <br><br> - The relationship between piperaquine susceptibility and the presence of either _exo-E415G_ or _plasmepsin 2-3_ gene amplification was determined.|- 297 _P. falciparum_ isolates from Cambodia (Ratannakiri, Preah Vihear and Pursat) during 2010-2013.| - Genome-wide analysis of SNPs revealed that mutation in exonuclease-encoding gene (_exo_-E415G) on chromosome 13 associates with raised piperaquine IC<sub>50</sub>. <br><br> - Genome-wide analysis of CNVs identified that amplifications of the _plasmepsin 2_ and _plasmepsin 3_ genes on chromosome 14 associate with raised piperaquine IC<sub>50</sub>. <br><br> - Both _exo_-E415G mutation and _plasmepsin 2-3_ amplification associated with reduced survival rate. <br><br> - Piperaquine IC<sub>50</sub> increased significantly from 2011 to 2013; 1.96-fold increase in Ratannakiri, 3.43-fold increase in Preah Vihea, 4.14-fold increase in Pursat. <br><br> - Parasites that did not recrudesce after DHA-PPQ treatment had wild-type _Kelch13_ and _exonuclease_ and they carried single copy of _mdr1_ and _plasmepsin 2-3_. <br><br> - Parasites that recrudesced after DHA-PPQ carried single copy of _mdr1_, multiple copies of _plasmepsin 2-3_ genes, and mutations at both _kelch13_-C580Y and _exo-E415G_.|
|**Witkowski B**, Duru V, Khim N, Ross LS, Saintpierre B, Beghain J, et al. [A surrogate marker of piperaquine-resistant _Plasmodium falciparum_ malaria: a phenotype-genotype association study.](https://www.ncbi.nlm.nih.gov/pubmed/27818097) _Lancet Infect Dis_. 2017;17(2):174-83.|- Recrudescence of parasites following DHA-PPQ treatment was determined at day 42. <br><br> - _Ex-vivo_ piperaquine survival assay (PSA) and amplification of _plasmepsin 2_ gene were determined from blood sample of patients treated with DHA-PPQ. <br><br> - _In vitro_  piperaquine survival assay, WGS, and _plasmepsin 2_ copy number were determined from culture-adapted parasites collected from 23 recrudescent and 8 non-recrudescent patients. |- 725 parasite isolates from patients in Cambodia during 2009-2015.|- _Ex-vivo_ piperaquine survival assay profile of 134 isolates correlated with _plasmepsin 2_ gene copy number. <br><br> - In 31 culture-adapted parasite lines, amplification of _plasmepsin2-3_ genes was associated with _in-vitro_ piperaquine resistance. <br><br> - Multiple copies of _plasmepsin 2_ gene were associated with adjusted hazard ratio for piperaquine treatment failures in 750 patients treated with DHA-PPQ. <br><br> - DHA-PPQ efficacy at day 42 fell below 90% while the proportion of multiple copies of _plasmepsin 2_ exceeded 22%.|





## Reference


1. **Imwong M**, Suwannasin K, Kunasol C, Sutawong K, Mayxay M, Rekol H, et al. [The spread of artemisinin-resistant _Plasmodium falciparum_ in the Greater Mekong subregion: a molecular epidemiology observational study](https://www.ncbi.nlm.nih.gov/pubmed/28161569). _Lancet Infect Dis_. 2017;17(5):491-7.

2. **Amato R**, Pearson RD, Almagro-Garcia J, Amaratunga C, Lim P, Suon S, et al. [Origins of the current outbreak of multidrug-resistant malaria in southeast Asia: a retrospective genetic study](https://www.ncbi.nlm.nih.gov/pubmed/29398391). _Lancet Infect Dis_. 2018;18(3):337-45.

## See also

* [Artemisinin](Artemisinin)
* [Dihydroartemisinin-piperaquine (DHA-PPQ)](Dihydroartemisinin_piperaquine-(DHA_PPQ))
