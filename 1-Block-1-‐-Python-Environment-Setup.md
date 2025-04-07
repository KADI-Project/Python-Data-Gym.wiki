# Block 1 - Python Environment Setup
---
### 🗾 Slide 1: Welcome & Objectives
- Set up a Python development environment for data analysis
- Understand tools: Python, VS Code, terminal, extensions
- Run your first script or notebook

---
### 🗾 Slide 2: What is Python and Why Use It?
- General-purpose programming language
- Strong ecosystem for science & data
- Great libraries: NumPy, Polars, Matplotlib, etc.
- Strong community and support

---
### 🗾 Slide 3: Installing Python
- Recommended: [https://www.python.org/](https://www.python.org)
- Choose version 3.10 or later
- Windows: tick “Add Python to PATH”
- Verify with `python --version`

---
### 🗾 Slide 4: Choosing an IDE
- IDE = Integrated Development Environment
- Top options:
  - VS Code ✅ (recommended)
  - PyCharm
  - JupyterLab
- We'll focus on **VS Code**

---
### 🗾 Slide 5: Installing VS Code
- Download from [https://code.visualstudio.com/](https://code.visualstudio.com)
- Install Python extension (by Microsoft)
- Optional: Git, Jupyter, Pylance extensions
- Set default interpreter via Command Palette

---
### 🗾 Slide 6: Terminal and Shortcuts
- Terminal = run Python, install packages, run scripts
- Open terminal: ``Ctrl + ` `` (backtick)
- Common commands:
  - `python` — run interactive interpreter
  - `python script.py` — run script
  - `pip install ...`

---
### 🗾 Slide 7: Folder Structure
📁 Recommended:
```
project_name/
├── .venv/
├── data/
├── notebooks/
├── scripts/
├── requirements.txt
└── README.md
```

---
### 🗾 Slide 8: Script vs Notebook
- `.py` file = script, runs top to bottom
- `.ipynb` = notebook, great for exploration
- In VS Code: use "Run Cell" for interactive work
- Both are valid: choose based on your task

---
### 🗾 Slide 9: Running Your First Code
```python
# hello.py
print("Hello, climate data world!")
```
- Save as `hello.py`
- Run from terminal: `python hello.py`
- Or: run line-by-line in notebook

---
### 🗾 Slide 10: Hands-On Tasks
✅ Install Python & VS Code
✅ Install extensions (Python, Jupyter)
✅ Create your first folder & file
✅ Run a Python script or notebook
✅ Bonus: try installing a package with `pip`