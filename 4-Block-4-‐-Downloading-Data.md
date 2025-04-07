# Block 4 - Downloading Data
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

