# Wind Power Generation Forecasting — Final Project

The final project repository for wind-power generation forecasting. It contains a Jupyter notebook with the forecasting workflow.

## Project contents

Final forecasting notebook; analysis and model experimentation captured in notebook cells. Dataset paths and required Python packages should be checked in the notebook before running.

## Technology and data

Python, Jupyter Notebook and the libraries imported by the notebook.

## Running the analysis

1. Clone the repository and inspect the notebook or task notes.
2. Create and activate a Python virtual environment.
3. Install Jupyter and the packages imported by the notebook (the repository does not currently provide a verified dependency lock/requirements file).
4. Open the `.ipynb` file in Jupyter or VS Code. For the week-two `.txt` export, inspect the contents first; it may require conversion before opening as a notebook.

```bash
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows: .venv\\Scripts\\activate
python -m pip install jupyter pandas numpy scikit-learn matplotlib
jupyter notebook
```

## Reproducibility notes

- Keep original datasets unchanged and document any cleaning or feature-engineering steps.
- Record package versions, random seeds, train/test splits and evaluation metrics when adding model results.
- Do not claim forecasting accuracy unless it is measured and reproducible from the notebook.

## License

All rights are reserved. See [LICENSE](./LICENSE) for viewing and evaluation restrictions.

## Author

**Dev Raj** · [GitHub](https://github.com/Dev-raj3868)
