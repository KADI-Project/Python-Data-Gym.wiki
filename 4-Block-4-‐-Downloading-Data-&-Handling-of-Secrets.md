# Block 4 - Downloading Data & Handling of Secrets

## 4a Downloading Data
---
### 🗾 Slide 1: Overview – Getting Your Data
- Climate/meteorological data often stored online
- Learn to access data via:
  - HTTP(S)
  - FTP
  - APIs
  - Direct file links

---
### 🗾 Slide 2: Using `requests` to Download Files
```python
import requests
url = "https://example.com/data.csv"
r = requests.get(url)
with open("data.csv", "wb") as f:
    f.write(r.content)
```
✅ Good for direct downloads

---
### 🗾 Slide 3: Using `urllib` (Built-in)
```python
from urllib.request import urlretrieve
urlretrieve("https://example.com/data.csv", "data.csv")
```
✅ Simple and reliable for static files

---
### 🗾 Slide 4: Downloading from FTP
```python
from ftplib import FTP
ftp = FTP("ftp.example.org")
ftp.login()
ftp.cwd("/path/to/files")
with open("file.dat", "wb") as f:
    ftp.retrbinary("RETR file.dat", f.write)
ftp.quit()
```
✅ Still common in weather and satellite data portals

---
### 🗾 Slide 5: Authenticating Requests
```python
from requests.auth import HTTPBasicAuth
r = requests.get(url, auth=HTTPBasicAuth("user", "pass"))
```
- Often needed for restricted archives (e.g. Copernicus)
- Later: manage secrets securely (see Block 9)

---
### 🗾 Slide 6: Downloading Zip Files and Extracting
```python
import zipfile
import io
r = requests.get("https://example.com/data.zip")
with zipfile.ZipFile(io.BytesIO(r.content)) as z:
    z.extractall("data/")
```
✅ Works for many online archives

---
### 🗾 Slide 7: Batch Download from a List
```python
urls = ["https://.../day1.csv", "https://.../day2.csv"]
for url in urls:
    filename = url.split("/")[-1]
    r = requests.get(url)
    with open(f"data/{filename}", "wb") as f:
        f.write(r.content)
```
✅ Use patterns or date ranges

---
### 🗾 Slide 8: Practical Data Sources
- NOAA: ftp, https
- Copernicus: APIs, login required
- ECMWF: CDS API (token required)
- Local met offices or data hubs
- Pre-download class examples to avoid bandwidth limits

---
### 🗾 Slide 9: Organizing Your Downloads
📁 Suggested layout:
```
data/
├── raw/
├── processed/
├── temp/
└── README.md
```
- Document where the data came from
- Keep raw data untouched

---
### 🗾 Slide 10: Hands-On Tasks
✅ Try downloading a file via `requests`

✅ Try FTP (or simulate with `ftplib`)

✅ Download and extract a ZIP

✅ Batch download multiple files

✅ Organize your data folder

## 4b Handling of Secrets
---
### 🗾 Slide 1: Why Secrets Matter
- Secrets = passwords, API keys, tokens, credentials
- Never hardcode in scripts
- Keep them safe and separate from code
✅ Avoid data leaks and security issues

---
### 🗾 Slide 2: Bad Practice Example
```python
# ❌ Don't do this!
api_key = "12345-ABCDE"
data = download_data(api_key)
```
✅ Hardcoded secrets may leak via version control or shared scripts

---
### 🗾 Slide 3: Use Environment Variables
```bash
export API_KEY=12345-ABCDE
```
```python
import os
api_key = os.getenv("API_KEY")
```
✅ Secrets stay outside your code

✅ Works well with `.env` files

---
### 🗾 Slide 4: `.env` Files + `python-dotenv`
```bash
# .env file
API_KEY=12345-ABCDE
```
```python
from dotenv import load_dotenv
load_dotenv()
api_key = os.getenv("API_KEY")
```
✅ Keep secrets in `.env`, not in Python code

✅ Add `.env` to `.gitignore`

---
### 🗾 Slide 5: Use `.gitignore`
```bash
# .gitignore
.env
secrets.json
```
✅ Prevents uploading secret files to GitHub

✅ Also ignore local config files or logs with sensitive info

---
### 🗾 Slide 6: Using Config Files (Optional)
```json
{
  "api_key": "12345-ABCDE"
}
```
```python
import json
with open("secrets.json") as f:
    secrets = json.load(f)
api_key = secrets["api_key"]
```
✅ Structured and readable

❌ Needs manual `.gitignore`

---
### 🗾 Slide 7: Cloud & Advanced Options
- Secret managers (e.g., AWS Secrets Manager, Vault)
- Environment injection in CI/CD pipelines
✅ Avoids storing secrets in files or repos

---
### 🗾 Slide 8: Common Mistakes
- ❌ Uploading `.env` to GitHub
- ❌ Sharing screenshots with exposed tokens
- ❌ Sending secrets in email
✅ Review `.gitignore` regularly

---
### 🗾 Slide 9: Best Practices Summary
- Use env vars or `.env` files + `python-dotenv`
- Never commit secrets to version control
- Add `.env`, `*.key`, `*.pem`, `*.json` to `.gitignore`
- Use different keys for dev vs. production

---
### 🗾 Slide 10: Hands-On Tasks
✅ Create a `.env` file with an example API key

✅ Read it in Python using `dotenv`

✅ Add `.env` to `.gitignore`

✅ Check your repo for hardcoded secrets

