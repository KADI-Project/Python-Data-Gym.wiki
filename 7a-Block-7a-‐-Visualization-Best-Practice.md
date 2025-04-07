# Block 7 - Visualization Best Practice
---
### 🗾 Slide 1: Why Visualize Data?
- Spot trends, outliers, gaps
- Communicate results clearly
- Compare different datasets or stations

✅ Humans understand patterns better visually

---
### 🗾 Slide 2: Good vs. Bad Plots
- ✅ Clear labels, legends, readable font
- ❌ No axis labels, overlapping text, rainbow colors
- ✅ Consistent colors and scales
- ❌ 3D bar charts (usually avoid!)

---
### 🗾 Slide 3: Keep It Simple
- Use minimal ink for maximum understanding
- Avoid clutter, grid overload
- Show one main idea per plot

✅ Less is more

---
### 🗾 Slide 4: Choose the Right Plot
- Time series → `line`
- Distribution → `histogram`, `box plot`
- Comparison → `bar`, `scatter`
- Maps → `points`, `heatmaps`

✅ Fit your question to the plot type

---
### 🗾 Slide 5: Use Color Carefully
- Use color to distinguish, not decorate
- Colorblind-friendly palettes (e.g., ColorBrewer)
- Avoid red/green only

✅ Use transparency for overlapping points

---
### 🗾 Slide 6: Label Everything
- Axes, units, data sources
- Add title and legend where needed
- Consider annotation for outliers or key events

✅ Make it understandable without explanation

---
### 🗾 Slide 7: Plotting Libraries
```python
import matplotlib.pyplot as plt
import seaborn as sns
```
- Use `matplotlib` for control
- Use `seaborn` for statistical graphics
- We'll explore both briefly

---
### 🗾 Slide 8: Matplotlib Example
```python
plt.plot(df["timestamp"], df["temperature"])
plt.xlabel("Time")
plt.ylabel("Temperature [°C]")
plt.title("Hourly Temperature")
plt.grid(True)
```

✅ Clean and readable

---
### 🗾 Slide 9: Seaborn Example
```python
sns.boxplot(x="month", y="temperature", data=df.to_pandas())
```

✅ Quick insight into seasonal variation

✅ Must convert to pandas for seaborn

---
### 🗾 Slide 10: Hands-On Tasks

✅ Recreate a time series with proper labels

✅ Compare distributions with box plots or histograms

✅ Try different color schemes

✅ Identify a bad plot and improve it
