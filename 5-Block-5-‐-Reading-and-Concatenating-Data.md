# Block 5 - Reading and Concatenating Data
---
### 🗾 Slide 1: Overview – Reading Files
- Many formats in climate/meteorology:
  - CSV, TXT
  - Excel
  - NetCDF, GRIB
  - JSON
- Learn to load, explore, and concatenate

---
### 🗾 Slide 2: Reading CSV with Polars
```python
import polars as pl
df = pl.read_csv("data/file1.csv")
```
✅ Fast and memory-efficient
✅ Handles large files better than pandas

---
### 🗾 Slide 3: Previewing Your Data
```python
df.head()
df.columns
df.describe()
```
- Understand the structure before analysis
- Look for missing values, types, formats

---
### 🗾 Slide 4: Reading Multiple CSVs
```python
import glob
files = glob.glob("data/*.csv")
dfs = [pl.read_csv(f) for f in files]
```
- Use `glob` for pattern matching
- Works with hundreds of files

---
### 🗾 Slide 5: Concatenating DataFrames
```python
combined = pl.concat(dfs)
```
✅ Works when column names match
✅ Check for consistent schema beforehand

---
### 🗾 Slide 6: Reading Excel Files
```python
import polars as pl
from polars import read_excel
# Requires: pip install openpyxl
read_excel("data.xlsx", sheet_name="Sheet1")
```
- Excel support in Polars improving
- If needed: fall back to pandas for `.xls` files

---
### 🗾 Slide 7: Reading NetCDF (Bonus)
```python
import xarray as xr
ds = xr.open_dataset("data.nc")
print(ds)
```
✅ For gridded data (satellite, model output)
✅ Not handled by Polars

---
### 🗾 Slide 8: Handling Time Columns
```python
df = df.with_columns([
    pl.col("timestamp").str.strptime(pl.Datetime, "%Y-%m-%d %H:%M")
])
```
- Make sure timestamps are parsed as datetime
- Plotting & resampling need proper types

---
### 🗾 Slide 9: Saving Your Work
```python
combined.write_csv("combined_data.csv")
```
✅ Save intermediate steps
✅ Good for debugging and sharing

---
### 🗾 Slide 10: Hands-On Tasks
✅ Read a CSV and inspect its content
✅ Batch read and concatenate multiple files
✅ Parse time column if present
✅ Export a combined CSV
✅ Bonus: try reading Excel or NetCDF

