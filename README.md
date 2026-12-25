# Life expectancy analysis

A course project by a team of five at the University of Southern Denmark. It looks at life expectancy in 184 countries since 1800. Each member studied one question, and a Dash app brings the parts together.

I (Si-Yu Fang) cleaned the data, found the unusual years, and joined the parts into one app. A year is unusual when a country moves far away from the average of all countries in that year, by more than three standard deviations.

## Run it

```bash
pip install "pandas<3" matplotlib plotly dash dash-bootstrap-components
python -c "from cleaning.utils import generate_cleaned_data as g; g('cleaning/life expected.csv', 'cleaned_data.csv')"
python main.py
```

Then open http://localhost:8050.

## Files

| Path | Content |
| --- | --- |
| `cleaning/` | The data, and the step that removes ten small countries with half of their years missing |
| `modules/si_yu.py`, `modules/si_yu.ipynb` | Unusual years |
| `modules/` | One file for each member, and the app in `main.py` |

## Data

Free material from [Gapminder](https://www.gapminder.org/data/documentation/gd004/), CC BY 4.0, version of March 2024. The table runs to 2100, so its last part is a projection. A sudden change can be a real event or a gap in old records, and the score cannot tell them apart.
