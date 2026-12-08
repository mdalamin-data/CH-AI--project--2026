## Exploratory task: Rijksmuseum data (Rembrandt)

This project is an exploratory analysis of Rijksmuseum open data, focused on
works by Rembrandt. It looks at what the data contains, how consistent it is
(for example, different spellings of the artist's name), and how errors such
as failed or empty responses are handled.

### Notebooks
- `notebooks/rijksmuseum_rembrandt_exploration.ipynb`: first exploration of the data
- `notebooks/rembrandt_name_invariants_error_handling.ipynb`: name variants and error handling

### How to run it, step by step
1. Clone this repository.
2. Install the requirements (Python, JupyterLab, pandas, requests).
3. Start JupyterLab with `jupyter lab`.
4. Open the notebooks in the `notebooks` folder.
5. Run the cells from top to bottom.

### Logs
Each run reports problems (failed requests, missing fields, unmatched names)
in the notebook output, so you can see what happened and re-run if needed.
