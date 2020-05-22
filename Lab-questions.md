## Reads quality control

**What is the structure of a FASTQ file?**

FASTQ files are text files that store sequence data and its quality Phred score. They can contain more than one sequence. Each sequence will have four lines: a header that starts with @ followed by the sequence identifier; the nucleotide or protein sequence; a header that starts with + optionally followed by the same sequence identifier; and the quality scores associated to each nucleotide or amino acid.

**How is the quality of the data stored in the FASTQ files? How are paired reads identified?**

The quality of the data is stored as specific ASCII characters which are encoded Phred scores, one character per nucleotide. The Phred score indicates the probability that the base was assigned correctly, which increases the higher the Phred score is. In the case of paired reads, the reverse reads are found in a second file in the same order as the first file, and the same headers.

**How is the quality of your data?**

For DNA data, the quality was poor, as Canu required the `stopOnReadQuality=false` to run. For the RNA data, the quality was also not good before trimming, as there were adapters present and some bases had low Phred scores. The data became better after trimming, as both these aspects improved. However, the GC content difference between continuous cultures and leaching cultures is concerning.

**What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?**

In case of the RNA, it could be due to different genes with different GC content being expressed differentially between the two situations, but it is more likely to be contamination from other RNA. It could cause problems such as orthologs from other species mapping to the assembly.  

## Reads preprocessing
**How many reads have been discarded after trimming?**

In the [report](https://github.com/nuriagaralon/genome-analysis/blob/master/analyses/01_genome_assembly/01_assembly_canu/lferriphilum.report) from Canu, we find that the input was 215276 reads, of which the trimming step received 10399, which became 8804.

In Trimmomatic, for ERR2036629, a 10.24% of the reads were discarded. We can assume that it would be similar in other runs, at least the ones that correspond to the same type of culture, since they had similar values in the first quality check.

**How can this affect your future analyses and results?**

The results will improve. The reads with low quality scores might have mistakes in base calling so they will probably not align well or align in a completely different place in the genome. Thus, if low quality reads are removed, it is less likely that the reads map in an incorrect section of the genome.

**How is the quality of your data after trimming?**

After Trimming the RNA data with Trimmomatic, the adapters disappeared and the Phred scores were high enough. 

**What do the `LEADING`, `TRAILING` and `SLIDINGWINDOW` options do?**

The `LEADING` option trims bases at the start of a read if they are below a certain quality threshold, the `TRAILING` option does the same but from the end of a read, and the `SLIDINGWINDOW` option will pass a sliding window of set length from the beginning of the read and once the overall quality of the window falls below a certain threshold it will stop and trim the rest of the read.

## Genome and Metagenome Assembly
**What information can you get from the plots and reports given by the assembler (if you get any)?**

In the report file for the Canu assembly (together with quality check and trimming), `lferriphilum.report`, the most important information we can find is the read length, amount of overlaps and contig length. There is, however, more information shown in the report. First, it reports the amount of reads and bases found in the input and the histogram of read length. It also reports the histogram of k-mers in raw and corrected reads, together with the summary of overlaps and corrected data. Then, it reports the trimming information. In the end, it reports histograms for the unitigging process and a summary of contig lengths.

**What intermediate steps generate informative output about the assembly?**

The intermediate steps of quality checking and trimming generate useful information. For example, the read length histogram and overlap information can inform us of the general quality of the data that is being used.  

**How many contigs do you expect? How many do you obtain?**

Ideally, one would expect one contig per chromosome. In our organism of interest, this means we would expect one contig. However, in the article, Christel _et al._ found an additional contig they speculated it belonged to a phage. Thus, it is expected to find two contigs.

In the end, four contigs were found with the alignment through Canu. However, two of those did not have enough coverage to be considered. One was assembled from 5 reads and had 1.35x coverage, and the other one was only one read. Thus, if these are excluded, the two expected contigs are the ones that are left. 

**What is the difference between a ‘contig’ and a ‘unitig’?**

When assembling the genome, a de Bruijn graph is constructed using k-mers or an overlap graph using overlaps between reads. When assembling a contiguous sequence, there are some stretches that can only be assembled in one way, i. e. the nodes from the graph are only linked to two other nodes, except the first and last one, and they don't use the same k-mer or read more than once. These stretches form unitigs. Some other stretches can be assembled in more than one way, i. e. the nodes are linked to more than two other nodes, and the assembler settles on the path that is more likely. These stretches form contigs and may contain unitigs within.

Thus, any contiguous sequence is a contig, and this sequence divided at points where there's an alternative path, such as repeats, forms various unitigs. In an ideal case, each chromosome would be assembled from one contig that is also only one unitig.

**What is the difference between a ‘contig’ and a ‘scaffold’?**

A contig is a contiguous sequence that has been reconstructed from overlapping reads in an assembly and thus has no gaps. A scaffold is a collection of contigs, of which their order and orientation is known but there are gaps of known length but unknown sequence between the contigs. Contigs can be assembled into scaffolds if there are paired reads with one of the reads in one contig and the other one in a different one.

**What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**

A k-mer is a sub-sequence of length k obtained from another sequence (a read). They are used to build the de Bruijn graphs for assembly. A small k-mer increases the chances of finding graphs with longer sequences, but the graphs will be more complicated and tangled, as repeats will be difficult to resolve (if the k-mer is smaller than the repeated sequence, the graph will get alternative paths). A big k-mer makes it easier to resolve repeats and to get graphs with less alternative pathways, but it might create disconnected subgraphs. The ideal length depends on the read length and depth, and also the complexity of the sequence.

**Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

The read correction step corrects the reads for possible sequencing errors. For a given position, the nucleotide that occurs more often is less likely to be an error, so the assembler takes all the reads that overlap and corrects them by using the consensus sequence. A trimming step might also be included, which removes anomalies such as adapters or chimeric sequences.

**How different do different assemblers perform for the same data?**

In this project, only Canu was used for the assembly. SPAdes was also used as a reassembly tool within Circlator, but the reads were selected beforehand based on the Canu assembly. The authors of the original work used HGAP3. All of them provided similar assembled sequences. The main differences are found between Canu and HGAP3, where they started the genomic contig at different points (as it is circular it does not matter) and HGAP3 also separated a contig with a phage, which Canu did not assemble. It is likely that the assemblers performed very similarly because in bacterial genomes there are no large stretches of repeats that would require the assembler to make a decision. For example, Canu assembled 7 unitigs which formed 4 contigs.

**Can you see any other letter apart from AGTC in your assembly? If so, what are those?**

Using `grep`, we have found that there are no other letters apart from AGTC. However, FASTA files can have other letters such as N, that represents any nucleotide, or Y, that represents pyrimidines (T/C). The complete list of accepted letters and their meanings can be found [here](https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=BlastHelp).


## Assembly evaluation

**What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig...)**

