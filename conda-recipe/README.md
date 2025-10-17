Conda recipe for duckdb_extensions

Build locally:

1. Install conda-build (e.g. `conda install -n base conda-build -y`).
2. From the repository root run:

   conda-build conda-recipe

This will create a conda package in your conda-bld directory. To install the built package:

   conda install --use-local duckdb-extensions

Notes:
- The recipe is configured as noarch: python and uses pip to install the project.
- Source is pulled from the GitHub repository by tag/commit `1.3.2`. If you want to build from the working tree, replace the `source` section in `meta.yaml` with a `path: ..` entry when running conda-build from the `conda-recipe` directory.
