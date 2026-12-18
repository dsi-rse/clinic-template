{% if cookiecutter.examples == 'data-science-and-dashboard' %}
# Tutorial

This tutorial has two parts.  **Part 1** builds and runs a strategy in the pipeline.  **Part 2** puts the results in a browser dashboard.  Do them in order — Part 2 uses the output of Part 1.

---

{% endif %}
{% if cookiecutter.examples in ['data-science', 'data-science-and-dashboard'] %}
# Tutorial: Building and Running Your First Strategy

This walkthrough takes you from zero to a working end-to-end run.
By the end you will have:

1. Started a Docker container and attached VS Code to it
2. Written a new strategy that processes a single input
3. Tested it interactively in a notebook
4. Run it across the full dataset and inspected the evaluation results in a notebook
5. Run the same thing from the command line

Before you start, make sure you've completed the
[computer setup guide](https://github.com/dsi-clinic/the-clinic/blob/main/tutorials/clinic-computer-setup.md)
and have Docker, VS Code, and Make working on your machine. You should also
have
[Box Drive](https://www.box.com/resources/downloads) installed, signed in
with your UChicago account, and syncing (your mentor will have shared the
data folder with you).

For general clinic expectations around code quality, documentation, and
repository standards, see the
[coding standards](https://github.com/dsi-clinic/the-clinic/blob/main/coding-standards/coding-standards.md).

---

## Step 1: Start the Docker Container

All of your work — notebooks and command-line runs — happens inside a Docker
container. This keeps everyone on the team using the exact same environment
regardless of what operating system they're on.

Open a terminal, `cd` into the project directory, and run:

```bash
make run-interactive
```

This builds the Docker image (if it hasn't been built yet) and drops you into
a bash shell inside the container. Leave this terminal open — you'll come back to it for command-line runs later.

### Verify the install

Inside the container, run:

```bash
python scripts/predict_and_evaluate.py --help
```

You should see the script's options, including the strategies and evaluators
it found. If you get an import error instead, ask your mentor for help.

> **Troubleshooting.** If `make run-interactive` fails, check that Docker
> Desktop is running and that your terminal is a Unix shell (Terminal on Mac,
> WSL on Windows — *not* PowerShell). See the clinic
> [Docker FAQ](https://github.com/dsi-clinic/the-clinic/blob/main/tutorials/Docker.md)
> for common issues.

---

## Step 2: Attach VS Code to the Container

You'll write code and run notebooks from inside VS Code, attached to the
same container you just started.

1. Open VS Code
2. Open the Command Palette (`Cmd+Shift+P` on Mac, `Ctrl+Shift+P` on
   Windows/Linux)
3. Type **Dev Containers: Attach to Running Container** and select it
4. Pick the container from the list (it will have `{{ cookiecutter.project_slug }}`
   in the name)

VS Code will open a new window connected to the container. Use
**File → Open Folder** and open `/project` — that's where the project lives
inside the container.

> **Tip:** You only need to do this once per session. As long as the container
> is running, VS Code stays attached. If you close VS Code and reopen it
> later, just attach again.

---

## Step 3: Configure Your Data Directory

Before you write any code, make sure the project knows where your shared data
folder lives.

In the VS Code window attached to the container:

1. Copy `.env.example` to `.env`
2. Open `.env` and check the `DATA_DIR` value
3. Make sure it points to the Box folder your mentor shared with you

You can sanity-check that the data is accessible from inside the container:

```bash
ls "$DATA_DIR"
```

If that path is empty or missing, fix it now. Most notebook and CLI issues in
this scaffold come from the data directory being misconfigured.

---

## Step 4: Explore One Real Input First

Before writing a strategy, look at an actual input so you understand the data
shape you need to handle. Create a notebook in `notebooks/` and inspect a
single example.

```python
from {{ cookiecutter.code_directory }}.data import load_inputs

inputs = load_inputs()
key, single_input = next(iter(inputs.items()))

print(key)
single_input
```

Spend a minute answering basic questions before coding:

- What Python type is each input?
- What fields or structure does it contain?
- What does a reasonable output dict need to capture?

Once you understand one real example, writing `do_inference` gets much easier.

---

## Step 5: Create a New Strategy

Every strategy lives in its own file inside
`src/{{ cookiecutter.code_directory }}/inference_strategies/`.
The framework discovers new strategies automatically — all you have to do is
drop a file in that folder.

In the VS Code window attached to the container, create a new file — for this
tutorial we'll call it `my_strategy.py`:

```
src/{{ cookiecutter.code_directory }}/inference_strategies/my_strategy.py
```

Paste in this starter template:

```python
"""Strategy that does XYZ."""

from {{ cookiecutter.code_directory }}.framework.base import InferenceStrategy
from {{ cookiecutter.code_directory }}.types import Input, Prediction


class MyStrategy(InferenceStrategy):
    """A short description of what this strategy does."""

    def do_inference(self, inference_input: Input) -> Prediction:
        """Process a single input and return results.

        Args:
            inference_input: One item from the dataset.

        Returns:
            A dict with the keys defined by Prediction in types.py.
        """
        return {"label": True}
```

That's a complete, working strategy. The only method you *must* implement is
`do_inference`. It receives one input and returns a dict with your results,
using the keys defined by `Prediction` in `src/{{ cookiecutter.code_directory }}/types.py`.

### Adding configurable parameters

If your strategy has settings you want to experiment with (a threshold, a
model name, a window size, etc.), accept them in `__init__`:

```python
class MyStrategy(InferenceStrategy):
    """Strategy with a configurable threshold."""

    def __init__(self, threshold: float = 0.5) -> None:
        """Remember the threshold."""
        self.threshold = threshold

    def do_inference(self, inference_input: Input) -> Prediction:
        """Process a single input and return results.

        Args:
            inference_input: One item from the dataset.

        Returns:
            A dict containing the results.
        """
        # use self.threshold in your logic
        ...
```

Parameters you set on `self` are automatically recorded in the run metadata,
so you can always look back and see what settings produced a given set of
outputs.

### Check your code style

Before moving on, run the linter to make sure your code passes the project's
style checks:

```bash
pre-commit run --all-files
```

Fix any issues it reports. This same check runs automatically every time you
try to commit, so it's easier to fix things as you go.

---

## Step 6: Test It on a Single Input in a Notebook

Before running anything on the full dataset, make sure your logic works on
one item. In the VS Code window attached to the container, create a new
notebook in the `notebooks/` folder.

> **Note:** When VS Code asks you to select a kernel for the notebook, pick
> the Python interpreter that's already installed in the container. There
> should be only one option.

### Notebook guidelines

Notebooks in this project follow
[clinic standards](https://github.com/dsi-clinic/the-clinic/blob/main/coding-standards/coding-standards.md):

- Start with a **markdown cell** containing a title, your name, the date, and
  a brief description of what the notebook does.
- Keep each code cell to **10 lines or fewer**. If a cell is getting long,
  break it up.
- Keep the total notebook to **under 10 cells**. Notebooks are for
  *demonstrating* results, not for developing large amounts of logic.
- **Do not define functions in notebooks.** All reusable logic belongs in
  `.py` files under `src/`. Import it instead.
- **Do not use `! pip install ...`** in notebooks. All dependencies are
  managed in `pyproject.toml` and installed in the Docker image.
- Put all `import` statements in the **first code cell**.
- Remove any scratch/testing cells before you're done.

### Try it

In your first code cell, enable automatic reloading and put your imports:

```python
%load_ext autoreload
%autoreload 2

from {{ cookiecutter.code_directory }}.data import load_inputs
from {{ cookiecutter.code_directory }}.inference_strategies.my_strategy import MyStrategy
```

`%autoreload 2` tells the notebook to re-read your `.py` files every time you
run a cell. That way, when you edit your strategy code and come back to the
notebook, you can just re-run the cell — no need to restart the kernel.

In the next cell, load one input and test your strategy:

```python
inputs = load_inputs()
key, single_input = next(iter(inputs.items()))

strategy = MyStrategy()          # pass parameters here if your strategy takes any
result = strategy.do_inference(single_input)
print(key, result)
```

This is the fastest feedback loop you have — use it often. Edit your strategy,
save the file, re-run the cell, and see the updated results immediately.

> **If things get weird,** restart the kernel and re-run all cells. Autoreload
> handles most changes, but some (like renaming a class or changing
> inheritance) need a fresh kernel.

### What to check

- Does `result` have the keys you expect?
- Do the values look reasonable for this input?
- Does it run without errors?

Once you're happy with the output on a handful of individual inputs, move on
to running the full pipeline.

---

## Step 7: Run the Full Pipeline in a Notebook

Now you'll run your strategy across *every* input and evaluate the results.

In the same notebook (or a new one in the attached VS Code), run:

```python
from {{ cookiecutter.code_directory }}.framework.pipeline import run_pipeline

run_dir = run_pipeline(
    "MyStrategy",                    # the class name of your strategy
    "ExampleEvaluator",              # the evaluator to use (ask your mentor which one)
)
print("Results saved to:", run_dir)
```

If your strategy takes parameters:

```python
run_dir = run_pipeline(
    "MyStrategy",
    "ExampleEvaluator",
    params={"threshold": 0.8},
)
```

### What just happened?

`run_pipeline` does two things in sequence:

1. **Inference** — loads every input, runs `do_inference` on each one, and
   saves all the outputs to a timestamped folder inside `DATA_DIR/output/`,
   along with the expected outputs for those inputs.
2. **Evaluation** — compares your outputs to the expected outputs and saves
   scores (and any plots) into the same folder as `evaluation.json`, which has
   two parts: `"per_item"` (one entry per input) and `"summary"` (dataset-level
   numbers).

### Inspecting the results

The returned `run_dir` is a `Path` pointing to the output folder. You can
load and explore the evaluation results right in the notebook:

```python
import json

with open(run_dir / "evaluation.json") as f:
    results = json.load(f)

print(results["summary"])

# The first few per-item results
for key, value in list(results["per_item"].items())[:5]:
    print(key, value)
```

If you want a more tabular view, convert the results to a DataFrame:

```python
import pandas as pd

results_df = pd.DataFrame.from_dict(results["per_item"], orient="index")
results_df.head()
```

If the evaluator produces plots (`ClassifierEvaluator` draws a confusion
matrix, for example), they are saved as
`.png` files in the same folder. You can display them in the notebook:

```python
from IPython.display import Image

Image(filename=str(run_dir / "confusion_matrix.png"))
```

### Running inference and evaluation separately

Sometimes you want to run inference once and then try different evaluators on
the same outputs, or re-evaluate without re-running inference. You can split
the two steps:

```python
from {{ cookiecutter.code_directory }}.framework.pipeline import run_inference, run_evaluation

# Run inference only (add params={"threshold": 0.8} if your strategy takes parameters)
run_dir = run_inference("MyStrategy")

run_evaluation(run_dir, "ExampleEvaluator")
```

---

## Step 8: Run the Pipeline from the Command Line

Switch back to the terminal where you ran `make run-interactive` — you should
still have a bash prompt inside the container.

> **Tip:** If you closed that terminal, just run `make run-interactive` again
> from the project directory to start a new session.

Run inference and evaluation together:

```bash
python scripts/predict_and_evaluate.py \
    --strategy MyStrategy \
    --evaluator ExampleEvaluator
```

With parameters:

```bash
python scripts/predict_and_evaluate.py \
    --strategy MyStrategy \
    --evaluator ExampleEvaluator \
    --param threshold=0.8
```

To re-evaluate an existing run with a different evaluator, without re-running
inference (use the path printed at the end of the previous command):

```bash
python scripts/evaluation.py \
    "$DATA_DIR/output/MyStrategy/2025-01-15_14-30-00_123456" \
    --evaluator ClassifierEvaluator
```

To see all options for either script, add `--help`:

```bash
python scripts/predict_and_evaluate.py --help
```

From your own machine, without opening a shell in the container, `make run`
does the same thing:

```bash
make run STRATEGY=MyStrategy
```

If your strategy takes parameters:

```bash
make run STRATEGY=MyStrategy ARGS="--param threshold=0.8"
```

---

## Quick Reference

### Code quality checklist

- [ ] Every file, class, and function has a docstring
  ([Google style](https://google.github.io/styleguide/pyguide.html#383-functions-and-methods))
- [ ] There is no commented-out code
- [ ] `pre-commit run --all-files` passes
- [ ] Notebooks have under 10 cells, each 10 lines or fewer
- [ ] Notebooks don't define functions — those belong in `src/`
- [ ] No `! pip install` in notebooks

### Useful links

- [Clinic coding standards](https://github.com/dsi-clinic/the-clinic/blob/main/coding-standards/coding-standards.md)
- [Computer setup guide](https://github.com/dsi-clinic/the-clinic/blob/main/tutorials/clinic-computer-setup.md)
- [Docker FAQ](https://github.com/dsi-clinic/the-clinic/blob/main/tutorials/Docker.md)
- [Well-documented code example](https://github.com/dsi-clinic/the-clinic/blob/main/coding-standards/code-example.md)

---

## What to Do Next

- **Iterate on your strategy.** Change the logic in `do_inference`, re-test on
  single inputs in a notebook, then re-run the full pipeline to see if your
  scores improve.
- **Try different parameters.** If your strategy accepts parameters, experiment
  with different values and compare the evaluation results across runs.
  Each run gets its own timestamped folder, so nothing is overwritten.
- **Look at the example code.** The files `example_strategy.py` and
  `classifier_evaluator.py` in the source tree are short, readable references.
- **Ask your mentor** if you're not sure what evaluator to use, what the correct
  answers should look like, or how to interpret the evaluation results.

{% endif %}
{% if cookiecutter.examples in ['dashboard', 'data-science-and-dashboard'] %}
{% if cookiecutter.examples in ['data-science', 'data-science-and-dashboard'] %}

---

{% endif %}
{% raw %}
# Tutorial: Building and Extending Your Dashboard

This walkthrough takes you from zero to a live dashboard.  By the end you will have:

1. Started the dev server and seen charts on real Chicago 311 data
2. Understood how data flows from your pipeline to the browser
3. Changed an existing chart
4. Added a filter backed by the Zustand store
5. Added a new tab — framed as an agent task you hand to an LLM
6. Shipped the dashboard to a public Cloudflare Pages URL

File paths in this part are relative to `dashboard/` unless marked otherwise.

Before you start, make sure you've completed the [computer setup guide](https://github.com/dsi-clinic/the-clinic/blob/main/tutorials/clinic-computer-setup.md) and have **Make** plus **Docker** working on your machine.  (The dashboard pathway is built and supported for projects generated with `docker=yes`.  If your project was generated with `docker=no`, the `dashboard-*` Make targets call `npm` directly instead — that path is best-effort and needs **Node 22+** installed on your machine.)

---

## Step 1: Run It

From a terminal on your machine (not inside a Docker container), pull the example datasets from Box, then start the dev server:

```bash
make dashboard-data
make dashboard-dev
```

Open http://localhost:5173.  You should see a dashboard with global controls (a request-type picker and a year-range slider) and three tabs: **Trends** (stat tiles plus trend and breakdown charts), **Map** (a choropleth of requests per community area), and **SQL** (a live query console).  Everything queries the parquet files that `make dashboard-data` just placed in `public/data/`.

> **Troubleshooting.** If `make dashboard-dev` errors with "Docker not found", make sure Docker Desktop is running, then run `make dashboard-install && make dashboard-dev` once to install deps inside the container.  If it errors with `npm: not found`, your project was generated with `docker=no` — install Node 22+ (there is no container in that configuration).  See `dashboard/README.md` for the full command reference.

---

## Step 2: How Data Flows

```
pipeline → parquet → Box public static link
                              ↓
                      data.manifest.json
                              ↓
                      scripts/pull_data.py
                              ↓
                      public/data/*.parquet   (max 150 MB total)
                              ↓
                      DuckDB-wasm (in the browser)
                              ↓
                      useQuery() hook → PlotFigure / MapLibre
```

**The example datasets** come from Box via the manifest: `reqs_311` (a toy sample of ~1.6M Chicago 311 service requests: `creation_date, status, type_of_service_request, community_area, …`) and `community_areas` (Chicago's 77 community areas as GeoParquet, with a MapLibre-ready `geometry_geojson` column).  Their full schemas live in `data/dictionary/`.

**For real project data**, the workflow is:

1. In your pipeline, call `export_dataset(df, "my_dataset")` from `src/<module>/dashboard_export.py` (project root, not `dashboard/src/`).  This writes `dashboard/public/data/my_dataset.parquet` and a data dictionary to `dashboard/data/dictionary/my_dataset.{json,md}`.
2. Upload the parquet to Box and copy the **direct-download** static link.
3. Add an entry to `data.manifest.json`:
   ```json
   {"name": "my_dataset", "url": "https://uchicago.box.com/shared/static/..."}
   ```
4. Run `make dashboard-data` to pull the file into `public/data/`.

The data dictionary (committed JSON + Markdown) documents every column's type, null count, unique-value count, and range (plus sample values if you export with `include_samples=True` — off by default, since dictionaries are committed to git).  Hand it to an LLM instead of pasting raw data — see Step 5.

**DuckDB views** — every manifest entry is registered at startup as a view named after the file stem.  A query like `SELECT * FROM reqs_311 LIMIT 5` or `SELECT * FROM my_dataset WHERE category = 'A'` just works.

{% endraw %}
{% if cookiecutter.examples in ['data-science', 'data-science-and-dashboard'] %}
---

## Step 2b: Send Your Pipeline Output to the Dashboard

In Part 1, Step 7 you ran the full pipeline in a notebook and built `results_df` from the `"per_item"` part of `evaluation.json`.  Export it for the dashboard from that same notebook:

```python
from {{ cookiecutter.code_directory }}.dashboard_export import export_dataset

export_dataset(results_df.reset_index(), "results")
```

(`reset_index()` turns the input keys from the index into a regular column, so they become queryable.)

This writes `dashboard/public/data/results.parquet` and a data dictionary to `dashboard/data/dictionary/results.{json,md}`.  The dashboard only creates a view for datasets listed in `dashboard/data.manifest.json`, so add an entry with an empty URL for now (`pull_data.py` skips entries with no URL):

```json
{ "name": "results", "url": "" }
```

Then, in a terminal on your machine (not the container shell from Part 1), run `make dashboard-dev`, open the **SQL** tab, and query it: `SELECT * FROM results LIMIT 10`.

The parquet is git-ignored, so teammates and CI won't see it yet.  Ask your mentor to upload it to Box and fill in the `url` (project-root `PROJECT_SETUP.md`, Dashboard step 4).  After that, `make dashboard-data` pulls it for everyone.

---

{% endif %}
{% raw %}
---

## Step 3: Change a Chart

Open `src/pages/OverviewPage.tsx` and find the **Requests per month** card: the `<PlotFigure options={{ ... }} />` whose `marks` array holds a `Plot.areaY`, a `Plot.lineY`, and a `Plot.ruleY`.  The `options` prop is a plain [Observable Plot](https://observablehq.com/plot/) spec — edit it, save, and the browser hot-reloads.

Try two edits:

1. **Make it a step chart.**  Inside the `Plot.lineY(monthly, { ... })` options, add a line next to `strokeWidth: 2,`:

   ```tsx
   curve: 'step',
   ```

2. **Add a dot for each month.**  Marks draw in array order, so add this after the `Plot.lineY(...)` entry and before `Plot.ruleY([0])`:

   ```tsx
   Plot.dot(monthly, {
     x: (d: { month: string }) => new Date(d.month),
     y: 'n',
     fill: ACCENT,
   }),
   ```

`options` takes the plain spec object — `PlotFigure` calls `Plot.plot()` for you.  `monthly` is the result of the `useQuery<...>(sql)` call near the top of the file: an array of typed row objects, one per month.

> **Where do column names come from?** Read `data/dictionary/reqs_311.json` — it lists every column with its type and value ranges.  Never guess column names; always check the dictionary first.

---

## Step 4: Add a Filter

You will add a **Status** picker (Completed / Open) next to the existing request-type picker, and make every chart respect it.  Filters that apply across tabs live in the Zustand store at `src/store/filters.ts`; every chart builds its SQL `WHERE` clause with the `filterSql()` helper in the same file.  That is the whole trick: add the filter to the store and to `filterSql`, and every chart picks it up.

**1. Extend the store.**  In `src/store/filters.ts`, add two fields to the `FiltersState` interface and two entries to the `create(...)` call, following the pattern of `requestType` / `setRequestType`:

```ts
interface FiltersState {
  // ...existing fields...
  status: string
  setStatus: (status: string) => void
}

export const useFilters = create<FiltersState>((set) => ({
  // ...existing fields...
  status: 'All',
  setStatus: (status) => set({ status }),
}))
```

**2. Teach `filterSql` about it.**  Same file.  Add a `status` parameter after `yearRange`, and a clause for it after the existing `requestType` clause:

```ts
export function filterSql(
  requestType: string,
  { start, end }: YearRange,
  status: string,
  prefix = '',
): string {
  // ...existing clauses...
  if (status !== 'All') {
    clauses.push(`${prefix}status = '${status.replaceAll("'", "''")}'`)
  }
  return clauses.join(' AND ')
}
```

Save, and TypeScript flags every caller of `filterSql` — there are four, in `src/pages/OverviewPage.tsx` and `src/pages/MapPage.tsx`.  That is exactly the list of places the new filter has to reach.

**3. Update the callers.**  In each of those two files, read `status` from the store and pass it through:

```ts
// OverviewPage.tsx
const { requestType, yearRange, status } = useFilters()
const where = filterSql(requestType, yearRange, status)
const whereAllTypes = filterSql('All', yearRange, status)
```

```ts
// MapPage.tsx — `status` joins the existing useFilters() destructure, and both
// filterSql calls gain it before the 'r.' prefix:
filterSql(requestType, yearRange, status, 'r.')
```

**4. Add the picker.**  In `src/App.tsx`, read `status` and `setStatus` from `useFilters()` alongside the existing fields, then query the options.  Options always come from the data, never from a hardcoded list.  Vacant-building reports have a `NULL` status (see `data/dictionary/reqs_311.json`), so leave those out:

```tsx
const { data: statusRows } = useQuery<{ status: string }>(
  'SELECT DISTINCT status FROM reqs_311 WHERE status IS NOT NULL ORDER BY status',
)
const statuses = ['All', ...(statusRows ?? []).map((r) => r.status)]
```

Then add the picker right after the `<RangeSlider ... />`, inside the same controls `<div>`:

```tsx
<Picker label="Status" selectedKey={status} onSelectionChange={(key) => setStatus(String(key))}>
  {statuses.map((s) => (
    <Item key={s}>{s}</Item>
  ))}
</Picker>
```

Save.  A Status picker appears; choose **Open** and the stat tiles, the trend chart, and the map all update together.  (The **Completed** tile drops to 0% — every request in view is open.)

The SQL tab is the one exception: it runs whatever you type, so the global filters do not apply there.

---

## Step 5: Add a Tab (Agent Task)

Adding a full tab is a good task to hand to an LLM.  Prepare two files:

- `AGENTS.md` — the hard rules for this codebase (no backend, Spectrum-only components, query via `useQuery`, etc.)
- `data/dictionary/<name>.json` — the schema of the dataset you want to query

Then prompt your agent:

> Read `dashboard/AGENTS.md` and `dashboard/data/dictionary/reqs_311.json`.  Create `dashboard/src/pages/StatusTab.tsx` that shows a line chart of monthly request counts broken down by `status`.  Add it as a new tab in `dashboard/src/App.tsx`.

The agent has everything it needs: the rules, the column types, the patterns from `OverviewPage.tsx` and `MapPage.tsx`, and the `useQuery` / `PlotFigure` primitives.

After the agent writes the files:

1. Check the dev server — the new tab should appear immediately.
2. Run `make dashboard-build` to make sure TypeScript compiles cleanly.

---

## Step 6: Ship

Commit your changes on a branch, push it, and open a pull request on GitHub:

```bash
git checkout -b update-dashboard
git add dashboard/
git commit -m "feat: update dashboard"
git push -u origin update-dashboard
```

GitHub Actions runs automatically on the pull request:

1. Pulls data from Box via `scripts/pull_data.py` (fails fast if total exceeds 150 MB).
2. Runs `npm ci && npm run build`.
3. Runs the Playwright smoke tests (all three tabs render; the filter changes the numbers).
4. Deploys a preview to Cloudflare Pages and comments the link on the pull request.

When the pull request is merged into `main`, the same steps run again and deploy to `https://<slug>-dashboard.pages.dev`.

> **One-time setup required** before the first deploy.  Ask your mentor to follow the Cloudflare and Box setup steps in the project-root `PROJECT_SETUP.md`.

---

## Quick Reference

### Commands

| Command | What it does |
|---|---|
| `make dashboard-install` | Install Node dependencies |
| `make dashboard-dev` | Dev server at localhost:5173 |
| `make dashboard-build` | Production build to `dist/` |
| `make dashboard-data` | Pull parquet files from Box |
| `npm run test:e2e` | Playwright smoke tests (needs Node + one-time `npx playwright install --with-deps chromium`; in docker=yes projects, CI runs these for you) |

### Where things live

| Path | Purpose |
|---|---|
| `src/pages/` | One file per tab |
| `src/store/filters.ts` | Cross-tab filter state (Zustand) + `filterSql()` |
| `src/lib/duckdb.ts` | DuckDB-wasm singleton and query helper |
| `src/lib/useQuery.ts` | React hook wrapping the query helper |
| `src/components/PlotFigure.tsx` | Observable Plot → React wrapper |
| `data/dictionary/` | Per-dataset schema JSON + Markdown |
| `data.manifest.json` | Box URLs for remote datasets |
| `public/data/` | Local parquet files (git-ignored; pulled from Box) |

### Useful links

- [Observable Plot docs](https://observablehq.com/plot/)
- [React Spectrum components](https://react-spectrum.adobe.com/react-spectrum/)
- [MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/)
- [DuckDB-wasm](https://duckdb.org/docs/api/wasm/overview)
- [Clinic coding standards](https://github.com/dsi-clinic/the-clinic/blob/main/coding-standards/coding-standards.md)

---

## What to Do Next

- **Explore the 311 data.** Use the **SQL** tab to run queries live against the parquet views — it is the fastest way to prototype the SQL for a new chart before writing any code.
- **Export your first real dataset.** Run `dashboard_export.py` on a DataFrame from your pipeline and add it to the manifest.
- **Hand a tab to an LLM.** Follow Step 5 with your real data dictionary and see how quickly a new visualization comes together.
- **Ask your mentor** if you need help with the one-time Cloudflare or Box setup, or if the CI deploy step fails.
{% endraw %}
{% endif %}
