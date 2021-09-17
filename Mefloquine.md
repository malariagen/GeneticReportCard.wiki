Mefloquine, a quinolinemethanol derivative, is often used as artemisinin-based combination therapy (ACT) for the treatment of _falciparum_ malaria. Several studies indicated that copy number polymorphisms of _pfmdr1_ gene were associated with altered mefloquine susceptibility in _Plasmodium falciparum_.

* Single nucleotide polymorphisms in _pfmdr1_ are associated with increased mefloquine susceptibility _in vitro_, but not _in vivo_ ([**Price RN**](#association-study),et al, 2004).
* Parasites with multiple _pfmdr1_ copies have higher mefloquine IC<sub>50</sub> values than those of the parasites with single _pfmdr1_ copy ([**Price RN**](#association-study),et al, 2004, _Lancet_; [**Lim P**](#association-study), et al, 2013, _Antimicrobial agents and chemotherapy_).
* Knocking down 1 out of 2 _pfmdr1_ copies increases the mefloquine susceptibility ([**Sidhu AB**](#experimental-study), et al, 2006, _The Journal of infectious diseases_). 

Although amplification of _pfmdr1_ has been associated with reduced mefloquine susceptibility, the evidence supporting that considering _pfmdr1_ copy number as a marker for mefloquine treatment failure is not consistently strong. Therefore we recommend to interpret the phenotype of mefloquine resistance with cautions. **_The markers of artemisinin resistance should also be considered to predict the efficacy of artesunate-mefloquine combination therapy_**.

## Phenotype predicting rules
### Input
* **Locus utilized** : amplification of PF3D7_0523000 (_pfmdr1_)
* **Field utilized** : geno_mdr1_amp


### Mapping

|Change|	Coding|	Interpretation|Phenotype|
|:---|:---|:---|:---|
|Missing	|geno_mdr1_amp == "Missing"	|Missing	|Undetermined/missing|
|Single copy	|geno_mdr1_amp == "WT"	|Single copy	|Sensitive|
|Multiple copies	|geno_mdr1_amp == "Amplified"	|Multiple copies|Resistant|


### Workflow 
                 
<img width="727" alt="mefloquine" src="https://user-images.githubusercontent.com/28484350/41902515-d5e32ea2-795d-11e8-97fc-994b6ad25677.png">

## Evidence of mefloquine resistance
### Association study

|Reference|Method|Location/Sample size/Genetic background|Finding summary|
|:---|:---|:---|:---|
|**Price RN**, Uhlemann AC, Brockman A, McGready R, Ashley E, Phaipun L, et al. [Mefloquine resistance in _Plasmodium falciparum_ and increased _pfmdr1_ gene copy number.](https://www.ncbi.nlm.nih.gov/pubmed/15288742) _Lancet_ (London, England). 2004;364(9432):438-47.|- Amplification of _pfmdr1_ gene was determined by real-time PCR assay. <br><br> - Drug susceptibility determined by using hypoxanthine incorporation assay. <br><br> - SNPs of _pfmdr1_ was assessed by PCR-RFLP.|- Northwestern border of Thailand. <br><br>- 4,624 parasite isolates from patients during 1990-2002|- Multiple copies _pfmdr1_ were associated with reduced mefloquine sensitivity. <br><br> - Mefloquine IC<sub>50</sub> of the parasites with multiple  _pfmdr1_ copies (64.3 ng/ml) was 3.5-time higher than that of the parasites with single _pfmdr1_ copy (18.7 ng/ml). <br><br> - Median mefloquine IC<sub>50</sub> of parasites with single _pfmdr1_ copy and N86Y mutation (8.0 ng/ml) was 2.6-time lower than that of the parasties with wild-type _pfmdr1_ gene (20.8 ng/ml). <br><br> - There was no significant relationship between any mutation in _pfmdr1_ and mefloquine treatment failure.|
| **Lim P**, Dek D, Try V, Eastman RT, Chy S, Sreng S, et al. [_Ex vivo_ susceptibility of _Plasmodium falciparum_ to antimalarial drugs in western, northern, and eastern Cambodia, 2011-2012: association with molecular markers.](https://www.ncbi.nlm.nih.gov/pubmed/23939897) _Antimicrobial agents and chemotherapy_. 2013;57(11):5277-83.|- Amplification of _pfmdr1_ gene was determined by real-time PCR assay.<br><br>- _Ex vivo_ drug susceptibility assay with SYBR green I was used to determine mefloquine sensitivity.|- 3 provinces in Cambodia; **Pursat** (western), **Preah vihear** (northern) and **Rattanakiri** (eastern).<br><br>- 360 parasite isolates from patients during 2011-2012. |- Geometric mean MQ IC<sub>50</sub> of the parasites with multiple _pfmdr1_ copies (22.9 nM) was 1.4-fold higher than that of the parasites with single _mdr1_ copy (15.7 nM).|
| **Phyo AP**, Ashley EA, Anderson TJC, Bozdech Z, Carrara VI, Sriprawat K, et al.[ Declining Efficacy of Artemisinin Combination Therapy Against _P. Falciparum_ Malaria on the Thai–Myanmar Border (2003–2013): The Role of Parasite Genetic Factors](https://www.ncbi.nlm.nih.gov/pubmed/27313266). _Clinical Infectious Diseases_. 2016;63(6):784-91.|- Amplification of _pfmdr1_ gene was determined by real-time PCR assay.<br><br>- 3 polymorphic loci (MSP1, MSP2 and GLURF) were used to distinguish recrudescence from reinfection.|- Northwestern border of Thailand.<br><br>- 1,005  patients during 2003-2013| - 81.5% of recurrent isolates had multiple _pfmdr1_ copies, while only 51.9% of admission isolates had multiple copies. <br><br> - Mutations in _kelch13_ gene were associated with _pfmdr1_ amplification.|


### Experimental study

|Reference|Method|Location/sample size/genetic background|Finding summary|
|:---|:---|:---|:---|
|**Sidhu AB**, Uhlemann AC, Valderramos SG, Valderramos JC, Krishna S, Fidock DA.[ Decreasing _pfmdr1_ copy number in _Plasmodium falciparum_ malaria heightens susceptibility to mefloquine, lumefantrine, halofantrine, quinine, and artemisinin](https://www.ncbi.nlm.nih.gov/pubmed/16845638). _The Journal of infectious diseases_. 2006;194(4):528-35.| - 1 out of 2 _pfmdr1_ copies in mefloquine-resistant FCB line was disrupted by using single-site cross over with a plasmid containing _pfmdr1_ fragment and BSD marker. The endogenous _pfmdr1_-5'UTR and _pfmdr1_-3'UTR were separated by the BSD selectable marker.|- FCB line (Colombian strain)|- Mefloquine IC<sub>50</sub> of the transgenic parasites (6 nmol/L), with 1 remaining functional copy of _pfmdr1_, was 3-time lower than the MQ IC<sub>50</sub> value of the parent FCB line (22.1 nmol/L). <br><br>- The _pfmdr1_ knockdown parasites also showed increased sensitivity of lumefantrine, halofantrine, artemisinin and quinine, while the IC<sub>50</sub> of chloroquine was not affected.|

## See also

* [_pfmdr1_ (PF3D7_0523000)](gene-pfmdr1)
* [Artemisinin](Artemisinin)
* [Artesunate-mefloquine (AS-MQ)](Artesunate_mefloquine (AS_MQ))