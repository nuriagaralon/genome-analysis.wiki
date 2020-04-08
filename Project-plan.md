# Aim
_Leptospirillum ferriphilum_ is a gram negative chemolithoautotrophic acidophile, a bacteria that lives in acidic, metal-rich environments with mild temperatures, of around 30-40ºC (Christel _et al._, 2018). This bacteria is an iron oxidiser, which means that it uses ferrous iron (Fe<sup>2+</sup>) as an electron donor, generating ferric iron (Fe<sup>3+</sup>); and it can also fixate CO<sub>2</sub> as its carbon source (Madigan et al. 2014, Unit 3).

_L. ferriphilum_'s niche is commonly acid drainage from mines, where minerals (FeS<sub>2</sub>) are exposed to oxygen and Fe<sup>2+</sup> is released. This is normally an environmental problem, as the resulting ferric iron reacts with FeS<sub>2</sub>, creating sulfuric acid (H<sub>2</sub>SO<sub>4</sub>) and more Fe<sup>2+</sup>, which feeds the cycle and severely acidifies the conditions (Madigan et al. 2014, Unit 4). Iron oxidisers can, however, be used for biomining and bioleaching. Approximately 25% of all copper is obtained by bioleaching using iron oxidisers (Madigan et al. 2014, Unit 4), as the reaction needs acidic conditions and produces ferrous iron. 

In spite of its importance, there was no complete genome of _L. ferriphilum_ previous to the study by Christel _et al._, which meant that much of its metabolism and its adaptation to these particular environments was unknown. A complete genome, together with the studying of its transcriptome and proteome, would allow us to study interesting metabolism such as nitrogen fixation, metal resistance, pH homeostasis and oxidative stress management.

This is precisely what Christel _et al._ set out to do and presented in their article. In addition to whole genome sequencing and _de novo_ genome assembly, they obtained transcriptome data from two types of cultures and analysed the differential expression. These data correspond to three cultures of _L. ferriphilum_ grown in chemostat conditions with Fe<sup>2+</sup> and two bioleaching cultures of _L. ferriphilum_ grown in batch on chalcopyrite (CuFeS<sub>2</sub>).

The aim of this project is to reproduce some of the analyses in Christel _et al._, excluding those done on the proteome.

# Methods
To fulfill the aim of the project, two different analyses will be performed. The first one is a _de novo_ genome assembly and annotation, which makes use of genomic data from long-read whole-genome sequencing using PacBio. The fully assembled genome will also be used to infer synteny with a closely-related species. The second analysis is a differential expression analysis, which makes use of paired reads from RNAseq data for the two types of _L. ferriphilum_ cultures. 

## 1. Genome assembly
|      | Analysis            |   Software   | Expected running time |
|:----:|---------------------|:------------:|-----------------------|
| 1.1  | Genome assembly     | Canu         | ~ 11.5h (2 cores)     |
| 1.2  | Assembly evaluation |  Quast       | < 15min (1 core)      |
| 1.3  | Assembly evaluation | MUMmerplot   | < 5min (1 core)       |
| 1.4  | Annotation          | Prokka       | < 5min (2 cores)      |
| 1.5  | Annotation          | eggNOGmapper | ~ 1h (HMM algorithm)  |
| 1.6  | Synteny comparison* | blastn       |                       |

_**Table 1:** Analysis of PacBio DNA raw reads_

Synteny comparison might be performed by other software, such as Artemis Comparison Tool (ACT), Circoletto or Satsuma.

## 2. Differential expression analysis
|       | Analysis                         |       Software      | Expected running time               |
|:-----:|----------------------------------|:-------------------:|-------------------------------------|
| 2.1   | Quality check                    | FastQC              |                                     |   
| 2.2   | Reads pre-processing             | Trimmomatic         | ~ 15min per file, 5 files (2 cores) |
| 2.3   | Quality check                    | FastQC              |                                     |
| 2.4   | Mapping and aligning to assembly | BWA, SAMtools       | ~ 5h (2 cores)                      |
| 2.5   | Read counting                    | HTSeq               | ~ 8h                                |
| 2.6   | Differential expression analysis | Deseq 2 (R library) |                                     |

