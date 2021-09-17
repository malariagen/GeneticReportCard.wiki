Artemisinin and its derivatives have been effectively used to treat _Plasmodium falciparum_ malaria patients. Artemisinins are, among the most potent antimalarial agents, effective against  all asexual parasite stages. Despite being the most effective drugs against several stages of malaria parasites, artemisinins are rapidly transformed into inactive metabolite inside the human body (approximately in 1 hour). Combinations of artemisinin with a long-lasting drug, called artemisinin-based combination therapies (ACTs), are recommended for _falciparum_ malaria treatment. Delayed parasite clearance following artemisinin treatment is attributed to poor cure rates and high recrudescence rates for short courses of artemisinin treatment.  

Artemisinin resistance is different from other antimalarial drugs since the drugs are currently effective against the parasites. However, in 2009, a study reported the Cambodian _P. falciparum_ patients receiving ACTs and took longer time to clear their parasites ([**Dondrop**](#reference), et al, 2009, _N Engl J Med_). Resistance to artemisinin is characterized by slow parasite clearance _in vivo_ without corresponding reductions on conventional _in vitro_ susceptibility testing. An effective assay for evaluating artemisinin resistance is [ring-stage survival assay (RSA)](http://www.wwarn.org/tools-resources/procedures/ring-stage-survival-assays-rsa-evaluate-vitro-and-ex-vivo-susceptibility).

Several studies demonstrated the association between slow clearing parasites in ACTs and mutations in _pfkelch13_ gene. 
* The parasite clearance half-life in patients with wide type K13 parasite (median 3.30h) is shorter than mutant with C580Y (7.19 h), R539T (6.64h) and Y493H (6.28h). ([**Ariey F**](#association-study), et al., 2014, _Nature_)
* Parasite clearance half-life (>5 hours) associated with mutations of the _P. falciparum_ K13 gene after position 440. ([**Ashley EA**](#association-study), et al., 2014, _N Engl J Med_)
* _Kelch13_ mutations that have slow parasite Clearance half-life (P441L, G449A, N458Y, Y493H, R539T, I543T, P553L, R561H, P574L, C580Y and A675V). ([**Ashley EA**](#association-study), et al., 2014, _N Engl J Med_)
* _Kelch13_ mutations (M476I, Y493H, R539T, I543T, C580Y) confer artemisinin resistance , defined in RSA <sub> 0-3h</sub> using zinc-finger nucleases technique to introduce the mutationin clinical isolates and reference lines in vitro. ([**Straimer J**](#experimental-study), et al.,2015,_Science_.)



## Phenotype predicting rules

### Input

* **Locus utilized**: PF3D7_1343700 (_kelch13_) 
* **Codon**: codons 349-726
* **Field utilized**: geno_kelch13

### Mapping

|Amino acid change|	Coding|	Interpretation|Phenotype|
|:---|:---|:---|:---|
|None|geno_kelch13 == "WT"|Wild-type| Sensitive|
|Missing|geno_kelch13 == "-"|Missing|Undetermined/Missing|
|P441L <sup>ab</sup>, F446I<sup>a</sup>, G449A<sup>ab</sup>, N458Y<sup>abe</sup>, M476I<sup>acd</sup>, Y493H<sup>abcd</sup>, G538V<sup>a</sup>, R539T<sup>abcd</sup>, I543T<sup>abcd</sup>, P553L<sup>ab</sup>, R561H<sup>ab</sup>, V568G<sup>ab</sup>, P574L<sup>ab</sup>, R575K<sup>a</sup>, M579I<sup>a</sup>, C580Y<sup>abcde</sup>, D584V<sup>a</sup>, P667T<sup>a</sup>, F673I<sup>a</sup>  A675V<sup>ab</sup>, H719N<sup>ab</sup>|geno_kelch13 %in% c("P441L", “F446I”, "G449A", "N458Y", "M476I", "Y493H", “G538V”, "R539T", "I543T", "P553L", "R561H", "V568G", "P574L", "C580Y", “D584V”, “P667T”, “F673I”, "A675V”, “H719N”)| Associated mutation with slow parasite clearance t<sub>1/2</sub> |Resistant|
|A578S<sup>a</sup>, E252Q<sup>ab</sup>| geno_kelch13 %in% c("A578S", "E252Q")|Unassociated with slow parasite clearance t<sub>1/2</sub> | Sensitive|
|Other amino acid change |Otherwise|Unknown mutation|Undetermined|

<sup>a</sup>      http://apps.who.int/iris/bitstream/10665/255213/1/WHO-HTM-GMP-2017.9-eng.pdf?ua=1

<sup>b</sup>     [**Ashley EA**](#association-study), Dhorda M, Fairhurst RM, Amaratunga C, Lim P, Suon S, et al. Spread of artemisinin resistance in _Plasmodium falciparum_ malaria. _N Engl J Med_. 2014;371(5):411-23.

<sup>c</sup>     [**Straimer J**](#experimental-study), Gnadig NF, Witkowski B, Amaratunga C, Duru V, Ramadani AP, et al. Drug resistance. K13-propeller mutations confer artemisinin resistance in _Plasmodium falciparum_ clinical isolates. _Science_. 2015;347(6220):428-31.

<sup>d</sup>     [**Ariey F**](#association-study), Witkowski B, Amaratunga C, Beghain J, Langlois AC, Khim N, et al. A molecular marker of artemisinin-resistant _Plasmodium falciparum_ malaria. _Nature_. 2014;505(7481):50-5.

<sup>e</sup>     [**Boulle M**](#association-study), Witkowski B, Duru V, Sriprawat K, Nair SK, McDew-White M, et al. Artemisinin-Resistant _Plasmodium falciparum_ K13 Mutant Alleles, Thailand-Myanmar Border. _Emerg Infect Dis_. 2016;22(8):1503-5



### Workflow 

<img width="768" alt="art-r" src="https://user-images.githubusercontent.com/28484350/41900401-dcbeaf8a-7958-11e8-9baa-4ed9ce45342c.png">


## Evidence of artemisinin resistance resistance

### Association study
|Reference|Method|Location/Sample size/Genetic background|Finding summary|
|:---|:---|:---|:---|
|**Ariey F**, Witkowski B, Amaratunga C, Beghain J, Langlois AC, Khim N, et al. [A molecular marker of artemisinin-resistant _Plasmodium falciparum_ malaria](https://www.ncbi.nlm.nih.gov/pubmed/24352242). _Nature_. 2014;505(7481):50-5.| - Artemisinin-resistant parasite lines were selected under a dose-escalating regimen of artemisinin for 5 years. <br><br> - Ring-stage survival assay (RSA<sub>0-3h</sub>) was performed. <br><br> - Whole genome sequencing was performed to the drug-selected parasites using Illumina platform. <br><br> - Clinical _P. falciparum_ isolates were collected. <br><br> - Parasite clearance half-life was determined from the patients treated with artemisinin. <br><br> | **Drug selection** <br> - F32-Tanzania line was used as the parental line. <br><br> **Clinical isolates** <br> - Cambodia. (Pursat and Ratanakiri provinces) <br><br> - 150 parasite isolate from patients during 2009-2010.|- Whole-genome sequence of the selected artemisinin-resistant parasites identified 8 mutations in 7 genes, including D56V mutation in RPB9-coding gene and M476I mutations in _kelch 13_ gene. <br><br> - Parasites with _kelch 13_ M476I mutation showed increased RSA<sub>0-3h</sub> compared to that of F32 parental line. <br><br> - The parasite clearance half-life in parasites with wild-type _kelch 13_ gene (median 3.30h) was shorter than that of the parasites with _kelch 13_ mutations; **C580Y** (7.19 h), **R539T** (6.64 h) and **Y493H** (6.28 h).| 
|**Ashley EA**, Dhorda M, Fairhurst RM, Amaratunga C, Lim P, Suon S, et al. [Spread of artemisinin resistance in _Plasmodium falciparum_ malaria](https://www.nejm.org/doi/full/10.1056/NEJMoa1314981). _N Engl J Med_. 2014;371(5):411-23. | - Parasite clearance half-life was determined from peripheral-blood sample. <br><br> - Polymorphisms of propeller domain in _kelch 13_ gene were determined by Illumina platform following a PCR assay. | - Clinical isolates were collected form 1,241 patients (adults and children) during 2011-2013 at 15 study sites in 10 countries; Cambodia (4 sites), Thailand (3 sites), and Laos, Vietnam, Myanmar, Bangladesh, India, Nigeria, Kenya, and the Democratic Republic of Congo (1 site each). | - The mutations in the _kelch 13_ gene after position 440 which associated with >5 Parasite clearance half-life are P441L, G449A, N458Y, Y493H, R539T, I543T, P553L, R561H, P574L, C580Y and A675V. |
|**Phyo AP**, Ashley EA, Anderson TJC, Bozdech Z, Carrara VI, Sriprawat K, et al. [Declining Efficacy of Artemisinin Combination Therapy Against _P. Falciparum_ Malaria on the Thai-Myanmar Border (2003-2013): The Role of Parasite Genetic Factors](https://www.ncbi.nlm.nih.gov/pubmed/27313266). _Clin Infect Dis_. 2016;63(6):784-91.| - Polymorphisms of propeller domain in _kelch 13_ gene were determined by ABI 3730 capillary sequencer following a PCR assay. <br><br> - 3 polymorphic loci (MSP1, MSP2 and GLURF) were used to distinguish recrudescence from reinfection.| - Clinical isolates were collected from 1,005 patients during 2003-2013 in Northwestern border of Thailand.| - Recurrent isolates had higher percentage of _kelch 13_ mutation (81/112[72.3%]) than that of admission isolates (314/699[44.9%]).  <br><br> Among recurrent isolates, the percentage of _kelch 13_ mutation was higher in recrudescent isolates (65/76 [85.5%]) than reinfection isolates (12/24 [50%]).|
|**Menard D**, Khim N, Beghain J, Adegnika AA, Shafiul-Alam M, Amodu O, et al. [A Worldwide Map of _Plasmodium falciparum_ K13-Propeller Polymorphisms](www.nejm.org/doi/full/10.1056/NEJMoa1513137). _N Engl J Med_. 2016;374(25):2453-64| - The A578S mutation was introduced into _kelch 13_ gene by using zinc-finger nuclease approach. <br><br> - Ring-stage survival assay was used to assess _in vitro_ artemisinin susceptibility.|- Dd2 line was used as a parental line.| - The A578G transgenic parasites were susceptible to artemisinin on RSA.|
|**Boulle M**, Witkowski B, Duru V, Sriprawat K, Nair SK, McDew-White M, et al. [Artemisinin-Resistant _Plasmodium falciparum_ K13 Mutant Alleles, Thailand-Myanmar Border](https://wwwnc.cdc.gov/eid/article/22/8/16-0004_article). _Emerg Infect Dis_. 2016;22(8):1503-5|-  Parasite clearance half-life (PCHL) was determined from peripheral-blood. <br><br> - _In vitro_, artemisinin-resistant phenotype was determined by ring-stage survival assay (RSA<sub>0-3h</sub>). <br><br> - _Kelch 13_ propeller polymorphisms were determined from sequencing following a PCR amplification assay. | - Clinical parasite isolates were collected at the Thailand-Myanmar border during 2011-2013 <br><br> - Total 33 patients were included in this study based on their parasite clearance half-life outcome. <br><br> - Artemisinin susceptibility of 25 isolates was determined by RSA<sub>0-3h</sub>.| - Total 18 out of 23 isolates from the patients with more than 5 hours PCHL carried _kelch 13_ mutation. <br><br> - All except 4 isolates from patients who has PCHL more than 5 hours carried k13 mutant allele (18/23). <br><br> - **C580Y** and **N458Y** mutatations consistently associated with parasite clearance half-life more than 5 hours and RSA value greater than 1%. <br><br> - Disagreement between PCHL and RSA results was observed in E252Q, P441L, G538V and A675V mutations.|




### Experimental study
|Reference|Method|Location/Sample size/Genetic background|Finding summary|
|:---|:---|:---|:---|
|**Straimer J**, Gnadig NF, Witkowski B, Amaratunga C, Duru V, Ramadani AP, et al. [Drug resistance. K13-propeller mutations confer artemisinin resistance in _Plasmodium falciparum_ clinical isolates](https://www.ncbi.nlm.nih.gov/pubmed/25502314). _Science_. 2015;347(6220):428-31.| - Zinc-finger nucleases (ZNFs) was used for K13 mutation. The mutant K13 alleles was introduced with human _drfr_ selectable marker and then selected with WR99210. <br><br> - Ring survival assay (RSA<sub>0-3h</sub>)|- Cambodian isolates C580Y (FCB, Dd2, CamWT, Cam2, cam3.II), Y493H (Dd2), M476I (Dd2), R539T (Dd2), I543T (Dd2), M476I (F32-TEM) | - This study used the zinc-finger nucleases technique to introduce (**476I, 493H, 539T, 543T, 580Y**) and remove (**539T, 543T, 580Y**) mutations at propeller domain of Kelch 13 in _Plasmodium falciparum_ and assess the effects on RSA<sub>0-3h</sub>. <br><br>|


## See also
* [Ring-stage Survival Assay](http://www.wwarn.org/tools-resources/procedures/ring-stage-survival-assays-rsa-evaluate-vitro-and-ex-vivo-susceptibility)
* [Amodiaquine](Amodiaquine)
* [Lumefantrine](Lumefantrine)
* [Mefloquine](Mefloquine)
* [Piperaquine](Piperaquine)
* [Artesunate-mefloquine (AS-MQ)](Artesunate_mefloquine (AS_MQ))
* [Dihydroartemisinin-piperaquine (DHA-PPQ)](Dihydroartemisinin_piperaquine-(DHA_PPQ))

## Reference

1. **Dondorp AM**, Nosten F, Yi P, Das D, Phyo AP, Tarning J, et al. [Artemisinin resistance in _Plasmodium falciparum_ malaria](https://www.ncbi.nlm.nih.gov/pubmed/19641202). _N Engl J Med_. 2009;361(5):455-67.
