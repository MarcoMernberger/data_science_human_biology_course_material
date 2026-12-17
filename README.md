# Data Science with Python for Biomedical Students

A one-week block course (5 days, 10 blocks) for bachelor students with a background in biology and no
programming experience. You learn to use Python as a tool for biomedical data analysis, with AI
assistants as part of the workflow, and above all to check code and results.

**All data in this course are simulated.** They imitate a colorectal cancer study (CRC-P53) but
contain no real patient data.

## Getting started

1. Install the environment as described in [README_SETUP.md](README_SETUP.md)
   (German version: [README_SETUP_german.md](README_SETUP_german.md)).
2. Run the setup test, `notebooks/00_setup_test.ipynb`, once.
3. Open `notebooks/Table_of_Contents.ipynb`. It links to every lecture, hands-on and practice
   notebook.

## Work in your own copy

Never work directly in `notebooks/`. Copy the folder of the day to `my_work/`, for example
`my_work/day01/`, and work there. Keep this depth (`my_work/dayNN/`), because the notebooks load their
data with relative paths (`../../data/...`). The folder `my_work/` is ignored by Git, so updates of
the course material never change your work. Details are in [README_SETUP.md](README_SETUP.md),
section "Work in your own copy".

## Folders

| Folder | Content |
|---|---|
| `notebooks/` | lecture, hands-on and practice notebooks, and the table of contents |
| `data/` | the simulated datasets; `data/README.md` describes every file |
| `assets/` | figures used in the notebooks |
| `outputs/` | figures and files that your notebooks write |