If we add the sequence length of the contigs from longest to shortest and stop when we have 50% or more than the total length, N50 is the length of the shortest contig used. Similarly, N90 is the shortest contig when we have 90% of the sequence or more. Thus, the larger these numbers are, the better the assembly is, as it means that fewer contigs represent more of the sequence. There is no measure that by itself can accurately summarize assembly quality, as a good assembly depends on many different factors. It is good to have long contigs, as well as a total size and number of ORFs similar to the reference genome or genomes from similar species. It is also good if the assembly and the data are consistent: deep coverage consistent along the length of the genome, consistent paired reads and few mismatches when mapping the reads to the assembly.

**How does your assembly compare with the reference assembly? What can have caused the differences?**

The dot plots indicate a large translocation and part of the genome is duplicated. This is likely because the genome is circular, so the assemblies do not start at the same point, and my assembly probably has the same sequence at the beginning and the end. The duplication disappeared after the circularisation with Circlator.

**Why do you think your assembly is better/worse than the public one?**

There doesn't seem to be a big difference between assemblies, as the dot plots were fine. Prokaryotic genomes are small and easy to assemble as they do not have repeats that are very long, and thus the assemblies are equal in spite of using different software. If I had to highlight a difference, it would be that the duplication/overlap in my assembly was eliminated by Circlator so maybe the quality is slightly higher in my assembly. However, the public assembly assembled the phage sequence which might also be interesting.

## Annotation

**What types of features are detected by the software? Which ones are more reliable a priori?**

Prokka detects coding regions (CDS), RNAs (rRNA, tRNA, tmRNA), signal peptides and repeat regions. The sequences likely to be more reliable are those for rRNA and tRNA, as they are sequences which are widely conserved among bacterial species (Isenbarger et al. 2008). The coding regions should also be quite reliable as there are no introns in bacteria.

**How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**

