# Block 8 - Maps, Interactive Graphics & Secure Coding with ChatGPT

## 8a Maps and Interactive Graphs
---
### 🗾 Slide 1: Why Plot Maps and Interactive Graphics?
- Show spatial distribution
- Reveal geographic patterns and station density
- Interactivity aids exploration and communication
- Explore large datasets visually
- Reveal patterns through hovering, zooming
- Add sliders to change time or variables

✅ Great for exploratory analysis and sharing insights

---
### 🗾 Slide 2: Mapping With Matplotlib + Cartopy
```python
import cartopy.crs as ccrs
import matplotlib.pyplot as plt

fig = plt.figure(figsize=(10,5))
ax = plt.axes(projection=ccrs.PlateCarree())
ax.coastlines()
ax.scatter(df["lon"], df["lat"], transform=ccrs.PlateCarree())
```
✅ Simple static map of station data

---
### 🗾 Slide 3: Adding Color and Size to Maps
```python
ax.scatter(df["lon"], df["lat"], c=df["temp_C"], cmap="coolwarm")
```
✅ Show temperature as color, for example

✅ Normalize or classify values if needed

---
### 🗾 Slide 4: Libraries for Interactivity
- `plotly`: easy, powerful, browser-based
- `bokeh`: good for dashboards and widgets
- `altair`: concise, declarative syntax (Vega-lite)

✅ Focus today: Plotly + Dash for simplicity

---
### 🗾 Slide 5: Interactive Graphs with Plotly
```python
import plotly.express as px
fig = px.scatter(df.to_pandas(), x="timestamp", y="temperature")
fig.show()
```
✅ Interactive by default: zoom, pan, hover

✅ Explore time series easily

✅ Export as HTML or integrate in dashboards


---
### 🗾 Slide 6: Interactive Maps With Plotly
```python
fig = px.scatter_geo(df.to_pandas(), lat="lat", lon="lon",
                     color="temperature", hover_name="station_id")
fig.show()
```
✅ Explore temperature by location interactively


---
### 🗾 Slide 7: Adding Sliders & Animation
```python
fig = px.scatter(df.to_pandas(), x="lon", y="lat", color="temp",
                 animation_frame="hour")
fig.show()
```
✅ Use `animation_frame`, `facet_col`, etc. for multi-dim exploration

---
### 🗾 Slide 8: Bokeh Widgets
```python
from bokeh.plotting import figure, show
from bokeh.models import Slider
```
✅ Widgets = sliders, dropdowns, buttons

✅ Better for custom UIs but more setup

---
### 🗾 Slide 9: Embedding in Notebooks & Dashboards
- Jupyter: Plotly/Bokeh show in cells
- Dash (Plotly): Python web apps with callbacks
- Streamlit: Easiest dashboarding

✅ Ideal for small apps or reporting tools


---
### 🗾 Slide 10: Folium for Web Maps
```python
import folium
m = folium.Map(location=[0, 0], zoom_start=2)
folium.Marker([lat, lon], popup="Station Info").add_to(m)
m.save("map.html")
```
✅ Generates HTML map for sharing

✅ Can embed in reports or web apps

---
### 🗾 Slide 11: Tips for Better Maps
- Use transparency when points overlap
- Don't overload the map with too many layers
- Match projection to your region
- Always add a legend or colorbar

---
### 🗾 Slide 12: Tips for Interactivity, Export and Share
- Limit data points to improve speed
- Use hover text to reduce clutter
- Group or cluster when zoomed out
- Save interactive plots as HTML
- Static maps: PNG or PDF
- Document color scales and interpretation

---
### 🗾 Slide 13: Hands-On Tasks
✅ Plot a basic station map with Cartopy

✅ Make an interactive time series with Plotly

✅ Build an HTML map using Folium

✅ Color points by temperature or other variable


## 8b Coding with ChatGPT
---
### 🤖 Slide 1: Using ChatGPT to Write Code
- Ask for: bug fixes, code snippets, example plots
- Feed it: your error message or data structure
- Use follow-up prompts to refine

✅ ChatGPT works best with clear context

---
### 🤖 Slide 2: Good Prompts
- "Write a plotly script to plot station data by day"
- "Fix this error: 'KeyError: timestamp'"
- "Add a slider to choose the month"

✅ Be specific, mention data columns, show code snippets

---
### 🧠 Slide 3: Ethics and Limitations
- Don’t share private data or credentials
- Always review and understand the code
- Credit if you copy large blocks verbatim

✅ ChatGPT helps, but *you* are the developer

---



