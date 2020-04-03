# Used software

| Software | Links | Run details |  Analysis       |
|:--------:|:-----:|:-----------:|:---------------:|
| Canu | [man](https://canu.readthedocs.io/en/latest/index.html) | UPPMAX v1.8 | Correction and trimming of PacBio reads, genome assembly |
| Circlator | [web](https://sanger-pathogens.github.io/circlator/) - [man](https://github.com/sanger-pathogens/circlator/wiki) | UPPMAX v1.5.5 | Circularisation of the assembly |
| Gepard| [web](http://cube.univie.ac.at/gepard) | Locally v1.40 | Assembly vs Reference dot plot |
| MUMmer| [man](http://mummer.sourceforge.net/manual/) | UPPMAX v3.23 | Assembly vs Reference dot plot |
| QUAST | [man](http://quast.sourceforge.net/docs/manual.html) | Locally v5.0.2 | Assembly evaluation |

# Analyses
## 1. Genome assembly

### Assembly
* **30/03/20**: Running **Canu** on PacBio raw reads for the assembly. 4 contigs were obtained. Two of them do not have enough coverage to be considered part of the genome. A third one has more coverage (`covStat=75.14`) but it is still very little compared to the last one (`covStat=5290.83`). This last contig has a sequence length of 2,563,357 nt, and it is suggested to be circular. 
* **03/04/20**: Running **QUAST**, **MUMmer** and **Gepard** to assess assembly quality, comparing the Canu contigs to the reference genome (assembled by Christel _et al._). The plot indicates a large translocation in the genome, and it is likely due to  and it doesn't start at the same spot as the reference genome.
* **03/04/20**: Running **Circlator** on the contigs.

### Annotation

### Synteny

## 2. Differential expression analysis