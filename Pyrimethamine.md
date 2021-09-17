Pyrimethamine, a synthetic derivative of etheyl-pyrimidine, has been used as a antimalarial drug. It is a competetive inhibitor of dihydrofolate reductase (DHFR), interfering tetrahydrofolate synthesis. Mutation of PfDHFR codon 108 is an important predictor of pyrimethamine resistance in _Plasmodium falciparum_. 

## Phenotype predicting rules

### Input

* **Locus utilized**: PF3D7_0417200 (_dhfr_)
* **Codon**: 108
* **Filed utilized**: geno_dhfr_108

### Mapping

|Amino acid change|	Coding|	Interpretation|Phenotype|
|:---|:---|:---|:---|
|S108	|geno_dhfr_108 == “S”	|Wild-type	|Sensitive| 
|108N	|geno_dhfr_108 == “N”	|Mutant	|Resistant |
|*	|geno_dhfr_108 == “*”	|Heterozygous call	|Undetermined| 
|-	|geno_dhfr_108 == “-”	|Missing	|Missing| 
|108-nonN	|otherwise	|Unknown mutant	|Undetermined| 

### Workflow 

<img width="659" alt="pyr" src="https://user-images.githubusercontent.com/28484350/41902994-f7ec257a-795e-11e8-956b-4a9701dcdeca.png">

## Evidence of pyrimethamine resistance

### Experimental study
|Reference|Method|Location/Sample size/Genetic background|Finding summary|
|:---|:---|:---|:---|
|**Sirawaraporn W**, Sathitkul T, Sirawaraporn R, Yuthavong Y, Santi DV. [Antifolate-resistant mutants of _Plasmodium falciparum_ dihydrofolate reductase](https://www.ncbi.nlm.nih.gov/pubmed/9037017). _Proc Natl Acad Sci U S A_. 1997;94(4):1124-9.|- _pf_ DHFR mutations at residues 16, 51, 59, 108 and 164 were generated to assess the correlation between these mutations and pyrimethamine and cycloguanil resistance. <br><br> - Enzyme assay and kinetic analysis of DHFR mutants were used to  determine drug susceptibility i.e. IC<sub>50</sub> and Kinetic parameters.| - The DHFR mutant fragment was inserted into pET expression vector and expressed in _E. coli_ BL21(DE3) pLysS strain.| - Inhibitory constant (K<sub>i</sub>) for pyrimethamine of the quadruple DHFR mutant fragment (K<sub>i</sub> = 859 nM), with mutations at residues 51, 59, 108 and 164, was 500-fold higher than the K<sub>i</sub> value of wild-type DHFR fragment (K<sub>i</sub> = 1.5 nM).|
|**Yuvaniyama J**, Chitnumsub P, Kamchonwongpaisan S, Vanichtanankul J, Sirawaraporn W, Taylor P, et al. [Insights into antifolate resistance from malarial DHFR-TS structures](https://www.ncbi.nlm.nih.gov/pubmed/12704428). _Nat Struct Biol_. 2003;10(5):357-65.|- Crystal structure of _pf_ DHFR-TS wild-type and quadruple mutant were determined with NADPH, dUMP and WR99210. Whereas the double mutant is in complex with NADPH, dUMP and PYR. <br><br> - Inhibition kinetics (K<sub>i</sub>) and drug sensitivities (IC<sub>50</sub>) of wild-type and mutant were determined.| - TM4/8.2 line (Wild type). <br><br> - K1 and CB1 lines (C59R/S108N). <br><br> - V1/S line (N51I/C59R/S108N/I164L).| - The crystal structure suggested that the binding ability to pyrimenthamine of the quadruple mutant enzyme decreased and caused pyrimethamine resistance. <br><br> - IC<sub>50</sub> values of the parasites with wild-type _pfphfr_, 59+108 double mutation and 51+59+108+164 quadruple mutation were 0.08 uM 30.9 uM and >100 uM, respectively.

<br>


## See also
* [_pfdhfr_ (PF3D7_0417200)](gene-pfdhfr)

