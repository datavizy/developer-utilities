## Purpose

`csv-visualize` exports a labeled scatter plot or histogram from a CSV file using Matplotlib's headless renderer. It is a small exploratory step for a reproducible analysis: inspect paired measurements for structure, or inspect one numeric column's distribution, before deciding what summaries or follow-up checks are warranted. Grouped summaries and time-series checks motivate this workflow, but the book section does not specify this utility.

## Requirements

The launcher uses Bash to start Python 3. Matplotlib 3.10.8 is required. Use a project-local virtual environment so the dependency is isolated and recorded with the project:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install matplotlib==3.10.8
```

The script selects Matplotlib's `Agg` backend, so it can render without a desktop display. Run it from a shell with the environment activated. The script itself is self-contained; it does not require pandas.

## Input and launch

The input must be a UTF-8 CSV with a header row. The selected field or fields must contain numeric values. The reader also accepts a UTF-8 byte-order mark. For a scatter plot, both selected columns are required. For a histogram, `--x` is the single numeric variable and `--y` is not used.

Exact scatter command:

```bash
bash csv-visualize.sh --file measurements.csv --x x --y y --output scatter.svg
```

A histogram can be requested with the supported kind value:

```bash
bash csv-visualize.sh --file measurements.csv --x temperature --kind histogram --title "Temperature distribution" --output temperature.png
```

The output must have an `.svg` or `.png` extension. The utility refuses to replace an existing output file. Choose a new filename for each run. The title defaults to `Exploratory data visualization`.

## Results and behavior

The plot labels axes with the selected column names, uses the supplied title, and includes a light grid. A scatter plot displays paired observations. A histogram uses Matplotlib's automatic bin selection and labels its vertical axis `Count`. Successful execution prints JSON containing the output path, plot kind, number of plotted observations, and number of omitted rows. Rows with blank, nonnumeric, NaN, or infinite selected values are omitted. For a histogram, only the selected x column determines whether a row is usable.

The processing pass reads the CSV rows and converts the required fields to finite floating-point values. Its time complexity is $O(n)$ for $n$ input rows, with $O(n)$ memory for retained observations and the generated plot. It does not compute inferential statistics. Counts and visible patterns are descriptive, not evidence of significance or causation.

## Limitations and interpretation

The utility does not group, join, resample, sort by time, or calculate rolling statistics. A scatter plot is not a time-series line plot. It does not validate units, detect duplicate records, or explain why values are missing. Review omitted-row counts and investigate whether exclusions cluster by date, station, or outcome before interpreting the image. Histogram shape depends on automatic binning. Large datasets may use substantial memory, and the output directories must already be usable by the process. Treat the figure as exploratory evidence, document the input and command, and use a more specific analysis when the research question requires it.

## Reproducible setup and checks

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
export PYTHON_BIN="$PWD/.venv/bin/python"
```

```bash
bash csv-visualize.sh --help
${PYTHON_BIN:-python3} -m unittest test_utility.py -v
```

The example inputs and expected output are in `examples/`. Tests use local fixtures and need no network or credentials.

**Research inspiration:** Python in Excel Advanced- Mastering Data Analysis, 2 Bob 30 103 Tablet. The implementation is an independently written practical utility.
