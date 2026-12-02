# ⚔️ ATAC-seq Analysis Pipeline — Soutoglou Laboratory 
Using nf-core atac-seq v 2.1.2 🧬🍏 
https://nf-co.re/atacseq/2.1.2/

> The nf-core framework for community-curated bioinformatics pipelines.
> Philip Ewels, Alexander Peltzer, Sven Fillinger, Harshil Patel, Johannes Alneberg, Andreas Wilm, Maxime Ulysse Garcia, Paolo Di Tommaso & Sven Nahnsen.
> Nat Biotechnol. 2020 Feb 13. doi: 10.1038/s41587-020-0439-x.
>

> disclaimer: Portions of this analysis were developed with assistance from ChatGPT (GPT-5 & GPT-4), a large language model created by OpenAI.
Model: ChatGPT (GPT-5 & GPT-4). Accessed: March 2026.

_Please note there are instructions here for running the pipeline on a **personal linux** as well as the **HPC/HRC at Sussex** though the HPC configuration is currently untested_

---
### ATAC-seq libraries were generated with the commercial Active Motif ATAC-seq kit
> https://www.activemotif.com/catalog/1301/atac-seq-kit?srsltid=AY6E963lEFQWIfFVMBn39xaAGFktfkSrWx0P4x0bASHlP9TU8eusWwKD
> cat no. 53150 or 53156
>
> At the moment, we also include spike-in nuclei (Active Motif cat no. 53154) in our workflow, though polished spike-normalisation kits have not yet been added to this repository


## Repository contents
---
### 🧪🗒  how_to_ATAC_samplesheet.md
Critical info on how to format your sample sheet to work with nf-core! 

Please alsorefer to the original documentation for more information.

---


### 🛠 SETUP.md
includes links to .md files on the required software, installations steps, and nfcore set up testing
>
> This includes instructions for links to both personal linux and ARTEMIS configurations
> Access to UoS HPC/HRC must be granted by ITS
> 
> Users can learn and access this and subsequent step without basespace and NextSeq1000 training

---

### 🍏 EXAMPLE_RUN.md
Please refer to links to original documentation. 
This .md includes commands to run the pipeline from personal linux, 
> for information on uploading files to the Artemis workspace and example HPC C&R runs, refer to the HPC_EXAMPLE_RUN.md file located in the CUT&RUN Soutoglou lab repo
> https://github.com/joannafernandez/cut-run_for_soutoglou_laboratory
>
> specific ATAC-seq .md for Artemis is currently undergoing testing (12/26)

---

### ✨ Extra useful files
> For basespace navigation information, HPC cheat sheet, and custom shell scripts, additionally refer to https://github.com/joannafernandez/cut-run_for_soutoglou_laboratory

