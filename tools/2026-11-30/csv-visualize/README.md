## CSV Visualizer

`csv-visualize.sh` exports a labeled scatter plot or histogram from a CSV file. It uses Matplotlib's headless `Agg` renderer, so it can create an image on a server or in a reproducible analysis workflow without opening a desktop window.

### Prerequisites

Use Bash and Python 3. The Python environment must have Matplotlib 3.10.8 installed. A project-local virtual environment keeps this dependency separate from system packages:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install matplotlib==3.10.8
```

Then run the script from a shell. The documented scatter-plot command is:

```bash
bash csv-visualize.sh --file measurements.csv --x x --y y --output scatter.svg
```

The tool also supports `--kind histogram`; `--x` identifies the numeric variable, and `--y` is not required for a histogram. The default kind is `scatter`. `--title` sets the plot title. Output must have a `.svg` or `.png` extension. The output path must be new: existing files and symlinks are not replaced.

### Input and results

The input is a UTF-8 CSV with a header row. The selected column names must match headers exactly. A scatter plot requires numeric `x` and `y` columns. A histogram uses the numeric `x` column. The utility reads UTF-8 with an optional byte-order mark.

Rows with a missing selected value, a nonnumeric value, or a nonfinite number such as `NaN` or infinity are omitted. If no complete finite observations remain, the command reports an error. The plot labels its axes with the selected column names, includes the requested title, and places a light grid behind the data. A histogram's vertical axis is labeled `Count`.

On success, the program prints JSON containing the output path, plot kind, number of observations included, and number of omitted rows. These counts make exclusions visible, but they do not explain why individual rows were omitted. Inspect the source data when omissions matter to interpretation.

### Method, workflow, and limits

The script reads the selected values row by row, converts them to floating-point numbers, and retains only complete finite observations. It then uses Matplotlib to render the requested plot. Reading and filtering take $O(n)$ time for $n$ CSV rows and store $O(n)$ selected observations; plotting cost depends on the plotting backend and output size.

A plot is a descriptive communication artifact, not a statistical test or causal analysis. The utility does not estimate a Dirichlet distribution, calculate significance, infer causation, impute missing values, or validate a sampling design. It does not set histogram bins explicitly; Matplotlib's `auto` rule chooses them. A scatter plot can overplot dense data, and a histogram can hide detail through binning. Check column units, category definitions, data provenance, exclusions, and visual choices before drawing conclusions.

The Dirichlet-multinomial topic motivates a real research workflow by emphasizing that category counts and probability estimates are not interchangeable, and that assumptions should be visible. This utility can make exploratory measurements easier to inspect and share, but it does not implement that book topic's Bayesian model. Treat the plot as one reproducible step in a larger analysis, and document any subsequent statistical model separately.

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

**Research inspiration:** Think Bayes- Bayesian Statistics in Python, 2nd Edition, 0.10368 Now, we could choose a prior for the prevalences and do a Bayesian. The implementation is an independently written practical utility.
