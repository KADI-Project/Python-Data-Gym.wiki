---
### 🗾 Slide 1: Why Use Virtual Environments?

**Problem:**
- Conflicting library versions across projects
- Global package pollution

**Solution:**
- Virtual environments isolate dependencies for each project

**Benefits:**
- Keep your global Python clean
- Avoid version conflicts
- Easily reproduce environments

---

### 🗾 Slide 2: Recommended Tool – `venv` (Built-in)

- Since Python 3.3+, `venv` is built-in and the go-to solution
- Works across OSes, no need to install anything

**Other tools (for advanced users):**
- `virtualenv` (adds extras, legacy support)
- `pipenv`, `poetry` (higher-level tools, optional)

🟩 For beginners: **Stick with `venv`**

---

### 🗾 Slide 3: Creating a Virtual Environment

```bash
# Step 1: Navigate to your project folder
cd my_project/

# Step 2: Create the environment
python -m venv .venv
```

📆 Best practice: name it `.venv` and keep it in your project folder  
📁 Project structure:
```
my_project/
├── .venv/
├── script.py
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

🟡 You’ll see `(.venv)` in your terminal → Environment is active  
🔴 Run `deactivate` to exit

---

### 🗾 Slide 5: Using the Environment

```bash
# Install packages inside the virtual environment
pip install requests pandas

# Save installed packages
pip freeze > requirements.txt

# Recreate env elsewhere
pip install -r requirements.txt
```

📌 IDE Tip: Most editors (e.g., VS Code) detect `.venv` and use it automatically  
💡 Keep `requirements.txt` under version control

