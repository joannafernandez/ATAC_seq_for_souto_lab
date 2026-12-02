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
---

## 🧪 TEST RUN TO CHECK INSTALLATION (personal linux)
Test run command for ATAC-seq nf-core pipeline is very similar to the cut&run pipeline 

> Dry run: 
```bash
conda activate nf-core

nextflow run nf-core/atacseq \
  -r 2.1.2 \
  -profile test,docker \
  --outdir test_atacseq
```

## 🧩 TEST RUN TO CHECK INSTALLATION (ARTEMIS)
make sure that we export to use a version of nf-core that is compatible with nf-core/cutandrun 3.2.2.

```bash
cd ~   # or wherever you like to run things

# Tell the launcher which NF version to use
export NXF_VER=24.10.6   # good stable version before the known incompatibility band

# sanity check
nextflow -version
```

Now, run the test!
```bash
nextflow run nf-core/atacseq \
    -profile test,singularity \
    --outdir /its/home/jf383/atac_test_output_nxf24106 \
    -w /mnt/nfs2/gdsc/jf383/work
```