_**Table 1:** Analysis of Illumina transcriptome raw reads_

## 3. Extra analyses
Additional analyses might be conducted if time allows for it.

# Workflow
In Fig. 1 we can see the workflow for both analyses. The genome assembled from Analysis 1 will be used for mapping the reads from Analysis 2. 

![projectplanning](https://user-images.githubusercontent.com/60143046/77927932-145e0680-72a8-11ea-819d-0303316857a6.png)

_**Fig. 1:** Input/output workflow diagram. The purple boxes represent actions and the yellow ones visualisation, with the corresponding software in parentheses. The blue box represents one software conducting multiple steps. The text outside of boxes represents the data used for the analyses and its format._

# Data management
## Data and sources

|  Analysis | Data               |              Type             |  Source        | Size   |
|:---------:|--------------------|:-----------------------------:|----------------|:------:|
| 1         | PacBio SMRT cells  | DNA, Whole Genome Sequencing  | SRA [ERP023978](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=ERP023978&o=acc_s%3Aa) | 2.5GB  |
| 2         | Illumina HiSeq2500 | RNA, Transcriptome Sequencing | SRA [ERP024141](https://trace.ncbi.nlm.nih.gov/Traces/study/?acc=ERP024141&o=acc_s%3Aa) | 25GB   |

_**Table 3:** Data used for the two main analyses in the project._

The raw data and its size when compressed can be found on Table 3. The RNA data corresponds to five sets of paired reads, three from continuous cultures and two from batch cultures grown on chalcopyrite. It is expected that datasets of similar sizes will be generated after certain analyses, for example the trimming of the RNA reads. Thus, it might be necessary to remove some intermediate files after each step.

## Data organisation
The original, raw data is kept in the UPPMAX project folder. Other large files generated by the analyses will also be kept at UPPMAX. The smaller outputs, code, log files and so on will be kept in this GitHub repository, which is cloned at UPPMAX and my local computer. As we can see in Fig. 2, each analysis will have its own numeric code, which will be used in related files.   

![data_management](https://user-images.githubusercontent.com/60143046/77931800-f6df6b80-72ac-11ea-88fe-0bbe9177ee8c.png)

_**Fig. 2:** Data structure of the repository. Directories are represented in blue and files in yellow. The ellipses indicate that not all directories or files are included in the structure._

# Time plan

The initial, tentative time plan can be seen in Fig. 4. Some extra analyses might be conducted if time allows for it.

|     Week    | Tasks planned                                      |       Deadlines       |
|:-----------:|----------------------------------------------------|:---------------------:|
| 23-29/03    | Read and understand article, project plan          |                       |
| 30/03-05/04 | Finish project plan, Assembly (1.1, 1.2, 1.3)      | Project plan          |
| 06-12/04    | Annotation (1.4, 1.5) and Synteny (1.6)            |                       |
|  13-19/04   | RNAseq pre-processing and quality (2.1, 2.2, 2.3)  | Assembly + Annotation |
|  20-16/04   | Mapping and aligning (2.4)                         |                       |
| 27/04-03/05 | Read counting (2.5) and diff. expr. analysis (2.6) | Comparative genomics  |
| 04-10/05    | Differential expression analysis (2.6)             | RNA mapping           |
| 11-17/05    |                                                    |                       |
| 18-24/05    | Finish wiki and prepare presentation               |                       |
| 25-31/05    |                                                    | Final deadline        |

_**Table 4:** Initial time plan for the different tasks_

# References

Christel S, Herold M, Bellenberg S, Hajjami ME, Buetti-Dinh A, Pivkin IV, Sand W, Wilmes P, Poetsch A, Dopson M. 2018. Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilumT. Applied and Environmental Microbiology, doi 10.1128/AEM.02091-17.

Madigan MT, Martinko JM, Bender KS, Buckley DH, Stahl DA. 2014. Brock biology of microorganisms. 