The comparison between the project and the article can be found [here](https://github.com/nuriagaralon/genome-analysis/wiki/1.-Genome-Assembly#annotation). The difference is mainly in the detected coding regions and the coding regions with structural prediction. The difference in coding region prediction might be because of a difference in the used database, as a custom database specific to the _Leptospirillum_ genus was constructed in the article. 

**Why is it more difficult to do the functional annotation in eukaryotic genomes?**

The main reason is the existence of introns and exons. Functional annotation in eukaryotes would have to accurately predict all introns and also all the alternative splicing of each gene. Compared to prokaryotic genomes where the CDS corresponds to the translated protein, all the different possibilities in eukaryotic genomes increase the difficulty of the annotation. It is therefore almost required to use the transcriptome for functional annotation in eukaryotic genomes, to know which splicing variants exist for each gene.

**How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**

There are 1080 genes annotated as hypothetical protein. Prokka found a coding sequence there and annotated it structurally, but could not perform a functional annotation as it did not find a homologous gene with a known function in the database it searched. It could be because the gene is not present in the used database, or because the protein product has not been characterised for its function.

To solve this problem we could try to create a custom database as it was done in the article. However, Christel _et al._ also annotated many hypothetical proteins. It is likely that there are a lot of proteins with unknown function in this genome since _L. ferriphilum_ is an organism that lives in a specific niche and it is not that well studied. It would be good to study these hypothetical proteins further: were they annotated as hypothetical because the homology search found no homologous proteins or because it found other hypothetical proteins? In the latter case, we might have a higher degree of confidence that this protein exists. Nevertheless, it is probably not possible to determine the function without studying the protein product: either experimentally or by structural prediction, such as homology modeling.

**How can you evaluate the quality of the obtained functional annotation?**

It is difficult to evaluate the quality of a functional annotation without checking experimentally. One way would be to map the transcriptome to the genome, though that would mostly evaluate the quality of structural annotation. Another option would be to combine annotations from different software and see whether there is consensus between them or not.

**How comparable are the results obtained from two different structural annotation softwares?**

Structural annotation in this project has only been conducted with Prokka. However, I imagine that different software would perform very similarly in this case, considering we are dealing with bacterial genomes. Since they do not have introns, the software does not have to predict splice sites or possible splice variants and "only" needs to find likely open reading frames.

## Homology search

**How relevant is the output format that you choose?**

It is relevant, as the visualisation software require a specific format for the input file. For example, Circoletto requires a pairwise alignment, while ACT requires tab separated values.

**How do the resulting hits vary when you change the minimum e-value?**

The e-value is the probability that the result was observed by chance and not homology. The larger the e-value, the less likely that the synteny observed in the plot is biologically significant. Large e-values are more likely to appear when shorter stretches of sequence are aligned.

Thus, when changing the minimum e-value (or the maximum one, in this case, as an e-value closer to 0 is better), this removes the hits that could have happened by chance. The stricter this e-value range is, the less hits there are. However, if this measure is too stringent, it might also remove biologically relevant hits.

**How is the alignment score calculated?**

When aligning two sequences with BLAST, the alignment score is calculated by assigning a positive score when two letters match and negative when they do not, and then adding the scores over the length of that particular alignment. For nucleotide sequences, BLAST adds +2 for every aligned pair of identical nucleotides, -3 for nonidentical aligned nucleotides and a gap-creation penalty. The explanation can be found [here](https://www.ncbi.nlm.nih.gov/books/NBK1734/).

**How important is the number of threads when you blast against a database, or against a particular sequence?**

A higher number of threads allows BLAST to run jobs in parallel, so it can process data in a faster way. It thus reduces the running time of the BLAST job. This is specially effective when blasting against a database as it can perform multiple comparisons at the same time. Unless the sequence is extremely long, using multiple threads when blasting against a sequence might not reduce the time significantly.

## Mapping

**What percentage of your reads map back to your contigs? Why do you think that is?**

It depends on the sample, as can be seen [here](https://github.com/nuriagaralon/genome-analysis/blob/master/analyses/02_diff_expression/06_mapstats_sam/mapped_summary.csv). For chemostat cultures, around 99% of the reads mapped back to the contig, while for bioleaching cultures only around 70% did. It could be that bioleaching cultures have contamination and thus the reads correspond to different species' RNA. But it is intriguing that both biological replications for the bioleaching cultures have the same percentage. 

**What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**

There are two main reasons why this can happen. First, if a read maps to multiple places in a genome. This can occur if the gene is duplicated or if it is repeated. Then, if the distance between two bases on the read is not the same in the genome. For example, if there is a deletion in the reference genome compared to the reads, the read will be clipped. These problems will usually not happen in prokaryotes, but in the case of eukaryotes, since there are introns in the genome that are probably not in the reads, these issues will be the norm. If the reads do not map at all, it could be that the sample is contaminated with other species' RNA. 

**What percentage of reads map to genes?**

A summary table for all the results can be seen [here](https://github.com/nuriagaralon/genome-analysis/blob/master/analyses/02_diff_expression/06_mapstats_sam/mapped_summary.csv). The results range around 4% for chemostat cultures and around 35% for mineral cultures. However, chemostat cultures had a lot of reads that were deemed of too low quality by HTSeq to count, so by taking those into account and redoing the calculations, we see that all samples have 36 to 49% of the reads mapping to genes. There are also some reads that are ambiguous, reads that mapped to more than one gene (around 100 to 200 thousand for chemostat cultures and around 1.4 million for bioleaching cultures), which were not counted in these percentages.

**How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?**

This can also be seen in the [summary table](https://github.com/nuriagaralon/genome-analysis/blob/master/analyses/02_diff_expression/06_mapstats_sam/mapped_summary.csv). The results are around 40% for chemostat cultures and around 10% for bioleaching cultures. The most likely reason for this is that they are mapping to RNA genes, as in the HTSeq only reads mapping to CDS were counted. It would be logical if the rRNA comprised a large part of these reads, but according to the [protocol](https://support.illumina.com/content/dam/illumina-support/documents/documentation/chemistry_documentation/samplepreps_truseq/truseq-stranded-total-rna-workflow/truseq-stranded-total-rna-workflow-reference-1000000040499-00.pdf) used to obtain the RNA, this rRNA was depleted. It could be that this ribo-depletion did not work well in the chemostat cultures. Another part of these reads would be other RNAs like tRNAs or tmRNAs.

**What do you interpret from your read coverage differences across the genome?**

The coverage differs across the genome because we are dealing with expression data. Thus, the genes that are more expressed in the conditions of the experiment will have a higher coverage than the ones that are less expressed.

**Do you see big differences between replicates?**

There are no big differences between biological replicates, as the values are all around the same order of magnitude. However, the technical replicates are identical to one another, which suggests that they are actually not replicates but the same sequences. Thus, further analyses will be conducted by one set of technical replicates only.

## Post-mapping analyses

**What is the structure of a SAM file, and how does it relate to a BAM file?**

A SAM file consists of tab separated values. It has a header with 11 mandatory fields, where each line starts with `@`, and an alignment, where the mapped data is stored. A BAM file is the binary equivalent to a SAM file, which means that it contains the same data but it is more compressed and only readable by computers. 

**What is the structure of vcf and bcf files?**

A vcf or variant call format stores gene sequence variation. It consists in a header where lines start with `#` or `##`, and the variant information in 8 mandatory tab separated columns. A bcf file is the binary equivalent.

## Read counting

**What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**

The counts per gene range from 0 to over 500000 in one sample. Most genes have at least some expression. However, if the read count is very low, it might be to leakage in the expression, or an expression so low that it does not translate to function or not enough function. The fact that there is no read counts also does not mean that the gene is not expressed, it might mean that it simply failed to be sequenced because of its low expression. However, if none of the replicates has any read counts for that gene, it is likely that it is not expressed. 

## Expression analyses

**If your expression results differ from those in the published article, why could it be?**

It could be a difference in any of the steps of assembly, annotation or mapping. It is likely that such differences would arise if the used software or the used parameters are different. It could, for example, be due to mapping ambiguity. If a read can map in multiple areas, it usually would be classified as ambiguous, but maybe one software ultimately places it in one gene and another software in a different gene.

**How do the different samples and replicates cluster together?**

As can be seen in the [PCA plot](https://github.com/nuriagaralon/genome-analysis/blob/master/analyses/02_diff_expression/08_diffexpr_deseq2/PCA_culturetype.png), the culture types are clustered along the x axis, which explains 87% of the difference between them. The y axis explains the differences between biological replicates, a 9% of the total variance.

**What effect and implications has the p-value selection in the expression results?**

If we use a p-value of 0.05, it would mean that 5% of the tests will yield a significant p-value by chance. Since we are testing differential expression in 2525 genes simultaneously, around 125 of the tests would be false positives.

**What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?**

The q-value or adjusted p-value consists in correcting the p-values for multiple testing to avoid what is explained in the previous question. In this case, the p-values are corrected using the FDR method. This brings down the rate of false positives, and thus the adjusted p-value is the one that should be used to determine the statistical significance of the results.

**Do you need a normalization step? What would you normalize against? Does DESeq do it?**

Normalisation is needed in order to be able to compare between samples. DESeq requires an input of raw counts and performs the normalisation itself. It corrects for library size, which means that it will normalise it so the total number of reads is the same for all the samples, which will make the counts for each gene comparable between samples.

**What would you do to increase the statistical power of your expression analysis?**

There are two ways to increase it which are increasing replicates or increasing reads. For lowly expressed genes, both increase the statistical power significantly, but overall it is more important to increase replicates than reads. These replicates, however, have to be biological replicates; as they will allow us to take into account the individual biological variation between individuals or pools of individuals.