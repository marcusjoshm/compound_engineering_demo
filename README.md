# Compound Engineering Workflow Demo

A hands-on Jupyter notebook that teaches the compound engineering workflow using RNA-seq data visualization in R as a running example.

## What You'll Learn

The notebook walks through all 5 phases of the compound engineering workflow:

1. **Brainstorm** - Define what to build through guided Q&A
2. **Plan** - Generate a detailed implementation plan
3. **Work** - Claude Code writes the R scripts
4. **Review** - Multi-agent code review
5. **Compound** - Document learnings for future reference

By the end, you'll have publication-quality volcano plots, heatmaps, and PCA plots from the Bioconductor `airway` dataset.

## Prerequisites

- Windows 10 (build 19041+) or Windows 11
- Internet access
- An Anthropic API key ([console.anthropic.com](https://console.anthropic.com))
- Basic R familiarity

## Setup (Windows)

### 1. Install WSL2

Open **PowerShell as Administrator** and run:

```powershell
wsl --install
```

Restart your computer when prompted. After restarting, Ubuntu will open and ask you to create a username and password.

### 2. Install Git (inside WSL2)

Open the **Ubuntu** terminal and run:

```bash
sudo apt-get update
sudo apt-get install -y git
```

### 3. Clone This Repo

```bash
cd ~
git clone https://github.com/YOUR_USERNAME/show_noah_compound_engineering.git
cd show_noah_compound_engineering
```

### 4. Install Claude Code

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
npm install -g @anthropic-ai/claude-code
```

Set your API key:

```bash
export ANTHROPIC_API_KEY="sk-ant-your-key-here"
echo 'export ANTHROPIC_API_KEY="sk-ant-your-key-here"' >> ~/.bashrc
```

### 5. Install R and Bioconductor Packages

```bash
sudo apt-get install -y r-base r-base-dev \
    libcurl4-openssl-dev libxml2-dev libssl-dev \
    libfontconfig1-dev libharfbuzz-dev libfribidi-dev \
    libfreetype6-dev libpng-dev libtiff5-dev libjpeg-dev
```

Then install the R packages:

```bash
Rscript -e '
install.packages("BiocManager", repos = "https://cloud.r-project.org")
BiocManager::install(c("DESeq2", "airway", "EnhancedVolcano"))
install.packages(c("ggplot2", "pheatmap", "ggrepel"), repos = "https://cloud.r-project.org")
'
```

This takes 10-15 minutes while packages compile.

### 6. Install Jupyter

```bash
sudo apt-get install -y python3 python3-pip
pip3 install jupyter
```

## Running the Notebook

From inside WSL2:

```bash
cd ~/show_noah_compound_engineering
jupyter notebook --no-browser
```

Jupyter will print a URL like `http://localhost:8888/tree?token=abc123`. Open that URL in your Windows browser (Edge, Chrome, etc.).

Navigate to `notebooks/compound-workflow-demo.ipynb` and start working through it.

**Tip:** Keep a second Ubuntu terminal open side-by-side for running Claude Code commands. The notebook tells you what to type and when.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `wsl --install` fails | Enable virtualization in BIOS (Intel VT-x or AMD-V) |
| `npm install -g` permission error | Use `sudo npm install -g @anthropic-ai/claude-code` |
| DESeq2 won't compile | Reinstall system deps: `sudo apt-get install -y libcurl4-openssl-dev libxml2-dev libssl-dev` |
| Jupyter URL won't open | Copy the full URL including the `?token=` part |
| Commands in notebook fail | If running Jupyter inside WSL2, remove the `wsl -e` prefix from code cells |

## Estimated Time

- Setup: 30-45 minutes
- Notebook walkthrough: ~75 minutes
- **Total: ~2 hours**

## Estimated Cost

Running through all 5 workflow phases costs roughly $2-5 in Anthropic API usage.
