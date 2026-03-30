---
title: "feat: Compound Engineering Workflow Demo Notebook"
type: feat
date: 2026-03-30
---

# feat: Compound Engineering Workflow Demo Notebook

## Overview

Create an interactive Jupyter notebook that teaches Noah — a bioinformatics researcher brand-new to AI coding tools — the full compound engineering workflow (Brainstorm, Plan, Work, Review, Compound) using an RNA-seq data plotting task in R as the running example.

The notebook serves as a **guided reference** with markdown instructions and verification code cells. Noah runs Claude Code interactively in a separate WSL2 terminal alongside the notebook. Each workflow phase has: an explanation, terminal instructions, example output screenshots, and a verification cell to confirm the phase completed successfully.

**Brainstorm document:** `docs/brainstorms/2026-03-30-compound-workflow-demo-brainstorm.md`

## Problem Statement / Motivation

Noah wants to use Claude Code for his bioinformatics work (plotting RNA-seq data in R) but has zero experience with AI coding tools. Ad-hoc "just try it" onboarding leads to confusion and wasted time. A structured walkthrough that uses his actual domain (RNA-seq) as the example makes the learning immediately relevant and builds confidence that Claude Code can handle scientific computing tasks — not just web development.

## Proposed Solution

A single Jupyter notebook (`notebooks/compound-workflow-demo.ipynb`) with 9 sections:

### Section 0: Prerequisites & Overview
- **Markdown cells:** Windows version requirements (Windows 10 19041+ or Windows 11), internet access needed throughout, approximate time (~2 hours total), Anthropic API account requirements
- **Audience framing:** "By the end, you'll have generated publication-ready RNA-seq plots using a structured AI workflow"

### Section 1: Setup (Windows/WSL2)
- **Markdown cells:** Step-by-step WSL2 installation (Ubuntu 22.04), reboot note, Claude Code installation inside WSL2, API key configuration, R installation from CRAN repo, system dependencies for Bioconductor (`apt install libcurl4-openssl-dev libxml2-dev libssl-dev`), R package installation (`BiocManager::install()`)
- **Code cells (verification):**
  - `!wsl --list --verbose` — verify WSL2 is running
  - `!wsl -e which claude` — verify Claude Code installed
  - `!wsl -e Rscript -e "library(DESeq2); library(airway); cat('All packages loaded successfully\n')"` — verify R packages
- **Troubleshooting callouts:** BIOS virtualization not enabled, R version too old, DESeq2 compilation failures (missing system libs)
- **Estimated time:** 30-45 minutes

### Section 2: What is Compound Engineering?
- **Markdown cells:** Explain the 5-phase workflow, why structured phases beat ad-hoc prompting, ASCII/mermaid diagram of the flow
- **Mini hands-on element:** Noah opens Claude Code in WSL2 terminal for the first time, types a simple prompt ("What is DESeq2?") to see it respond — builds confidence before diving into workflows
- **Estimated time:** 10 minutes

