Atovaqoune, a naphthoquinone, potently inhibits the cytochrome bc1 complex of the mitochondrial electron transport chain within mitochondria of the parasites. This drug disrupts the pyrimidine biosynthesis, alters mitochondrial membrane potential, and consequently leads to parasite death. 
* Atovaquone treatment failures are commonly linked to Y268S/N/C mutations in _cyt B_ gene ([**Siegel SV**](#association-study), et al, 2017, _bioRxiv_; [**Siregar JE**](#experimental-study), et al, 2008, _Parasitol Int_).
* _In vitro_ atovaquone pressure selects several different types of _cyt B_ mutations: M133I, M133V,L144S,  F267V, L271F, K272R, P275T, G280D, L283I, V284K ([**Korsinczky M**](#experimental-study), et al, 2000, _Antimicrob Agents Chemother_; [**Schwobel B**](#experimental-study), et al, 2003, _Malar J_; [**Bopp SE**](#experimental-study), et al, 2013, _PLoS Genet_).
* Mitochondrial heteroplasmic polymorphisms have been proposed as a mechanism of atovaquone resistance, suggesting that **_the extremely low frequency of mutant alleles should be attentively investigated_** ([**Siegel SV**](#association-study), et al, 2017, _bioRxiv_). 


Sequence data from Version 6.0 of **[MalariaGEN Plasmodium falciparum Community Project ](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4786412/pdf/elife-08714.pdf)** did not show any mutation in _cyt b_ gene across all samples. **We have also analysed the read counts for all samples and we have not found any evidence in this data set supporting low frequency mutants** as suggested by [**Siegel SV**](#association-study), et al., 2017, _bioRxiv_.

## Phenotype predicting rules

### Input

* **Locus utilized**: mal_mito_3 (_cyt B_) 



### Mapping

|Amino acid change   |Coding	|Interpretation	|Phenotype |
|:---|:---|:---|:---|
|None|cytB == "WT" | Wild-type| Sensitive|
|Missing	|cytB == “-”	|Missing	|Undertermined|	
|Y268S, Y268N, Y268C|  cytB %in% c("Y268S", "Y268N", "Y268C") | Natural occurring mutation| Resistant|
|M133I, M133V, L144S,  F267V, L271F, L271V, K272R, P275T, G280D, L283I, V284K, V284F| cytB %in% c("M133I", "M133V","L144S",  "F267V", "L271F", "L271V", "K272R", "P275T", "G280D", "L283I", "V284K", "V284F") | Laboratory selected mutation| Resistant|
|Other amino acid change| Otherwise | Unknown mutation| Undetermined|

### Workflow

![ato2](https://user-images.githubusercontent.com/28484350/40095705-ab62680e-58f7-11e8-89e8-325ec90fc86b.png)



## Evidences of atovaquone resistance

### Association study
|Reference|Method|Location/Sample size/Genetic background|Finding summary|
|:---|:---|:---|:---|
|**Plucinski MM**, Huber CS, Akinyi S, Dalton W, Eschete M, Grady K, et al. [Novel Mutation in Cytochrome B of _Plasmodium falciparum_ in One of Two Atovaquone-Proguanil Treatment Failures in Travelers Returning From Same Site in Nigeria](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4281801/). _Open Forum Infect Dis_. 2014;1(2):ofu059.| - Mitochondrial genomes were amplified by PCR and were sequenced by Sanger method <br><br> - Polymorphisms were assessed by fragment size analysis.| - 2 American falciparum patients who visited Nigeria during 2012-2013. The infections recurred after receiving >30 days atovaquone-proguanil treatment.| - _pfcytb_ of parasites from both patients mutated from wild-type allele at Day 0 to I258M in Patient 1 and Y268S in Patient 2 at Day 34.|
|**Ingasia LA**, Akala HM, Imbuga MO, Opot BH, Eyase FL, Johnson JD, et al. [Molecular characterization of the _cytochrome b_ gene and _in vitro_ atovaquone susceptibility of _Plasmodium falciparum_ isolates from Kenya](http://aac.asm.org/content/59/3/1818.full.pdf+html). _Antimicrob Agents Chemother_. 2015;59(3):1818-21.| Polymorphisms at amino acid residue 268 were analyzed by using PCR-RFLP assay.| - 227 clinical samples from Kenya during 2008-2012| - Median atovaquone IC<sub>50</sub> of the parasites with Y268 wild-type allele (3.0 nM) was 1.9-fold lower than that of the parasites with 268S mutation at _cytochorme b_ gene (5.7 nM). <br><br> - 22% of parasites carried mixed genotype of _cytocheome b_ and their atovaquone IC<sub>50</sub> values were higher than those of wild-type allele: WT/268S (4.7 nM) and WT/268S/258N (5.0 nM).|
|**Siegel SV**, Rivero AV, Adapa SR, Wang C, Manetsch R, Jiang RH, et al. [Mitochondrial heteroplasmy is responsible for Atovaquone drug resistance in _Plasmodium falciparum_](https://www.biorxiv.org/content/early/2017/12/10/232033). _bioRxiv_. 2017.|- This study assessed the frequency of Y268S _cyt B_ mutation in clinical isolates (upon admission and recrudescent)  <br><br> - Selection of atovaquone resistance parasites _in vitro_ was performed using 10x EC<sub>50</sub> concentration. <br><br> - The extremely low frequency of mutant alleles were detected by deep sequencing using Ilumina Hiseq platform with 10,000-30,000x coverage of mitochondrial DNA. <br><br> - Global mitochondrial diversity was analyzed using 1,279 _P. falciparum_ genomes.| - Admission and recrudescent parasites were obtained from patients in Phase II clinical trials.| - Several _P. falciparum_ isolates habors extremely low frequency of Y286S _cyt B_ mutant alleles. <br><br> - Parasites with cryptic Y268S alleles readily evolve into highly resistant parasites with >95% frequency of Y268S under _in vitro_ ATO selection. <br><br> - Mitochondrial heteroplasmic polymorphisms were >3-fold more prevalent than homoplasmic SNPs globally <br><br> - Southeast Asian isolates had higher rate of mitochondrial heteroplasmy and higher variation of mitochondrial DNA copy number. |



### Experimental study
|Reference|Method|Location/Sample size/Genetic background|Finding summary|
|:---|:---|:---|:---|
|**Korsinczky M**, Chen N, Kotecka B, Saul A, Rieckmann K, Cheng Q.[Mutations in _Plasmodium falciparum_ _cytochrome b_ that are associated with atovaquone resistance are located at a putative drug-binding site](https://www.ncbi.nlm.nih.gov/pubmed/10898682). _Antimicrob Agents Chemother_. 2000;44(8):2100-8.| - Selection of atovaquone-resistant parasites was performed under >IC<sub>90</sub> concentrations. <br><br> -  Mutations of _cyt B_ residue 268 were analyzed by PCR-RFLP   |- _Plasmodium falciparum_ K1-1D4 line, a clone of K1 line (Thailand), was used as a parental line in drug selection experiment. <br><br> - TM93-C1088 line (clinical isolate from recrudescent patient) was also included for susceptibility testing. |- Parasites developed M133I, M133I/P275T, M133I/K272R, M133I/G280D and L283I/V284K. <br><br> - IC<sub>50</sub> values of mutated parasites were 25-897 folds higher than the parent line. <br><br> - TM93-C1088 line (with Y268S _cyt b_ mutation) had up to 9,353 fold higher atovaquone IC<sub>50</sub> than K1-1D4 line (wild-type _cyt b_).|
|**Schwobel B**, Alifrangis M, Salanti A, Jelinek T. [Different mutation patterns of atovaquone resistance to _Plasmodium falciparum in vitro_ and _in vivo_: rapid detection of codon 268 polymorphisms in the _cytochrome b_ as potential _in vivo_ resistance marker](https://www.ncbi.nlm.nih.gov/pubmed/12665429). _Malar J_. 2003;2:5.| - Selection of atovaquine-resistant parasites was perform under atovaqoune concentration of 2 × 10<sup>-8</sup> to 2 × 10<sup>7</sup> M. <br><br> - Mutations of _cyt B_ residue 268 were analyzed by PCR-RFLP. |- K1 line (Thailand) was used as a sensitive parental line. | - The survived parasites developed M133I, M133I/G280D and M133I/L271F mutations in _cytochrome b_ gene.|
|**Bopp SE**, Manary MJ, Bright AT, Johnston GL, Dharia NV, Luna FL, et al. [Mitotic evolution of _Plasmodium falciparum_ shows a stable core genome but recombination in antigen families.](http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1003293) _PLoS Genet_. 2013;9(2):e1003293.| - Parasites were propagated asexually under atovaquone pressure. <br><br> - Whole genome sequencing was performed using Illumina Genome Analyzer II platform. <br><br> - Mutations in _cytochrome b_ gene were confirmed by using Sanger sequencing. | - _Plasmodium falciparum_ 3D7 was used as the initial line. | - The survived parasites developed M133I, M133V, F267V and M133I/L144S mutations in _cytochrome b_ gene.|
|**Siregar JE**, Syafruddin D, Matsuoka H, Kita K, Marzuki S.[ Mutation underlying resistance of _Plasmodium berghei_ to atovaquone in the quinone binding domain 2 (Qo(2)) of the _cytochrome b_ gene](https://www.ncbi.nlm.nih.gov/pubmed/18248769)._Parasitol Int_. 2008;57(2):229-32. |- Atovaquone resistance stains were selected and confirmed by sequencing. Atovaqoune susceptibility was evaluated by using 50% effective dose. <br><br> - The correlation coefficient was calculated from the growth rates.|- _P. berghei_ ANKA strains.|- All of the mutations found are located in the quinone binding site of _cytochrome b_ gene. <br><br> - Y268N mutantation showed the highest degree of atovaquone resistance (ED<sub>50</sub> 80 mg/kg). <br><br> - Others mutantions were Y268C, L271V+K272R, M133I+L271V.|
|**Siregar JE**, Kurisu G, Kobayashi T, Matsuzaki M, Sakamoto K, Mi-ichi F, et al. [Direct evidence for the atovaquone action on the _Plasmodium_ cytochrome bc1 complex](https://www.ncbi.nlm.nih.gov/pubmed/25264100). _Parasitol Int_. 2015;64(3):295-300.|- Atovaquone-resistant isolates were used to measure the inhibitory effect of atovaquone. IC<sub>50</sub> were determined by measuring DHO-cytochrome c reductase activity. |- _P. berghei_ ANKA strains.|- IC<sub>50</sub> of _P. berghei_ atovaquone resistant clones were higher (1.5 up to 40 nM) than those of the sensitive strains (0.132-0.465 nM). <br><br> - Mutations in the resistant strains were Y268C, Y268N, L271V, M133I, V284F, L144S.|
|**Birth D**, Kao WC, Hunte C. [Structural analysis of atovaquone-inhibited cytochrome bc1 complex reveals the molecular basis of antimalarial drug action](https://www.ncbi.nlm.nih.gov/pubmed/24893593). _Nat Commun_. 2014;5:4029.| - X-ray structure of mitochondiral cyt bc1 binding with atovaquone was described to assess the interaction between atovaquone and cyt bc1 complex. <br><br> - Mitochondrial cyt bc1 of _Saccharomyces cerevisiae_ was crytallized with atovaquone. |- Mitochondrial cyt bc1 from _Saccharomyces cerevisiae_ |- Key residues responsible for atovaquone binding are Tyr279 (_Pf_ = Try278), Met139 (_Pf_ = Met133) His181, Ile269, Val146 and Leu275.|
