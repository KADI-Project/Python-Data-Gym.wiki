# Block 6b - Filtering Aggregation Statisics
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

✅ Filter your dataset by time, station, or variable ✅ Group and aggregate by date ✅ Compute summary stats (mean, std, percentiles) ✅ Bonus: try rolling averages ✅ Compare results between groups

