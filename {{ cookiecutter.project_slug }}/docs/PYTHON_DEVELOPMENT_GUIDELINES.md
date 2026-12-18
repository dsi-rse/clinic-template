# Python Development Guidelines

## Environment management
{% if cookiecutter.cluster == 'yes' %}- This project is designed to run on the DSI cluster.
- Use micromamba to build and manage conda environments.
{% else %}- Manage the Python environment with uv.
- Manage additional dependencies with Docker.
{% endif %}
## Repo structure
- Core Python code lives in src/{package-name}/.

### Runnable Python scripts
- Runnable scripts live in scripts/.
- Runnable scripts should use argparse.
- Core functionality that is needed for runnable scripts should be imported from {package-name}.
- All scripts should be documented in scripts/README.md.
- Scripts that users and developers may have to run regularly should be runnable via a `make` command, specified in the Makefile.

### Python notebooks
- Python notebooks live in notebooks/
- Core functionality that is needed for notebooks should be imported from {package-name}

### Data
- Data should be read from the directory specified in settings.DATA_DIR.{% if cookiecutter.data_dir != 'none' %} Generated results are written to DATA_DIR/output/.{% endif %}
  - DATA_DIR should have a documented and well-organized structure that clearly distinguishes different types of files.
  - Runnable scripts can take data input and output paths as arguments, but should have defaults that are standard locations in DATA_DIR.

## Code quality & conventions
- Code should follow the standards described here: https://clinic.ds.uchicago.edu/coding-standards/coding-standards.html.
- All code must pass the [`ruff`](https://docs.astral.sh/ruff/) rules as defined in pyproject.toml.
  - `ruff` should be run before each commit via [`pre-commit`](https://pre-commit.com/). If it fails, the commit will be blocked and the user will be shown what needs to be changed.
{% if cookiecutter.cluster == 'yes' %}  - To check for errors locally, first ensure that `pre-commit` is installed by running `pip install pre-commit` followed by `pre-commit install`. Once installed, check for errors by running: `pre-commit run --all-files`.
{% else %}  - To check for errors locally, run `uv run pre-commit install` once. Then check for errors by running: `uv run pre-commit run --all-files`.
{% endif %}
