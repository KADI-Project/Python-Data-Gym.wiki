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

---
## 6b Filtering, Aggregation and Statistics
---

### 🗾 Slide 1: Overview – What Are We Doing?

- Focus on filtering, aggregating, and computing basic statistics
- Essential for exploring large meteorological datasets
- Learn best practices for clarity and performance

---

### 🗾 Slide 2: Filtering Rows

```python
filtered = df.filter(pl.col("temperature") > 25)
```

✅ Filter based on thresholds, flags, quality indicators

---

### 🗾 Slide 3: Combining Conditions

```python
hot_and_dry = df.filter(
    (pl.col("temperature") > 30) & (pl.col("humidity") < 30)
)
```

✅ Use logical `&`, `|`, `~` for combined filters

---

### 🗾 Slide 4: Aggregating Data

```python
daily_avg = df.groupby("date").agg([
    pl.col("temperature").mean().alias("temp_mean"),
    pl.col("humidity").min().alias("min_humidity")
])
```

✅ Use `.groupby()` + `.agg()` for summaries

---

### 🗾 Slide 5: Aggregating by Multiple Keys

```python
agg = df.groupby(["station_id", "date"]).agg([
    pl.col("rain").sum().alias("daily_rain")
])
```

✅ Multi-key grouping common in meteorological work

---

### 🗾 Slide 6: Summary Statistics

```python
df.select([
    pl.col("wind_speed").mean(),
    pl.col("wind_speed").std(),
    pl.col("wind_speed").quantile(0.9)
])
```

✅ Useful for QC and reporting ✅ Include percentiles, not just min/max

---

### 🗾 Slide 7: Rolling and Moving Averages (Bonus)

```python
df.sort("timestamp")
df = df.with_columns([
    pl.col("temperature").rolling_mean(window_size=24).alias("temp_rolling")
])
```

✅ For smoothing time series (e.g., hourly to daily)

---

### 🗾 Slide 8: Comparing Groups

```python
means = df.groupby("station_type").agg([
    pl.col("temp_C").mean()
])
```

✅ Useful for comparing categories: station types, regions

---

### 🗾 Slide 9: Tips for Large Datasets

- Prefer lazy pipelines for large files
- Reduce columns before filtering if possible
- Save intermediate results
- Always check result dimensions

---

### 🗾 Slide 10: Hands-On Tasks

✅ Filter your dataset by time, station, or variable 

✅ Group and aggregate by date 

✅ Compute summary stats (mean, std, percentiles) 

✅ Bonus: try rolling averages 

✅ Compare results between groups

