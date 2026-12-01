# Spotify Genre Dashboard (Mini-Project 2)

Interactive dashboard comparing six Spotify genres: reggae, dancehall, reggaeton, afrobeat, pop and R&B.

## Research questions

1. Which genre has the highest average popularity? (violin plot with mean, median and song counts)
2. Are longer songs less popular? (scatter plot with trend line)
3. What does the spread of tempo look like in each genre? (box plot)

## How to use it

- **Click a genre's violin** to show only that genre in the scatter plot and box plot. Click it again to clear the filter.
- **Drag a box** (or use the lasso tool) on the scatter plot to select songs. The violin plot and box plot recompute for just those songs. Double-click the scatter to clear.
- **Hide songs with popularity 0**: check this box to remove songs Spotify scored 0 from every view.
- **Hover** any dot or box for details. Each violin's average, median and song count are printed under its name.
- **Reset filters** clears everything.

## Changes made after peer feedback

| Feedback | Change |
|---|---|
| Scatter is heavily overplotted; support the "no correlation" claim | Smaller, more transparent dots so dense areas look darker; dashed trend line and correlation value (r ≈ 0.00) shown on the chart |
| Many songs at popularity 0 | Checked: no values are missing. The 628 zeros are real Spotify scores for tracks with very little recent listening. Added a note explaining this and a checkbox to hide them |
| Bar chart shows averages only | Replaced with a violin plot showing each genre's distribution, median (inner box) and mean (black line), with average, median and song count under each genre |
| Zoom let the bar chart's y-axis reach -200 to 300 | Popularity axis locked at 0–100; zoom and the toolbar are disabled on that chart |
| Tempo ranges look very wide | Added a note that Spotify's tempo estimates can be half or double the real tempo, which likely widens the ranges |

## Run it

- Hosted: GitHub Pages (link in the submission).
- Locally: in this folder run `python -m http.server 8000`, then open http://localhost:8000. Double-clicking `index.html` will not load the data because browsers block local file requests.

## Data

- Source: [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset), Kaggle (Maharshi Pandya).
- Cleaning (`prepare_data.py`):
  - kept only the 6 genres (6,000 songs, 1,000 per genre)
  - removed duplicate songs within the same genre (the same track listed as a single and on an album)
  - removed songs with tempo = 0 (no tempo detected)
  - converted duration from milliseconds to minutes
  - result: 4,657 songs
- Columns used: genre, popularity, length (min), tempo (BPM), plus song and artist names for tooltips.
- Popularity 0: 628 songs. These are real scores, not missing values.

## Encodings

| Data variable | Type | Mark | Channel | Principle |
|---|---|---|---|---|
| Popularity | Quantitative | Violin, point | Y-position | Effectiveness |
| Genre | Categorical | Violin, point, box | X-position + color hue (custom palette, checked with Chrome's color blindness simulator) | Expressiveness |
| Song length | Quantitative | Point | X-position | Effectiveness |
| Tempo | Quantitative | Box | Y-position | Effectiveness |
| Song density | Quantitative (derived) | Point | Opacity (overlapping dots look darker) | Effectiveness |

## Tools

Plotly.js 2.35.2 and PapaParse 5.4.1, loaded from jsDelivr.

Also got help from Claude developing the interactive dashboard.
