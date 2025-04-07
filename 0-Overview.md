# 🧭 Overview: Python for Meteorological and Climate Data Analysis (8 Blocks)

## 🔰 Structure
- 8 sessions of 90 minutes each
- Hands-on, interactive
- Each session has ~10 slides and practical coding tasks
- Participants bring their own data; prepared examples are provided

---

## 🧱 [Block 1: Set Up an Integrated Python Development Environment](https://github.com/KADI-Consortium/Python-Data-Gym/wiki/1-Block-1-%E2%80%90-Python-Environment-Setup)
- Installing Python
- Choosing an IDE (VS Code, JupyterLab, PyCharm)
- Installing essential extensions
- Terminal basics & keyboard shortcuts
- Folder structure for projects
- Running scripts and notebooks
- Python REPL vs script vs notebook
- Hands-on: set up VS Code and run a Python script

---

## 🧱 [Block 2: Understand and Set Up Virtual Environments](https://github.com/KADI-Consortium/Python-Data-Gym/wiki/2-Block-2-%E2%80%90-Virtual-Environments)
- Why use virtual environments
- Creating and activating with `venv`
- Installing and freezing dependencies
- Reproducing environments
- Integration with VS Code
- Pip best practices
- Hands-on: set up `.venv` and install packages

---

## 🧱 [Block 3: Use Git to Version and Share Code](https://github.com/KADI-Consortium/Python-Data-Gym/wiki/3-Block-3-%E2%80%90-Git-and-Version-Control)
- Introduction to version control
- Git commands: `init`, `add`, `commit`, `push`
- Creating and using GitHub repositories
- Managing `.gitignore`
- Branching basics
- GitHub Copilot & ChatGPT for code suggestions
- Hands-on: version a project and push to GitHub

---

## 🧱 [Block 4: Access Remote Data (FTP, Internet, APIs)](https://github.com/KADI-Consortium/Python-Data-Gym/wiki/[0-Overview#-block-4-access-remote-data-ftp-internet-apis](https://github.com/KADI-Consortium/Python-Data-Gym/wiki/4-Block-4-%E2%80%90-Downloading-Data-&-Handling-of-Secrets)
- Sources of meteorological/climate data
- Downloading via `requests`, `urllib`, `ftplib`
- Authenticating with tokens/headers
- Handling zipped or large files
- Organizing downloads
- Tips for automation and reproducibility
- Hands-on: download a dataset from a public server
- Correct handling of secrets!!
---

## 🧱 [Block 5: Read and Concatenate Data Files](https://github.com/KADI-Consortium/Python-Data-Gym/wiki/5-Block-5-%E2%80%90-Reading-and-Concatenating-Data)
- File formats: CSV, JSON, Excel, NetCDF
- Reading with `polars`, `pandas`, `xarray`
- Scanning folders with `pathlib`, `glob`
- Concatenating multi-day/month/year data
- Handling missing or corrupt files
- Using Parquet/Feather for performance
- Hands-on: concatenate a set of daily CSVs

---

## 🧱 [Block 6: Analyze Data with Polars + Compute Statistics](https://github.com/KADI-Consortium/Python-Data-Gym/wiki/6-Block-6-%E2%80%90-Analyze-Data-with-Polars---Compute-Statistics)
- Polars vs pandas
- Data types and schema validation
- Filtering, slicing, sorting
- Grouping and aggregating
- Computing means, medians, percentiles
- Missing data strategies
- Hands-on: compute daily averages and trends

---

## 🧱 [Block 7: Visualization Basics + Simple Maps](https://github.com/KADI-Consortium/Python-Data-Gym/wiki/7-Block-7-%E2%80%90-Visualization-Basics-&-Simple-Maps)
- What makes a good climate plot?
- `matplotlib`, `seaborn`, `plotly` basics
- Time series, scatter plots, box plots
- Color scales, transparency, and labeling
- Basic mapping with `cartopy`, `geopandas`
- Hands-on: recreate a reference climate figure

---

## 🧱 [Block 8: Interactive Graphics + Secure Coding with ChatGPT](https://github.com/KADI-Consortium/Python-Data-Gym/wiki/8-Block-8-%E2%80%90-Interactive-Graphics-&-Secure-Coding-with-ChatGPT)
- Interactive plots with `plotly`, `altair`
- Embedding in dashboards
- Using sliders, tooltips, hover info
- Prompts for ChatGPT to write/repair code
- Ethics of using AI coding assistants
- 🔐 Dealing with secrets:
  - Avoiding hardcoded passwords
  - Using `.env` files and `dotenv`
  - GitHub secrets and environment variables
- Hands-on: make an interactive plot + use `.env` securely

