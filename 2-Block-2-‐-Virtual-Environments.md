Block 2 - Virtual Environments
---
### 🗾 Slide 1: Why Virtual Environments?
- Avoid dependency conflicts between projects
- Keep your global Python clean
- Reproducibility for yourself and others
- One project = one environment

---
### 🗾 Slide 2: Tools for Managing Environments
- Built-in: `venv` ✅ (recommended for beginners)
- Others: `virtualenv`, `pipenv`, `conda`, `poetry`
- Stick to `venv` unless you need extras

---
### 🗾 Slide 3: Creating an Environment
```bash
cd your_project_folder/
python -m venv .venv
```
📌 Convention: Name it `.venv` and keep it in your project folder

📁 Example:
```
my_project/
├── .venv/
├── main.py
└── requirements.txt
```

---
### 🗾 Slide 4: Activating the Environment
**🔹 Windows (cmd):**
```cmd
.venv\Scripts\activate
```
**🔹 PowerShell:**
```powershell
.venv\Scripts\Activate.ps1
```
**🔹 macOS/Linux:**
```bash
source .venv/bin/activate
```
🔁 Use `deactivate` to leave the environment

---
### 🗾 Slide 5: Installing Packages
```bash
pip install requests polars
```
✅ Packages are isolated inside `.venv`
✅ VS Code will auto-detect and use `.venv` (if inside workspace)

---
### 🗾 Slide 6: Saving and Reproducing Environments
```bash
pip freeze > requirements.txt
```
🧪 On a new machine:
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---
### 🗾 Slide 7: Using `.venv` in VS Code
- VS Code detects `.venv` automatically if it’s in your project root
- If not:
  - Open Command Palette → "Python: Select Interpreter"
  - Choose `.venv`
- Can set `python.defaultInterpreterPath` in `settings.json`

---
### 🗾 Slide 8: Where Packages Live
🧬 `.venv/` contains everything:
- Python binary
- Installed packages
- Scripts (e.g., `pip`, `ipython`)
- Site packages live in `.venv/lib/.../site-packages`

---
### 🗾 Slide 9: Common Problems
- ❌ Forgetting to activate env → installs globally
- ❌ Using different Python version
- ✅ Keep `.venv` out of Git (use `.gitignore`)
- ✅ Always check the terminal shows `(.venv)`

---
### 🗾 Slide 10: Hands-On Tasks
✅ Create a project folder
✅ Create a `.venv` with `python -m venv .venv`
✅ Activate the environment
✅ Install a package (e.g., `polars`)
✅ Freeze requirements
✅ Try using the environment from VS Code