### Section 3: Brainstorm Phase (`/workflows:brainstorm`)
- **Markdown cells:** What brainstorming does, why it matters (defines WHAT to build), what to expect from the interactive Q&A
- **Terminal instructions:** Open Claude Code, run `/workflows:brainstorm`, describe the RNA-seq plotting task
- **Example output:** Show what a brainstorm session looks like (open-ended — Noah's answers will vary) with screenshots or sample Q&A transcript showing one possible run
- **Code cell (verification):** `!wsl -e ls docs/brainstorms/*.md` — confirm brainstorm doc was created
- **Checkpoint:** "Open your brainstorm file and verify it mentions the plots you want (volcano, heatmap, PCA)"
- **Estimated time:** 10-15 minutes

### Section 4: Plan Phase (`/workflows:plan`)
- **Markdown cells:** What planning does, how it auto-detects the brainstorm doc, what a plan contains
- **Terminal instructions:** Run `/workflows:plan` (or `/workflows:plan docs/brainstorms/<your-file>.md`)
- **Example output:** Sample plan structure showing sections Noah should expect
- **Code cell (verification):** `!wsl -e ls docs/plans/*.md` — confirm plan doc was created
- **Checkpoint:** "Your plan should include tasks for creating R scripts, loading the airway dataset, and generating each plot type"
- **Discussion:** How to refine a plan (ask for changes, re-run, use `/deepen-plan`)
- **Estimated time:** 10-15 minutes

### Section 5: Work Phase (`/workflows:work`)
- **Markdown cells:** What the work phase does, how it reads the plan and generates code, what files to expect
- **Terminal instructions:** Run `/workflows:work` (or `/workflows:work docs/plans/<your-file>.md`)
- **Example output:** Show what Claude Code looks like while generating files (creating R scripts, installing packages)
- **Code cell (verification):** `!wsl -e ls *.R` or `!wsl -e find . -name "*.R"` — confirm R scripts were created
- **Estimated time:** 15-20 minutes

### Section 5.5: Run the Plots (The Payoff)
- **Markdown cells:** "Now let's see the results! Run the generated R scripts to produce your plots."
- **Terminal instructions:** `Rscript <generated-script>.R` inside WSL2
- **Code cell:** `!wsl -e Rscript <script>.R` — execute the R code
- **Viewing plots:** Instructions for viewing generated PNG/PDF files from WSL2 on Windows (explorer.exe, wslview, or copy to `/mnt/c/Users/<name>/Desktop/`)
- **Checkpoint:** "You should now see a volcano plot, heatmap, and PCA plot of the airway dataset"
- **This is the motivational peak of the notebook** — Noah sees real results from his domain
- **Estimated time:** 5-10 minutes

### Section 6: Review Phase (`/workflows:review`)
- **Markdown cells:** What the review does, multi-agent analysis explained, types of feedback to expect
- **Terminal instructions:** Run `/workflows:review`
- **Example output:** Sample review feedback (code quality, R best practices, plot improvements)
- **Code cell (verification):** Observe review output in terminal; optionally re-run plots after fixes
- **Discussion:** When to accept suggestions vs. when to skip
- **Estimated time:** 10-15 minutes

### Section 7: Compound Phase (`/workflows:compound`)
- **Markdown cells:** What compounding does, why documenting solutions matters for the team, how `docs/solutions/` works
- **Terminal instructions:** Run `/workflows:compound`
- **Code cell (verification):** `!wsl -e ls docs/solutions/*.md` — confirm solution doc was created
- **Discussion:** How this helps future work — next time you or a teammate needs RNA-seq plots, Claude Code can reference this solution
- **Estimated time:** 5-10 minutes

### Section 8: Recap & Next Steps
- **Markdown cells:** Summary of the full workflow, diagram recap
- **Tips:** When to use compound engineering vs. simple prompting, how to adapt to different tasks (e.g., "try this with your own dataset"), common mistakes to avoid
- **Resources:** Links to Claude Code docs, compound engineering reference, Bioconductor documentation
- **Call to action:** "Try running the full workflow on a different analysis task from your own research"

## Technical Considerations

### Architecture
- **Notebook kernel:** Python or bash kernel. Cells use `!wsl -e ...` to invoke commands inside WSL2, or if Noah runs Jupyter inside WSL2 directly, plain `!` shell commands
- **Notebook runs on Windows, Claude Code runs in WSL2** — verification cells bridge the gap
- **Alternative:** If Noah runs Jupyter inside WSL2 (via `jupyter notebook --no-browser` + port forwarding), cells can use plain `!` commands. The notebook should document both paths.

### Key Dependencies
- Windows 10 (build 19041+) or Windows 11
- WSL2 with Ubuntu 22.04/24.04
- Claude Code CLI (latest)
- Anthropic API key (with sufficient usage allowance)
- R 4.3+ with: DESeq2, airway, ggplot2, pheatmap, ggrepel, EnhancedVolcano
- System libs: libcurl4-openssl-dev, libxml2-dev, libssl-dev, libfontconfig1-dev, libharfbuzz-dev, libfribidi-dev

### Git Requirement
- Noah must `git init` his project directory before running workflow commands
- Add this to Section 1 setup steps

### Performance
- DESeq2 installation compiles from source (~10-15 min on typical hardware)
- Each workflow phase makes API calls — total notebook run costs roughly $2-5 in API usage depending on conversation length
- Working in WSL2-native paths (not `/mnt/c/`) avoids filesystem performance penalty

## Acceptance Criteria

- [x] Notebook opens and renders correctly in Jupyter (both classic and JupyterLab)
- [x] Section 0 clearly states all prerequisites (Windows version, internet, API account, time estimate)
- [x] Section 1 setup instructions work on a fresh Windows 11 + WSL2 Ubuntu 22.04 machine
- [x] All verification code cells produce meaningful pass/fail output
- [x] Each workflow phase section has: explanation, terminal instructions, example output, verification cell, and checkpoint
- [x] Section 5.5 results in viewable RNA-seq plots (volcano, heatmap, PCA)
- [x] Troubleshooting callouts cover the top 3 failure modes per section
- [x] Notebook includes time estimates per section (~2 hours total)
- [x] A user with R experience but no Claude Code experience can complete the notebook end-to-end

## Success Metrics

- Noah completes the full notebook without needing external help beyond the notebook itself
- Noah can describe what each of the 5 workflow phases does and when to use it
- Noah successfully generates RNA-seq plots using the workflow
- Noah feels confident enough to try the workflow on his own research task

## Dependencies & Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| DESeq2 compilation fails on WSL2 | Medium | High (blocks setup) | Document exact system deps; provide pre-compiled binary fallback via conda |
| Claude Code slash commands change syntax | Low | Medium | Pin to a Claude Code version in setup; note "if commands differ, check docs" |
| API costs surprise Noah | Medium | Low | State approximate cost upfront in prerequisites |
| Brainstorm Q&A produces unexpected output | High | Medium | Show example transcript; add checkpoints; frame downstream sections as "your results will look similar to..." |
| WSL2 not available (old Windows / corporate policy) | Low | High | Mention as hard prerequisite; no fallback |
| Jupyter kernel confusion (Python vs bash vs R) | Medium | Medium | Explicitly state which kernel to use; provide kernel installation instructions |

## References & Research

- Brainstorm: `docs/brainstorms/2026-03-30-compound-workflow-demo-brainstorm.md`
- Bioconductor airway package: https://bioconductor.org/packages/airway/
- DESeq2 vignette: https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html
- WSL2 installation docs: https://learn.microsoft.com/en-us/windows/wsl/install
- Claude Code documentation: https://docs.anthropic.com/en/docs/claude-code

## File Structure

```
show_noah_compound_engineering/
  CLAUDE.md                          # Project conventions (created in setup)
  notebooks/
    compound-workflow-demo.ipynb     # The main deliverable
  docs/
    brainstorms/                     # Created during brainstorm phase
    plans/                           # Created during plan phase
    solutions/                       # Created during compound phase
```

## MVP

### `notebooks/compound-workflow-demo.ipynb`

The notebook contains ~30-40 cells total:
- ~20 markdown cells (explanations, instructions, checkpoints)
- ~10 code cells (verification commands)
- Organized into 9 sections as described above

Each section follows this repeating pattern:

```
[Markdown] What this phase does & why
[Markdown] Terminal instructions (what to type in WSL2)
[Markdown] Example output / screenshot placeholder
[Code]     Verification cell (!wsl -e ls ... or similar)
[Markdown] Checkpoint: "Verify you see X before continuing"
```
