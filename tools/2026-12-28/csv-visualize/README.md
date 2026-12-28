## CSV Plot Exporter

`csv-visualize` exports a labeled scatter plot or histogram from a CSV file using Matplotlib's headless renderer. It is a small exploratory-visualization utility, useful when a scientist wants a shareable image without opening an interactive plotting session. For a GeoPlan-inspired workflow, an analyst might export timestamped predicted and reference coordinates to CSV, then inspect their relationship. This utility does not read video, estimate poses, recover scale, compute trajectory errors, or implement GeoPlan.

### Requirements

Use Bash and Python 3. Install Matplotlib 3.10.8 in a project-local virtual environment. The utility selects Matplotlib's `Agg` backend, so it can render without a display server. From a project directory, for example:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install matplotlib==3.10.8
```

Place `csv-visualize.sh` on your path or invoke it by its local path. The script launches Python 3; `PYTHON_BIN` can select a Python executable if needed. The exact scatter command is:

```bash
bash csv-visualize.sh --file measurements.csv --x x --y y --output scatter.svg
```

For a histogram, select the kind and a numeric column. A title is optional:

```bash
bash csv-visualize.sh --file measurements.csv --x error_m --kind histogram --title "Forward error" --output error.png
```

### Input and output

Input must be a UTF-8 CSV with a header row. The selected columns must exist and contain numeric values for rows to be plotted. Scatter plots require both `--x` and `--y`; histograms use `--x` as their variable and do not use `--y`. `--kind` accepts `scatter` or `histogram` and defaults to `scatter`. Output must be a new `.svg` or `.png` path. Existing files are never replaced. The program prints JSON containing the output path, plot kind, number of plotted observations, and number of omitted rows.

The plot labels axes with the selected column names, applies the requested title, and includes a light grid. Histogram binning uses Matplotlib's `bins="auto"`. Rows with empty, unparseable, or nonfinite selected values are omitted. If no complete finite observations remain, the command reports an error. Check the omitted-row count and inspect the source data: missingness may be systematic rather than harmless.

### Method and limits

The program reads CSV rows, converts only the selected fields to floating-point values, filters invalid rows, and passes the resulting values to Matplotlib. Parsing and filtering take time linear in the CSV input size, with storage proportional to the retained observations. Plot rendering adds Matplotlib's own costs. Results are descriptive, not inferential: the tool does not calculate significance, causal effects, regression, error metrics, or safety assessments. A scatter plot can show association in the displayed records, not causation; a histogram suppresses temporal order.

For research communication, keep units and coordinate-frame definitions in the CSV documentation or plot title, and separately document any filtering or transformations used to create the file. GeoPlan's abstract motivates a broader data workflow involving image sequences, predicted camera poses, scale recovery, and coordinate transformation. The plotter is only a convenient final inspection step for already-exported numeric data. Dataset access, licenses, model execution, and evaluation must be handled separately. The abstract does not specify this utility or its CSV schema.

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

**Research inspiration:** GeoPlan: Geometric Foundation Model as a Planner (arXiv:2612.41410), https://arxiv.org/abs/2612.41410. The implementation is an independently written practical utility.
