# Brainstorm: Compound Engineering Workflow Demo Notebook

**Date:** 2026-03-30
**Status:** Draft

## What We're Building

An interactive Jupyter notebook that teaches Noah (a lab colleague brand-new to AI coding tools) the full compound engineering workflow — Brainstorm, Plan, Work, Review, Compound — using an RNA-seq data plotting task in R as the running example.

The notebook is a linear, step-by-step walkthrough where Noah runs cells, executes Claude Code commands, and sees results in real time. It includes Windows-specific setup instructions and references a public RNA-seq dataset.

## Target Audience

- **Noah**: No prior experience with AI-assisted coding tools. Works in bioinformatics. Wants to use Claude Code for plotting RNA-seq data in R.
- Assume familiarity with R and basic command-line usage, but not with Claude Code, slash commands, or the compound engineering workflow.

## Why This Approach

**Single linear notebook** was chosen over multi-notebook or concept/practice splits because:
- Noah is brand new — one cohesive narrative reduces friction
- A single running example (RNA-seq plotting) ties all phases together naturally
- Interactive cells let him learn by doing rather than just reading

**RNA-seq plotting as the example** rather than a toy task because:
- Immediately relevant to Noah's actual work
- Demonstrates that Claude Code handles domain-specific tasks, not just generic software engineering
- More motivating for a first-time user

## Key Decisions

1. **Format:** Single Jupyter notebook, interactive walkthrough
2. **Example task:** Plot RNA-seq differential expression data in R (volcano plot, heatmap, PCA)
3. **Workflow coverage:** All 5 phases (Brainstorm → Plan → Work → Review → Compound)
4. **Setup included:** Windows-specific Claude Code installation and configuration
5. **Data source:** Bioconductor `airway` package (airway smooth muscle cell gene expression — small, well-documented, standard tutorial dataset)
6. **Platform:** Windows via WSL2 (recommended path)
7. **R package management:** Direct `install.packages()` / `BiocManager::install()` for simplicity
8. **Plots to generate:** Volcano plot, heatmap, PCA plot of differential expression results

## Notebook Outline

### Section 1: Setup (Windows)
- Install WSL2 on Windows
- Install Claude Code inside WSL2
- Configure API key
- Verify installation with a simple test command
- Install R and required packages via `install.packages()` / `BiocManager::install()` (ggplot2, DESeq2, pheatmap, airway)

### Section 2: Introduction to Compound Engineering
- What is the compound engineering workflow?
- Why structured phases matter (vs. ad-hoc prompting)
- Overview of the 5 phases with a diagram

### Section 3: Brainstorm Phase
- Explain what `/workflows:brainstorm` does
- Noah runs the brainstorm command for his RNA-seq plotting task
- Walk through the interactive Q&A process
- Show the resulting brainstorm document

### Section 4: Plan Phase
- Explain what `/workflows:plan` does
- Noah runs the plan command, which picks up the brainstorm doc
- Review the generated plan together
- Discuss how to refine a plan

### Section 5: Work Phase
- Explain what `/workflows:work` does
- Noah runs the work command to generate the R plotting code
- Watch Claude Code create files, install packages, iterate
- Review the generated R scripts

### Section 6: Review Phase
- Explain what `/workflows:review` does
- Noah runs the review command on the generated code
- Walk through the multi-agent review output
- Make any suggested fixes

### Section 7: Compound Phase
- Explain what `/workflows:compound` does
- Noah runs the compound command to document what was learned
- Review the solution document created in docs/solutions/
- Discuss how this helps the whole team long-term

### Section 8: Recap & Next Steps
- Summary of the full workflow
- Tips for using it on his own projects
- Links to further resources

## Resolved Questions

1. **Dataset:** Using Bioconductor `airway` package — small, well-documented, standard in R tutorials.
2. **R package management:** Using `install.packages()` / `BiocManager::install()` — simplest path, lowest friction for a beginner.
3. **Windows environment:** WSL2 recommended — best compatibility with Claude Code and R/Bioconductor ecosystem.
