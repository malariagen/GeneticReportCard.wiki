# Single Sample Species Tool
Invoking the Species tool for a single sample:

     java -Xms512m -Xmx2000m 'org.cggh.bam.species.SpeciesAnalysis$SingleSample' \
         <CONFIG_FILE> <SAMPLE_NAME> <BAM_FILE> <CHR_MAP_NAME> \
         <REF_FASTA_FILE> <CHR_MAP_FILE> <OUT_DIR>

Note that the qualified class name HAS to be between single quotes. The parameters are as follows:
* **CONFIG_FILE**	This is a configuration file, defining loci and targets, in Java .properties format. The format is specified in section “[Species configuration file](#species-configuration-file)”
* **SAMPLE_NAME**	The identifier of the sample, e.g. “PA0001-C”
* **BAM_FILE** 		The path of the BAM file for the sample
* **CHR_MAP_NAME**	The name of the chromosome name map to be used for this sample (e.g. “default”). See section “[Chromosome Maps](Chromosome-Maps)”
* **REF_FASTA_FILE** 	The path to a FASTA file containing the reference sequence used for alignment. 
* **CHR_MAP_FILE** 	The path to a file specifying the chromosome name maps available. See section “[Chromosome Maps](Chromosome-Maps)”. 
* **OUT_DIR**		The path to the folder where the output files will be written to.  

# Multiple Samples Species Tool
Invoking the Species tool for multiple samples:

    java -Xms512m -Xmx2000m 'org.cggh.bam.species.SpeciesAnalysis$MultiSample' \
         <CONFIG_FILE> <SAMPLE_LIST_FILE> \
         <REF_FASTA_FILE> <CHR_MAP_FILE> <OUT_DIR>

Note that the qualified class name HAS to be between single quotes. The parameters are as follows:
* **CONFIG_FILE** This is a configuration file, defining loci and targets, in Java .properties format. The format is specified in section “[Species configuration file](#species-configuration-file)”
* **SAMPLE_LIST_FILE**	The path of tab-separated text file, with one line (record) per sample to be processed. Each record contains three fields:
  * **SAMPLE_NAME**	The identifier of the sample, e.g. “PA0001-C”
  * **BAM_FILE** 		The path of the BAM file for the sample
  * **CHR_MAP_NAME**	The name of the chromosome name map to be used for this sample (e.g. “default”). See section “[Chromosome Maps](Chromosome-Maps)”

* **REF_FASTA_FILE** 	The path to a FASTA file containing the reference sequence used for alignment. 
* **CHR_MAP_FILE** 	The path to a file specifying the chromosome name maps available. See section “[Chromosome Maps](Chromosome-Maps)”. 
* **OUT_DIR**		The path to the folder where the output files will be written to.  

# Species Tools Outputs
<TBD>

# Species Aggregation Tool
The **Species Aggregation Tool** uses the files produced by the Species Tool and aggregates them, producing sampleset-wide outputs.

Invoking the Species aggregation tool:

    java -Xms512m -Xmx2000m 'org.cggh.bam.species.SpeciesAnalysis$MergeResults' \
         <CONFIG_FILE> <SAMPLE_LIST_FILE> \
         <REF_FASTA_FILE> <CHR_MAP_FILE> <OUT_DIR>

Note that the qualified class name HAS to be between single quotes. The parameters are as follows:
* **REF_FASTA_FILE** 	
* **CONFIG_FILE**	This is a configuration file, defining loci and targets, in Java .properties format. The format is specified in section “[Species configuration file](#species-configuration-file)”
* **SAMPLE_LIST_FILE**	The path of tab-separated text file, with one line (record) per sample to be processed (note, only the first column is used here) . Each record contains three fields:
  * **SAMPLE_NAME**	The identifier of the sample, e.g. “PA0001-C”
  * **BAM_FILE** 		The path of the BAM file for the sample
  * **CHR_MAP_NAME**	The name of the chromosome name map to be used for this sample (e.g. “default”). See section “[Chromosome Maps](Chromosome-Maps)”
* **REF_FASTA_FILE** 	The path to a FASTA file containing the reference sequence used for alignment. 
* **CHR_MAP_FILE** 	The path to a file specifying the chromosome name maps available. See section “[Chromosome Maps](Chromosome-Maps)”. 
* **OUT_DIR**		The path to the folder where the output files will be written to.  

# Species Aggregation Tool Outputs

TBD

#Species configuration file

TBD