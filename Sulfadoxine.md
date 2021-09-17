Sulfadoxine has been used as an antimalarial drug. It is a competitive inhibitor of dihydropteroate synthase (DHFS) and disrupts the folate biosynthetic pathway of the parasites. Polymorphisms of _Plasmodium falciparum_ DHPS have been associated with reduced susceptibility to antifolate treatment. 

* A437G mutation associates with sulfadoxine-resistant _Plasmodium falciparum_ isolates ([**Wang P**](#association-study), et al, 1997, _Mol Microbiol_) and causes increased sulfadoxine IC<sub>50</sub> ([**Triglia T**](#experimental-study), et al, 1998, _EMBO_).
* K540E and A581G mutations significantly alter sulfadoxine susceptibility in parasites with A437G background ([**Triglia T**](#experimental-study), et al, 1998, _EMBO_). 
     * Data from the Version 6.0 of **[MalariaGEN Plasmodium falciparum Community Project ](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4786412/pdf/elife-08714.pdf)** suggested that mutations at residues 540 and 581 are significantly associated with mutation at residues 437 (see [[ Table 4 | gene-pfdhps#codons-437-and-581 ]] and [[Table 11 | gene-pfdhps#codons-437-and-540 ]] in [_pfdhps_](gene-pfdhps) ). We can imply that presence of K540E and A581G mutations are the predictors of sulfadoxine-resistant marker A437G mutation. 

* Few study demonstrated the association between double mutation of S436F and A613T/S and sulfadoxine resistance ([**Brooks DR**](#association-study), et al, 1994, _Eur J Biochem_; [**Wang P**](#association-study), et al, 1997, _Mol Microbiol_).  

In addition, _pfdhps_ K540E mutation has been used as a predictive marker for quintuple mutation (mutations in _pfdhfr_ residues 81, 59, 108 and mutations in _pfdhps_ residues 437 and 540), and sulfadoxine-pyrimethamine (SP) treatment failure in Africa. The prevalence of K540E mutation is required for a decision on implementing the Intermittent preventive treatment in infancy (IPTi) with SP ([**World Health Organization**](http://www.who.int/malaria/publications/atoz/whospiptiresistancemarch2010/en), 2010).

## Phenotype predicting rules

### Input

* **Locus utilized**: PF3D7_0810800 (_pfdhps_)
* **Codon**: 437
* **Field utilized** : geno_dhps_437

### Mapping

|Amino acid change|	Coding|	Interpretation|Phenotype|
|:---|:---|:---|:---|
|None| geno_dhps_437 == "A" | Wild-type|Sensitive|
|A437G| geno_dhps_437 == "G"| Mutant| Resistant|
|Missing|geno_dhps_437 == "-"| Missing|Missing|
|Other amino acid change| Otherwise| Other mutant| Undetermined|


### Workflow 

<img width="673" alt="sulf" src="https://user-images.githubusercontent.com/28484350/41903710-daa1f236-7960-11e8-874a-95ef5667db5e.png">

## Evidence of sulfadoxine resistance

### Association study
|Reference|Method|Location/Sample size/Genetic background|Finding summary|
|:---|:---|:---|:---|
|**Brooks DR**, Wang P, Read M, Watkins WM, Sims PF, Hyde JE. [Sequence variation of the hydroxymethyldihydropterin pyrophosphokinase: dihydropteroate synthase gene in lines of the human malaria parasite, _Plasmodium falciparum_, with differing resistance to sulfadoxine](https://onlinelibrary.wiley.com/doi/epdf/10.1111/j.1432-1033.1994.00397.x). _Eur J Biochem_. 1994;224(2):397-405.| - _Pfdhps_ gene was amplified by PCR and sequenced by double stranded sequencing and Sequence enzyme (USB Corp). <br><br> - Drug susceptibility was assessed by hypoxanthine incorporation assay. | - K1, V1/S, W2, SL/D6, 3D7, Tak 9/96, It.G2.F6, M24, FCR3, K39 and It.D12 lines. | - Parasite lines with single A437G mutation and double mutations S436A/A437G did not show elevated sulfadoxine IC<sub>50</sub>. <br><br> - Parasite lines with double mutation at codons 436 and 613 (S436F/A613S, S436F/A613T) showed 20 to 70-fold higher sulfadoxine IC<sub>50</sub> than that of the parasites with wild-type haplotype. <br><br> - Parasite lines with double mutations A437G/A581G showed 60-fold higher sulfadoxine IC<sub>50</sub> than that of the parasites with wild-type haplotype.|
|**Wang P**, Read M, Sims PF, Hyde JE. [Sulfadoxine resistance in the human malaria parasite _Plasmodium falciparum_ is determined by mutations in dihydropteroate synthetase and an additional factor associated with folate utilization](https://www.ncbi.nlm.nih.gov/pubmed/9076734). _Mol Microbiol_. 1997;23(5):979-86.| - _In vitro_ drug susceptibility was evaluated by hypoxanthine incorporation assay. <br><br> - Polymorphisms in _pfdhfr_ were determined by DNA sequencing. |- Dd2, HB3, 3D7, Tak9/96, FCR3, K1, M24, and FCB lines <br><br>  | - 3D7 with single A437G mutation showed 10 to 20-fold higher IC<sub>50</sub> than that of the parasite lines with wild-type _pfdhps_ haplotype (HB3, M24, FCR3 lines). <br><br> - Additional 581G mutation in K1 line and 436F+613G mutations in Dd2 lines caused 60 to 1100-folds higher sulfadoxine IC<sub>50</sub> than that of the parasites with wild-type haplotype. |



### Experimental study
|Reference|Method|Location/Sample size/Genetic background|Finding summary|
|:---|:---|:---|:---|
|**Triglia T**, Menting JG, Wilson C, Cowman AF. [Mutations in dihydropteroate synthase are responsible for sulfone and sulfonamide resistance in _Plasmodium falciparum_](https://www.ncbi.nlm.nih.gov/pubmed/9391132). _Proc Natl Acad Sci U S A_. 1997;94(25):13944-9.|     - Full-length of _Plasmodium falciparum_ PPPK-DHPS was transformed and expressed in _E. coli_. <br><br> - Kinetic Constant (K<sub>m</sub>) of DHPS activity and Inhibitory Constant (K<sub>i</sub>) for Sulfadoxine of different constructed PPPK-DHPS genes were measured.| - Full-length of PPPK-DHPS genes of D10 (SAKAA), 3D7 (S**G**KAA), Tak9/96 (**AG**KAA), K1 (S**G**K**G**A) and W2mef (**FG**KA**S**) lines were introduced and expressed in _E. coli_.| - D10-C from the sensitive parasites yielded the lowest K<sub>i</sub>. The enzyme from resistant parasites showed up to 811-fold higher K<sub>i</sub> value than that of D10-C. <br><br> - Single A437G mutation in 3D7-C caused 10-fold higher K<sub>i</sub> than that of wild-type enzyme from D10-C. <br><br> - A437G mutations was found in all of the DHPS form sulfadoxine resistant parasites, suggesting this mutation is the first mutation under sulfadoxine pressure. <br><br> - Introducing single A581G into D10-C showed only 4-fold elevated K<sub>i</sub> value, suggesting this single mutation in DHPS plays a small role in sulfadoxine resistance.| 
|**Triglia T**, Wang P, Sims PF, Hyde JE, Cowman AF. [Allelic exchange at the endogenous genomic locus in _Plasmodium falciparum_ proves the role of dihydropteroate synthase in sulfadoxine-resistant malaria](https://www.ncbi.nlm.nih.gov/pubmed/9669998). _EMBO J_. 1998;17(14):3807-15.|- Transgenic parasites were created by allelic exchange approach <br><br> - _In vitro_ susceptibility was evaluated by using hypoxathine incorporation assay. |- _dhps_ alleles of D10 (SAKAA), 3D7 (SGKAA), K1 (SGKGA), Tak9/96 (AGKAA), PR145 (AGKAA) and W2mef (FGKAS) lines was introduced into D10 parasite line.| - A437G mutation caused 4.8-fold higher sulfadoxine IC<sub>50</sub> (614 ng/ml) than that of the parasites with wild-type haplotype (129 ng/ml). <br><br>- Additional mutations caused up to 24-fold increase in sulfadoxine IC<sub>50</sub>.|
|**de Beer TA**, Louw AI, Joubert F. [Elucidation of sulfadoxine resistance with structural models of the bifunctional _Plasmodium falciparum_ dihydropterin pyrophosphokinase-dihydropteroate synthase](https://www.ncbi.nlm.nih.gov/pubmed/16517168). _Bioorg Med Chem_. 2006;14(13):4433-43.| - The possible structure of _Pf_ DHPS was modeled from the structure of DHPS from _S. cerevisiae_. <br><br> - Interaction between _pf_ DHPS and sulfadoxine was assessed by superimpose sulfadoxine into pABA at the active site of DHPS.| - Modeling of _Pf_ DHPS was derived from the structure of DHPS from _S. cerevisiae_. | - Sulfadoxine predominantly interacts with _Pf_DHPS through hydrophobic interactions. <br><br> - The structure model showed that S436F mutation causes sterical clashes between sulfadoxine and phenylalanine at residue 436. <br><br> - A437G mutation causes a loss of hydrophobic interaction between DHPS and sulfadoxine. |


## See also

* [_pfdhps_ (PF3D7_0810800)](gene-pfdhps)
* [Defining and validating a measure of parasite resistance to sulfadoxine-pyrimethamine (SP) that would be indicative of the protective efficacy of SP for intermittent preventive treatment in infancy (IPTi-SP)](http://www.who.int/malaria/publications/atoz/whospiptiresistancemarch2010/en/)
