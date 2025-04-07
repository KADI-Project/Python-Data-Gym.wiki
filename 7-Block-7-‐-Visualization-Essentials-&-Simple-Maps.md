# Block 7 - Visualization Essentials & Simple Maps
## 7a - Visualization Best Practice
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


## 7b - Simple Graphics
---
### 🗾 Slide 1: What Are Simple Graphics?
- Time series plots, scatter plots, box plots
- Useful for exploring and communicating key data patterns
- Built using `matplotlib`, `seaborn`, or `plotly`

---
### 🗾 Slide 2: Time Series Plots
```python
plt.plot(df["timestamp"], df["temperature"])
plt.xlabel("Time")
plt.ylabel("Temperature [°C]")
plt.title("Hourly Temperature")
```
✅ Show trends and patterns over time

---
### 🗾 Slide 3: Scatter Plots
```python
plt.scatter(df["temperature"], df["humidity"], alpha=0.5)
plt.xlabel("Temperature [°C]")
plt.ylabel("Humidity [%]")
```
✅ Good for correlations or paired values

✅ Add transparency for dense data

---
### 🗾 Slide 4: Box Plots
```python
sns.boxplot(x="month", y="temperature", data=df.to_pandas())
```
✅ Useful to show distribution + outliers
✅ Works well for grouped seasonal data

---
### 🗾 Slide 5: Histograms
```python
plt.hist(df["wind_speed"], bins=20)
plt.xlabel("Wind Speed [m/s]")
```
✅ Good for understanding distributions

✅ Can show skew, peaks, and spread

---
### 🗾 Slide 6: Plot Customization
- Set figure size: `plt.figure(figsize=(10,4))`
- Grid, color, alpha, marker size
- Always label axes and use units

✅ Improve clarity and readability

---
### 🗾 Slide 7: Combining Plots
```python
fig, axs = plt.subplots(2, 1, sharex=True)
axs[0].plot(df["timestamp"], df["temp_C"])
axs[1].plot(df["timestamp"], df["humidity"])
```
✅ Share axis and save space

✅ Compare multiple variables

---
### 🗾 Slide 8: Saving Figures
```python
plt.savefig("figure.png", dpi=300, bbox_inches="tight")
```
✅ Use in reports, publications, or online

✅ Always use high resolution for clarity

---
### 🗾 Slide 9: Common Pitfalls
- ❌ Missing labels and units
- ❌ Inconsistent scales
- ✅ Avoid clutter and 3D unless justified
- ✅ Test with real data early

---
### 🗾 Slide 10: Hands-On Tasks
✅ Make a time series plot

✅ Compare variables with scatter plot

✅ Show seasonal distribution using box plot

✅ Save your figure for use in a report


