## Purpose

`csv-visualize` exports a labeled scatter plot or histogram from a CSV file using Matplotlib’s headless renderer. It is a small inspection tool for scientists and developers who already have measurements in tabular form. For example, after exporting tracked image coordinates from a video workflow, you can quickly see their relationship or inspect the distribution of one numeric variable. The tool does not read video, estimate motion, track objects, or evaluate a model. The paper’s motion-evidence approach motivates inspecting organized measurements, but this utility is not specified by or an implementation of that paper.

## Requirements

Use Bash and Python 3. Install Matplotlib 3.10.8 in a project-local virtual environment. A headless backend is selected by the script, so no graphical display is needed. From a project directory, create and activate an environment, then install the required version:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install matplotlib==3.10.8
```

Save the provided executable as `csv-visualize.sh`, or use its location in the commands below. If needed, make it executable with `chmod +x csv-visualize.sh`; the documented launch form uses Bash explicitly.

## Input and commands

Input must be a UTF-8 CSV with a header row. Selected columns must contain numeric values. For a scatter plot, provide both horizontal `--x` and vertical `--y` columns. The exact example command is:

```bash
bash csv-visualize.sh --file measurements.csv --x x --y y --output scatter.svg
```

A histogram uses the selected `--x` column and does not require `--y`:

```bash
bash csv-visualize.sh --file measurements.csv --x x --kind histogram --output x-distribution.png
```

The output must have an `.svg` or `.png` extension and must not already exist. The script does not replace an existing output file. An optional `--title` sets the plot title; the default is `Exploratory data visualization`. The default plot kind is `scatter`.

## Output and interpretation

The plot labels its axes with the selected column names, includes the supplied or default title, and adds a light grid. A scatter plot displays selected pairs; a histogram displays counts for the selected variable with automatically selected bins. On success, the command prints JSON containing the output path, plot kind, included observation count, and omitted-row count. Rows with missing, nonnumeric, or nonfinite selected values are omitted. If no complete finite observations remain, the command reports an error. Inspect omitted rows and confirm units, coordinate conventions, and data provenance before drawing conclusions. These are descriptive visualizations, not significance tests, confidence intervals, or evidence of causation.

## Processing and limitations

The script parses CSV rows, converts the selected fields to floating-point values, retains valid observations, and passes them to Matplotlib. For $n$ rows, reading and collecting selected values takes $O(n)$ time and $O(n)$ memory; rendering cost depends on the plot and Matplotlib. The tool does not validate scientific meaning, repair missing data, infer relationships beyond the displayed marks, or create a motion-analysis pipeline. It cannot account for camera movement unless that has already been represented in the input data. A plot can reveal patterns or suspicious records, but it cannot establish that tracking is correct. Verify data access and licensing before using a public benchmark or sharing derived records.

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

**Research inspiration:** Grounding Video Understanding in 4D Motion Evidence (arXiv:2612.47136), https://arxiv.org/abs/2612.47136. The implementation is an independently written practical utility.
