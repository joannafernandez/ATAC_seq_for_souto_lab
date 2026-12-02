# 🧪🗒 Formatting sample sheets for nf-core ATAC-seq

This is the most common error point when running the pipeline, so it always worth it to pay attention when formating the sample sheet

Guidelines from the original authors are here: 
> https://nf-co.re/cutandrun/3.2.2/docs/usage/

Here's a few common hiccup points
1. Sample sheets much be in csv format
2. Sample sheets must not contain empty spaces
3. Verify all the file paths (even a missing / will crash the pipeline!)
4. As with all things code, the sample sheet is case sensitive

   
## Mnimal format
### personal Linux and HPC
> Be sure to adjust file paths to match actual locations of the fastq files 
<img width="1042" height="150" alt="image" src="https://github.com/user-attachments/assets/2950c0e0-8a0d-4b70-8ac7-1d8ad1d5eeb2" />

🟡 Highlighted in yellow is the column names, these **must remain unchanged**

🟢 Highlighted in green are the sample samples, output from the pipeline will be "groupname"_R"replicate"_"filetype..."

🟩 When dealing with multiple replicates, group names must match between replicates

🔵 Highlighted in blue is the path to the read 1 fastq.gz file

🟣 Highlighted in purple is the path to the read 2 fastq.gz file

🟠 Critically, highlighted in orange is the replicate group

🔸 This is important only if processing multiple replicates in one run, as this automatically generates grouped average files 
