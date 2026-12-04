# Assignment 02 — Data Visualisation Portfolio

**CISC7204 · Class C · ZHU QINYI (MC64890)** · individual assignment

A visualisation portfolio: pandas fundamentals and the standard matplotlib interface, the
full catalogue of static charts, advanced charts with seaborn and waffle/word-cloud plots,
geospatial maps with folium, interactive charts with plotly, and finally Dash dashboards.
Each module folder holds the notebooks, the Dash applications and a screenshot folder with
the code and output capture for every question.

| Module | Topic | Notebooks / apps |
|---|---|---|
| 01 | Pandas basics and matplotlib basics — Canada immigration data | Lab 01, Lab 02 |
| 02 | Plotting directly with matplotlib — area, histogram, bar, pie, box, scatter, bubble | Lab 01–03 |
| 03 | Waffle charts, word clouds, seaborn; folium maps | Lab 01, Lab 02 |
| 04 | plotly charts and Dash — airline performance dashboards | Lab 01–04, 4 Dash apps |
| 05 | Practice project (wildfires) and final project (automobile sales) | 2 notebooks, 2 Dash apps |

## Dash applications

| File | Module | Description |
|---|---|---|
| `dash_basics.py` | 04 | Airline on-time performance — basic layout and pie chart |
| `dash_interactivity.py` | 04 | Year input driving a delay line chart |
| `dash_interactivity_barplot.py` | 04 | Flights by destination state, split by reporting airline |
| `flight_details.py` | 04 | Five linked `px.line` charts in one dashboard |
| `Dash_wildfire.py` | 05 | Wildfire reporting tool |
| `DV0101EN-Final-Assign-Part-2-Questions.py` | 05 | Automobile sales dashboard |

Run one with `python dash_basics.py` and open `http://127.0.0.1:8050`.

## How to read

The notebooks fetch their datasets from public IBM Skills Network URLs, so the folder needs
no local data files. Open a notebook from inside its own module folder.

```bash
python -m pip install jupyter pandas matplotlib seaborn plotly dash folium pywaffle wordcloud squarify
jupyter notebook
```
