---
name: check-template
description: Verify this Cookiecutter template after editing prompts, generated files, or generation hooks.
---

# Check the template

For changes to the Python hook, run `uvx ty check hooks` from the template root.

Render into a fresh temporary directory from the template root. Use `cookiecutter`
in place of `uvx cookiecutter` if it is already installed.

```bash
output_dir=$(mktemp -d)
uvx cookiecutter . --no-input --output-dir "$output_dir" python_version=3.12
uvx cookiecutter . --no-input --output-dir "$output_dir" \
  project_name="Minimal project" python_version=3.12 \
  use_type_checking=n use_pre_commit=n
```

Check that the generated files and `AGENTS.md` match the selected tooling. For
changes to how the options interact, render with each optional tool enabled on
its own as well. For generated Python changes, use the Ruff and type checks
documented by the rendered project.
