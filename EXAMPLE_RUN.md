# 🥷🧬 ATAC-seq Analysis Pipeline for Soutoglou Laboratory
# Example Run

This README includes the bash commands used to run nfcore ATAC-seq analysis pipeline from a personal linux with docker configuration
This **will only work if** docker and nextflow are correctly installed as described in SETUP.md from the cut&RUN repo

---
## 📚 Documentation for nf-core ATAC-seq
> ⚠️ it is important to familiariese yourself with all the documentation

- **nf-core pipeline introduction** —
  https://nf-co.re/atacseq/2.1.2/

- **nf-core cutandrun 3.2.2 usage** —
  https://nf-co.re/atacseq/2.1.2/docs/usage/

- **nf-core cutandrun 3.2.2 parameters** —
  https://nf-co.re/atacseq/2.1.2/parameters/

---
## 🤓 If it is your first time running the pipeline:
> Test run: 
```bash
conda activate nf-core

nextflow run nf-core/atacseq \
  -r 2.1.2 \
  -profile test,docker \
  --outdir test_atacseq
```

Otherwise, proceed: 

---
## 🛠 Minimal workflow
> 1️⃣ activate conda env
```bash
conda activate nfcore
```

> 2️⃣ clear space for new run
```bash
df -h
rm -rf ~/Desktop/work
nextflow clean -f
docker system prune -a
df -h
```

> 4️⃣ verify no unknown characters in samplesheet.csv
```bash
#copies samplesheet from ssd to home directory
cp /media/bafj7/Jo3/Sonly_samplesheet.csv  ~/samplesheet.csv
head -n 1 ~/samplesheet.csv | hexdump -C
sed -i '1s/^\xEF\xBB\xBF//' ~/samplesheet.csv
head -n 1 ~/samplesheet.csv | hexdump -C
```
> 3️⃣ Generate sample sheet
> note that this follows the same "vibe" for cut&run sample sheets, but the structure is different
```bash
sample,fastq_1,fastq_2,replicate
```

> 5️⃣ run pipeline
ensure that output directory exists before run
```bash
nextflow run nf-core/atacseq -r 2.1.2 -profile docker \
  --input ~/atac_samplesheet.csv \
  --genome hg38 \
  --read_length 150 \
  --outdir /media/bafj7/jo5/atac/atacseq_results \
  --work-dir ~/nf_work \
  --save_reference \
  --save_trimmed \
  --max_memory '24.GB' \
  --max_cpus 8 \
  --cores 30 \
  -with-report atacseq_report.html \
  -with-trace atacseq_trace.txt \
  -with-timeline atacseq_timeline.html \
  -with-dag atacseq_dag.png

```
