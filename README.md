# European Public Transport: Data Visualization

Exploring 5,000 public transport records from 12 cities in 6 European countries, 2024 to 2025, with static charts and an interactive dashboard.

**The main result:** punctuality and customer ratings move closely together. Services with delays under 2 minutes average a rating of 4.47 out of 5, while those delayed 10 minutes or more average 3.05.

![Customer rating falls as average delay rises](images/delay-vs-rating.png)

## Key findings

- **Passengers fell 5.0%**, from 20.97 million in 2024 to 19.94 million in 2025.
- **Buses are the least punctual mode**, at 74.9% on time against a network average of 82.1%.
- **Bike share and e-scooters are the most punctual but recover very little of their cost**, at 5% and 7%. Every other mode at least breaks even.
- **The metro accounts for 70% of the CO2 saved**, 3,151 of 4,482 tonnes.
- **Paris and Berlin carry the most passengers**, about 4.49 million each. Lyon carries the fewest, at 2.54 million.

![Monthly passengers in 2024 and 2025](images/monthly-passengers.png)

![Cost recovery and on-time performance by transport mode](images/performance-by-mode.png)

![CO2 saved by transport mode and by city](images/co2-saved.png)

## Interactive dashboard

The last section of the notebook builds a dashboard in Plotly Dash with three views, all sharing the same filters for year, country, city, transport mode, weather and event days:

- **Executive:** headline figures and key messages in plain English
- **Operations:** punctuality, delays by weather, event days and accessibility complaints
- **Technical:** correlations, distributions, trends and a table that can be downloaded as CSV

GitHub's preview does not run the dashboard. To use it, run the notebook in Google Colab or Jupyter.

## How it works

1. **Checks:** confirmed there are no missing values or duplicates.
2. **Preparation:** converted dates stored as Excel serial numbers into calendar dates.
3. **Exploration:** looked at distributions, outliers and Spearman correlations.
4. **Charts:** used mostly colour-blind-safe colours, with direct labels on the key values.

## Limitations

- The link between delays and ratings is a correlation. It does not prove that delays cause lower ratings.
- On-time performance differs by less than 1 percentage point between countries, so that ranking means little.
- Two years of data are not enough to separate a long-term trend from normal variation.

## Files

- [`transport_visualization.ipynb`](transport_visualization.ipynb): the full analysis and dashboard code
- [`requirements.txt`](requirements.txt): the Python packages it uses
- `images/`: charts used in this README

## Run it yourself

1. Install the packages with `pip install -r requirements.txt`, or open the notebook in Google Colab.
2. Change the file path in `pd.read_excel(...)` to your own data file.

The dataset is not included.

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, Plotly Dash, Google Colab

## Author

Waqas Javid, MS Data Science student at Arden University
