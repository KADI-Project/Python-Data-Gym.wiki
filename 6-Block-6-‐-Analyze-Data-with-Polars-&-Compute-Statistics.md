# Block 6 ‐ Analyze Data with Polars & Compute Statistics

## 6a Analyze Data with Polars
---
### 🗾 Slide 1: Why Use Polars?
- Designed for speed and low memory use
- Written in Rust, faster than pandas
- Great for large or time-indexed datasets
- Consistent API with lazy evaluation

---
### 🗾 Slide 2: Import and Basics
```python
import polars as pl

# Read a file
df = pl.read_csv("data.csv")

# Show the first few rows
df.head()
```
✅ Try on a real file

---
### 🗾 Slide 3: Column Selection & Filtering
```python
df.select("temperature")
df.filter(pl.col("temperature") > 30)
```
✅ Chain operations: readable & efficient

---
### 🗾 Slide 4: Adding New Columns
```python
df = df.with_columns([
    (pl.col("temp_C") * 9 / 5 + 32).alias("temp_F")
])
```
✅ Vectorized, no loops needed

---
### 🗾 Slide 5: Datetime Handling
```python
df = df.with_columns([
    pl.col("timestamp").str.strptime(pl.Datetime, "%Y-%m-%d %H:%M")
])
df.sort("timestamp")
```
✅ Convert string timestamps

✅ Useful for time series and plotting

---
### 🗾 Slide 6: Grouping and Aggregation
```python
df.groupby("station_id").agg([
    pl.col("temp_C").mean().alias("mean_temp")
])
```
✅ Fast group-by and summarization

---
### 🗾 Slide 7: Lazy Evaluation (Intro)
```python
df_lazy = pl.read_csv("data.csv", lazy=True)
result = df_lazy.filter(...).select(...).collect()
```
- Efficient for complex pipelines
- Optimize queries before execution

---
### 🗾 Slide 8: Missing Data
```python
df.null_count()
df = df.drop_nulls()
```
✅ Check and handle missing values

✅ Optionally fill, interpolate, or flag

---
### 🗾 Slide 9: Exporting Data
```python
df.write_csv("output.csv")
```
✅ Save filtered or processed datasets

✅ Use for visualization or further steps

---
### 🗾 Slide 10: Hands-On Tasks
✅ Load and preview a dataset

✅ Filter by variable or date

✅ Add a derived column

✅ Group and summarize data

✅ Bonus: try using a lazy pipeline

## 6b Aggregation and Statistics

