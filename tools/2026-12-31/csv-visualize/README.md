## CSV Visualizer

`csv-visualize` exports a labeled scatter plot or histogram from a CSV file. It is a small exploratory-visualization utility for scientists and developers preparing data for review. It does not implement the paper’s A-Hit or B-Hit procedures, conformal p-values, or hit-count guarantees. The connection is workflow-level: the paper motivates careful use of prediction scores and labeled calibration data, while a plot can help inspect numeric inputs before a separately implemented statistical analysis. A plot cannot establish exchangeability or validate a calibration design.

### Prerequisites

The Bash launcher requires Python 3. Install Matplotlib 3.10.8 in a project-local virtual environment and run the script from that environment. The utility selects Matplotlib’s `Agg` renderer, so it can create files without a graphical display. No other Python package is required by the embedded algorithm.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install matplotlib==3.10.8
```

Save the supplied launcher as `csv-visualize.sh`, make it executable if desired, and invoke it with Bash. The exact scatter example is:

```bash
bash csv-visualize.sh --file measurements.csv --x x --y y --output scatter.svg
```

For a histogram, select one numeric column and specify the kind:

```bash
bash csv-visualize.sh --file measurements.csv --x response --kind histogram --output response-histogram.png
```

### Input and behavior

Input is a UTF-8 CSV with a header row. `--file` selects the file and `--x` names a numeric column. Scatter plots require `--y` for a numeric vertical-axis column. `--kind` accepts `scatter` or `histogram` and defaults to `scatter`. `--title` sets the plot title. `--output` must name a new `.svg` or `.png` file. Existing files and symlinks are never replaced.

Rows with missing, unparsable, or nonfinite values in the selected columns are omitted. If no complete finite observations remain, the utility reports an error. The command prints JSON with the output path, plot kind, count of included observations, and omitted-row count. A histogram uses Matplotlib’s automatic bin selection and reports `Count` on its vertical axis. These graphics are descriptive; they do not supply significance tests, causal conclusions, or inferential guarantees.

### Algorithm, complexity, and limits

The script reads CSV rows, converts the selected fields to floating-point values, filters nonfinite or invalid rows, then draws with Matplotlib. Parsing and storage are linear in the number of rows, $O(n)$; retained points are held in memory, so memory use is also $O(n)$. Plot rendering adds work dependent on the number of retained points and output format. The utility does not validate scientific meaning, labels, duplicate candidates, units, or dataset licensing. Large or dense scatter plots may be slow or visually crowded. Check the output and JSON counts against the source data before using a figure in a report.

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

**Research inspiration:** Conformal Inference on Success Counts: From Tests to Design (arXiv:2612.48501), https://arxiv.org/abs/2612.48501. The implementation is an independently written practical utility.
