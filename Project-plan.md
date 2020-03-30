# Aim
_Leptospirillum ferriphilum_ is a chemolithoautotrophic acidophile, a bacteria that lives in acidic, metal-rich environments with mild temperatures. This bacteria is an iron oxidizer, which means that  

What is the aim of your project? What question(s) do you want to answer with your
research?
two types of _L. ferriphilum_ cultures. 

# Methods
To fulfill the aim of the project, two different analyses will be performed. The first one is a _de novo_ genome assembly and annotation, which makes use of genomic data from long-read whole-genome sequencing using PacBio. The fully assembled genome will also be used to infer synteny with a closely-related species. The second analysis is a differential expression analysis, which makes use of paired reads from RNAseq data for the two types of _L. ferriphilum_ cultures. 

## Genome assembly
|      | Analysis            |   Software   | Expected running time |
|:----:|---------------------|:------------:|-----------------------|
|  1.1 | Genome assembly     | Canu         | ~ 11.5h (2 cores)     |
| 1.2  | Assembly evaluation |  Quast       | < 15min (1 core)      |
|  1.3 | Assembly evaluation | MUMmerplot   | < 5min (1 core)       |
| 1.4  | Annotation          | Prokka       | < 5min (2 cores)      |
| 1.5  | Annotation          | eggNOGmapper | ~ 1h (HMM algorithm)  |
| 1.6  | Synteny comparison* | blastn       |                       |

Synteny comparison might be performed by other software.

## Differential expression analysis
|       | Analysis                         |       Software      | Expected running time               |
|:-----:|----------------------------------|:-------------------:|-------------------------------------|
|   2.1 | Reads pre-processing             | Trimmomatic         | ~ 15min per file, 5 files (2 cores) |
| 2.2   |  Mapping Aligning to assembly    |  BWA SAMtools       | ~ 5h (2 cores)                      |
| 2.3   | Read counting                    | HTSeq               | ~ 8h                                |
| 2.4   | Differential expression analysis | Deseq 2 (R library) |                                     |

There might be some reads quality check needed before and/or after trimming, which would be performed by FastQC.


## Extra analyses
Additional analyses might be conducted if time allows for it.

# Workflow


![projectplanning](https://user-images.githubusercontent.com/60143046/77852774-b7e3e400-71e0-11ea-9bce-7870557f8f0f.png)

_**Fig. 1:** Input/output workflow diagram. The purple boxes represent actions and the yellow ones visualisation, with the corresponding software in parentheses. The blue box represents one software conducting multiple steps. The text outside of boxes represents the data used for the analyses and its format._

# Data and data management

 What types of data will you be handling? How much space do you need in order to
store the data? (You might not know that in advance, but pay attention to this as you
work and manage your available space!)


 How will you organize your data? (see “Project Organization”)


# Time plan


