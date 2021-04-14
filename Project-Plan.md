In this course project I am going to be working on data from the paper: [Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”, by Thrash et al.](https://mbio.asm.org/content/8/5/e01017-17). Due to the size of the dataset, I am only working with a subset that is roughly one third of the original one.

The aims of the project are to determine the bacterioplankton lineages present in the Northern Gulf of Mexico “Dead Zone” using metagenomic data and the metabolic roles of these lineages using metatranscriptomic data.

## Workflow
![image](https://www.dropbox.com/s/1qa6jv6prcvpzrx/genome_analysis_workflow.png?raw=1)


## Analysis runtime estimations

| Analysis                    | Program      | Time   |
|-----------------------------|--------------|--------|
| Reads quality control       | FastQC       | 15 min |
| Reads trimming              | Trimmomatic  |        |
| Genome assembly             | Megahit      | 6 h    |
| Assembly quality control    | Quast        | 45 min |
| Binning                     | Metabat      | 30 min |
| Binning quality control     | CheckM       |        |
| Phylogenetic reconstruction | PhyloPhlan   | 6 h    |
| Annotation                  | Prokka       | 1 h    |
| RNA mapping                 | BWA          | 4-6 h  |
| Expression analysis         | HTSeq/DESeq2 |        |

## Data organization

The project in divided in 3 main folders:
* A code folder, where all the code used in the project is stored
* A results folder, where the outputs of the various tools are kept, divided into subfolders according to the step/program used
* A raw data folder, with links to the original data files

## Checkpoints

| Day   | Analysis                            | Done |
|-------|-------------------------------------|------|
| 6/4   | Project planning                    | x    |
| 15/4  | Assembly                            | x    |
| 20/4  | Binning                             |      |
| 28/4  | Bin quality assessment + annotation |      |
| 29/4  | RNA Mapping                         |      |
| 4/5   | Phylogeny                           |      |