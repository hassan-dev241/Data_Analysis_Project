# Hotel Bookings Analysis

An exploratory analysis of 119,390 bookings at a city hotel and a resort hotel in Portugal, using pandas and Matplotlib. The full work is in [hotel_bookings_analysis.ipynb](hotel_bookings_analysis.ipynb).

## Question

**Which hotel bookings are most likely to be cancelled, and how do the two hotels compare?**

A cancelled booking earns nothing, so knowing which ones are at risk helps a hotel plan deposits, reminders and overbooking.

## Key findings

1. **Bookings made further ahead are cancelled more often.** The cancellation rate is 16% when the booking is made up to 30 days before arrival, and about 40% when it is made more than 180 days ahead.
2. **The city hotel loses more bookings.** 30% of its bookings are cancelled, against 23% at the resort hotel.
3. **Cancellations peak in summer.** August is the highest month at 32% and November the lowest at 21%.
4. **Returning guests rarely cancel.** Their rate is 8%, against 28% for new guests.

These figures describe patterns in the data. They do not show what causes a cancellation.

### Cancellation rate by lead time (days between booking and arrival)

![Bar chart: the cancellation rate rises from 16% for bookings made up to 30 days ahead to 41% for those made more than a year ahead](images/cancellation-rate-by-lead-time.png)

### Cancellation rate by arrival month

![Bar chart: the cancellation rate by arrival month is highest in July and August and lowest in November](images/cancellation-rate-by-month.png)

## Dataset

**Hotel Booking Demand**: 119,390 bookings and 32 columns, with arrivals from July 2015 to August 2017. The CSV (16.9 MB) is not stored in this repo.

- Download: [hotels.csv from TidyTuesday](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-02-11), identical to the file used here
- Also on [Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- Original source: Antonio, de Almeida and Nunes (2019), [Hotel booking demand datasets](https://doi.org/10.1016/j.dib.2018.11.126), *Data in Brief* 22, 41-49

## Approach

1. **Cleaning:** fill missing `children` and `country`, drop the `company` and `agent` columns (94% and 14% missing), remove 32,020 duplicate rows, fix data types, and remove rows with a negative price or no guests. This leaves 87,203 bookings.
2. **Visualizing:** histograms, bar charts, a scatter plot and a correlation heatmap.
3. **Comparing groups:** `groupby`, `crosstab` and `pivot_table` by hotel, month, lead time and guest type.

Removing duplicates affects the results: the overall cancellation rate is 28% after cleaning, against 37% in the raw data. The dataset has no booking ID, so some of the removed rows may have been separate bookings with the same details.

## How to run

Requires Python 3.12 or newer.

```bash
git clone https://github.com/hassan-dev241/hotel-bookings-analysis.git
cd hotel-bookings-analysis

python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Download the dataset next to the notebook
curl -L -o hotel_bookings.csv https://raw.githubusercontent.com/rfordatascience/tidytuesday/master/data/2020/2020-02-11/hotels.csv

jupyter notebook hotel_bookings_analysis.ipynb
```

The notebook expects the file to be named `hotel_bookings.csv`.

## Files

| File | Description |
|---|---|
| `hotel_bookings_analysis.ipynb` | The analysis notebook |
| `images/` | Charts shown in this README |
| `requirements.txt` | Python dependencies, pinned to tested versions |
