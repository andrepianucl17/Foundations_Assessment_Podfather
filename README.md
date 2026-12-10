# Foundations_Assessment_Podfather
Repository for Foundations of Spatial Data Science Assessment

## Reproduce the Q1 draft

Open a terminal in the SDS 2026 container and change to the repository root, where
`q1_draft.qmd` is located.

Run the cleaning notebook through the cell that writes the historical Parquet.
This command runs those cells in order and downloads any missing snapshots
from the course data server.

```bash
python - <<'PYTHON'
from pathlib import Path

import nbformat
from nbclient import NotebookClient

notebook = nbformat.read("data_prep/cleaning.ipynb", as_version=4)
export_cell = next(
    index for index, cell in enumerate(notebook.cells)
    if cell.cell_type == "code" and "panel.to_parquet(panel_final" in cell.source
)
notebook.cells = notebook.cells[:export_cell + 1]
print("Cleaning eight London snapshots. Missing CSVs will be downloaded from the course server.")
NotebookClient(notebook, kernel_name="python3", timeout=600).execute()
output = Path("data/clean/London-listings-all-snapshots.parquet")
print(f"Created {output} ({output.stat().st_size:,} bytes)")
PYTHON
```

The Q1 draft uses the shared cleaned London listings panel. It reads the September 2026 snapshot and the external datasets from URLs during rendering.
`data/raw/2026/20260917-London-listings.csv.gz`. The historical line chart uses
`data/clean/London-listings-all-snapshots.parquet`. The branch also includes the
borough boundaries, dwelling stock, stay lengths, rent benchmarks and
bibliography at the paths used by the QMD.

```bash
export PROJ_DATA=/opt/conda/share/proj
quarto check jupyter
quarto render q1_draft.qmd --execute --no-cache --to html
quarto render q1_draft.qmd --execute --no-cache --to pdf
```

Check the September count of 33,402, the London-wide rate of 8.67 per 1,000
dwellings, and the central estimate of 10,972 listings above 90 nights
with a scenario range from 7,681 to 16,139. The historical figure should show
eight snapshots from 2019 to 2026.
