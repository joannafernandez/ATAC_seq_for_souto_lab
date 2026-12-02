# 🧬 ATAC-seq Analysis Pipeline — Soutoglou Laboratory 

## SET UP NEXTFLOW FOR NF-CORE PIPELINES

This README directs you to the required software, links to installation steps, and pipeline commands to dry run the pipeline used for ATAC-seq analysis in the Soutoglou Laboratory.

---

### 🛋️ FOR PERSONAL LINUX SET-UP (Tony Carr's computer)
Follow the link to the CUT&RUN repository for the Soutoglou lab for installation instructions
> https://github.com/joannafernandez/cut-run_for_soutoglou_laboratory/blob/main/SETUP.md

### 🏹 FOR ARTEMIS SET-UP (University of Sussex HPC)
Follow the link to the CUT&RUN repository for the Soutoglou lab for HPC installation instruction
> https://github.com/joannafernandez/cut-run_for_soutoglou_laboratory/blob/main/HPC_SETUP.md

---

## 🧪 TEST RUN TO CHECK INSTALLATION 
Test run command for ATAC-seq nf-core pipeline is very similar to the cut&run pipeline 

> Dry run: 
```bash
conda activate nf-core

nextflow run nf-core/atacseq \
  -r 2.1.2 \
  -profile test,docker \
  --outdir test_atacseq
```

