## CSV Visualizer

`csv-visualize.sh` exports a labeled scatter plot or histogram from a CSV file using Matplotlib's headless renderer. It is intended for quick, repeatable exploratory figures in scripts, notebooks' surrounding workflows, and automated research pipelines where a graphical desktop may not be available.

### Prerequisites

The launcher uses Bash and Python 3. Install Matplotlib 3.10.8 in a project-local virtual environment, then activate that environment before running the utility. The Python algorithm is self-contained in the launcher; it does not require NumPy. Matplotlib is configured to use the `Agg` renderer, so plot export does not require a display server.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install matplotlib==3.10.8
```

### Input and launch

Input must be a UTF-8 CSV with a header row. The chosen columns must exist and contain numeric values for observations to be plotted. A scatter plot requires numeric x and y columns. A histogram uses only the x column as its variable. For example:

```bash
bash csv-visualize.sh --file measurements.csv --x x --y y --output scatter.svg
```

The default kind is `scatter`. To create a histogram, specify `--kind histogram`; `--x` names the histogram variable, and `--y` is not needed. Optional `--title` sets the title. The output must use the `.svg` or `.png` extension. Existing output files are never replaced, so choose a new filename for each run.

```bash
bash csv-visualize.sh --file measurements.csv --x temperature --kind histogram --title "Temperature distribution" --output temperature.png
```

### Output and interpretation

The utility writes the figure and prints a JSON summary containing the output path, plot kind, number of observations plotted, and number of omitted rows. For a scatter plot, a row is omitted if either selected field is blank, cannot be parsed as a float, or is non-finite. For a histogram, only the selected x field is checked. The plot labels its axes with the selected column names, uses the supplied title, and includes a light grid. Histogram binning is delegated to Matplotlib's `bins="auto"` behavior.

This is a descriptive visualization utility, not a statistical inference tool. A pattern in a scatter plot does not demonstrate causation or statistical significance. Treat omission counts as a prompt to inspect data quality, not proof that the remaining rows are representative.

### Implementation and limits

The script reads CSV records with Python's `csv.DictReader`, converts selected cells to floating-point values, filters incomplete or non-finite observations, then passes the retained values to Matplotlib. Reading and validation take time proportional to the number of input rows, $O(n)$, with storage proportional to the retained observations, also $O(n)$ in the worst case. Plot rendering has additional cost that depends on the plotting backend and dataset size.

The tool does not impute missing values, validate units, detect duplicate records, apply weights, or assess sampling design. It does not provide confidence intervals, hypothesis tests, or causal analysis. It expects a conventional header-based CSV and numeric selected fields; it does not interpret locale-specific decimal formats or transform categorical variables. Large datasets may produce crowded figures, and histogram appearance depends on bin selection. Review the exported figure and document filtering decisions before using it to support a scientific conclusion.

The array concepts behind numerical computing motivate this workflow: values need consistent numeric representations, paired observations must remain aligned, and invalid values need an explicit rule. The book section provides that conceptual foundation; this utility is a separate implementation for turning selected CSV columns into inspectable figures.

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

**Research inspiration:** Numerical Python - Scientific Computing and Data Science, 19 http://pep8.readthedocs.org. The implementation is an independently written practical utility.
