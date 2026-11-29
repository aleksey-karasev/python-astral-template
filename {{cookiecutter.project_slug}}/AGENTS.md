# Agent instructions

- Run `uv sync` to install dependencies for the Python version in `.python-version`.
  Use `uv add` and `uv remove` to manage dependencies.
- After changing Python code, run `uv run ruff check .` and
  `uv run ruff format --check .`.
{%- if cookiecutter.use_type_checking == 'y' %}
- Run `uv run ty check` for type diagnostics.
{%- endif %}
{%- if cookiecutter.use_pre_commit == 'y' %}
- Run `uv run pre-commit run --all-files` to run the configured hooks.
{%- endif %}
