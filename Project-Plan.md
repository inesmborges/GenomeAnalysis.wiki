In this course project I am going to be working on data from the paper: [Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”, by Thrash et al.](https://mbio.asm.org/content/8/5/e01017-17)

The aims of the project are to determine the bacterioplankton lineages present in the Northern Gulf of Mexico “Dead Zone” using metagenomic data and the metabolic roles of these lineages using metatranscriptomic data.

## Pipeline

| Analysis                    | Program     | Time   |
|-----------------------------|-------------|--------|
| Reads quality control       | FastQC      | 15 min |
| Reads trimming              | Trimmomatic |        |
| Reads quality control       | FastQC      | 15 min |
| Genome assembly             | Megahit     | 6 h    |
| Assembly quality control    | Quast       | 45 min |
| Binning                     | Metabat     | 30 min |
| Binning quality control     | CheckM      |        |
| Phylogenetic reconstruction | PhyloPhlan  | 6 h    |
| Functional annotation       | BWA         | 4-6 h  |

## Checkpoints

| Day   | Analysis                            | Done |
|-------|-------------------------------------|------|
| 6/4   | Project planning                    | x    |
| 15/4  | Assembly                            |      |
| 20/4  | Binning                             |      |
| 28/4  | Bin quality assessment + annotation |      |
| 29/4  | RNA Mapping                         |      |
| 4/5   | Phylogeny                           |      |