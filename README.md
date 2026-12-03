# RP1B Task 2 - Variant Calling Pipeline

This repository contains my submission for RP1B Task 2.

## Repository Contents

### Code

- `Task_2_pt1_simulation.ipynb` -> Mutation and sequencing read simulation.
- `Task_2_pt1_variant_calling.ipynb` -> Variant calling and evaluation using bcftools.
- `Task_2_pt2_pipeline.ipynb` -> Combined variant calling pipeline using bcftools and Snippy.

### Results

- `results/report.md` -> Methods, results and discussion.

## Running the Code

The notebooks should be run in the following order:

1. Task_2_pt1_simulation.ipynb -> Requires Python 3.
2. Task_2_pt1_variant_calling.ipynb -> Requires Python 3, minimap2, samtools and bcftools.
3. Task_2_pt2_pipeline.ipynb -> Requires Python 3, minimap2, samtools, bcftools and Snippy.

## CLIMB Directory

The notebooks, input data and output files can be found at:

`/home/jovyan/shared-team/SL50188A/stephens_task2`

## AI Statement

I used ChatGPT to learn how to format VCF and FASTQ files and use Git and GitHub, as well as to help me write and troubleshoot sections of Python code when I was unsure of the syntax. The overall workflow was designed by me. I checked the suggested code by running it, reviewing the outputs and adjusting where necessary. I take responsibility for the submitted code, analysis and report.