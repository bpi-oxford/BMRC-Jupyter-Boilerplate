# BMRC Jupyter Boilerplate

A template repository for running Jupyter Lab on BMRC (Biomedical Research Computing) cluster with VSCode integration.

## What is This?

This is a boilerplate/template for quickly setting up Jupyter Lab environments on the BMRC cluster at Oxford. It uses [pixi](https://pixi.sh) for fast, reproducible Python environment management and provides a streamlined workflow for connecting VSCode to Jupyter running on compute nodes.

## Getting Started as GitHub Template

1. **Create your own repository from this template:**
   - Click the green "Use this template" button on GitHub
   - Choose "Create a new repository"
   - Name your project (e.g., `my-research-project`)
   - Clone your new repository to BMRC:
     ```bash
     git clone https://github.com/YOUR_USERNAME/YOUR_PROJECT_NAME.git
     cd YOUR_PROJECT_NAME
     ```

2. **Customize for your project:**
   - Edit `pixi.toml`: Update project name and add your required packages
   - Edit `README.md`: Update with your project-specific information
   - Add your notebooks to the `notebooks/` directory

## Environment Setup

### 1. Install Pixi (First Time Only)

If you haven't installed pixi on BMRC yet:

```bash
curl -fsSL https://pixi.sh/install.sh | bash
source ~/.bashrc  # or restart your shell
```

### 2. Install Project Environment

In your project directory on head node:

```bash
pixi install
```

This creates an isolated environment with all dependencies.

## Usage Workflow

### Step 1: Connect VSCode to BMRC

1. Install the "Remote - SSH" extension in VSCode
2. Press `Cmd/Ctrl + Shift + P` → "Remote-SSH: Connect to Host"
3. Enter: `<your-username>@<clusterx>.bmrc.ox.ac.uk`, modify the `<>` terms accordingly.
4. Open your project folder in VSCode

### Step 2: Start Interactive Session

In VSCode's integrated terminal on BMRC:

```bash
# Request an interactive compute node
srun -p short --pty bash

# Or use partitions with gpu resources:
srun -p gpu_short --gres=gpu:1 --pty bash
```

### Step 3: Start Jupyter Lab

Once on the compute node:

```bash
pixi run jupyter
```

Jupyter will start and display a URL like:
```
http:///compe084.hpc.in.bmrc.ox.ac.uk:8888/lab?token=abc123...
```

**Note the hostname (e.g., `compe084`) and port (e.g., `8888`).**

### Step 4: Open Jupyter Notebook in VSCode
1. Open a Jupyter notebook, e.g. [./notebooks/hello.ipynb](./notebooks/hello.ipynb)
2. In top right of the notebook, press `Select Kernel`, choose `Existing Jupyter Server...`
3. Paste the Jupyter URL and select the environment to run.

You're ready to code! 🎉