# QML Impact Investing ROI Calculator

A reproducible quantum machine learning prototype for exploring community investment priorities. The project combines community-level indicators, classical preprocessing, a simulated quantum circuit, and baseline comparisons to rank potential investments by expected return, risk, and social impact.

## Project motivation

Impact investors often need to balance financial performance with measurable community benefit. This project explores whether a hybrid quantum-classical workflow can help organize that decision process. The example is inspired by community needs in Camden, New Jersey, including education, food insecurity, housing, healthcare, transportation, employment, clean water, energy efficiency, and public spaces.

This is an educational research prototype. It uses synthetic data and a simulated quantum device; it does not claim quantum advantage and should not be used as financial advice.

## What the notebook does

- Generates reproducible synthetic community and investment data.
- Handles missing values and standardizes features with `StandardScaler`.
- Uses PCA to reduce the feature set to six components that can be encoded into a six-qubit circuit.
- Trains a PennyLane-based variational quantum model.
- Compares the quantum model with a classical Ridge regression baseline.
- Scores and ranks possible community investment projects.
- Exports model artifacts for reproducibility.

## Repository contents

```text
.
├── Impact_Investing_QML.ipynb
├── README.md
├── requirements.txt
├── LICENSE
└── docs/
    └── Impact_Investing_QML_Algorithm.pdf
```

## Run locally

1. Install Python 3.10 or newer.
2. Download or clone this repository.
3. Open a terminal inside the project folder.
4. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

   On Windows, use `.venv\Scripts\activate` instead.

5. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

6. Start Jupyter:

   ```bash
   jupyter notebook
   ```

7. Open `Impact_Investing_QML.ipynb` and choose **Run All**.

## Method overview

The workflow first preprocesses community features without leaking information from the test set. PCA maps the standardized inputs to six components. Those components are angle-encoded into a simulated quantum circuit built with PennyLane. A variational circuit produces predictions that are evaluated on held-out data and compared against a classical baseline. The final section applies the fitted workflow to an illustrative community scenario and ranks candidate investments.

## Limitations and next steps

- Replace synthetic training labels with verified community, investment, and outcome data.
- Evaluate multiple communities and conduct sensitivity analysis.
- Add uncertainty estimates and fairness checks.
- Test additional classical baselines before interpreting any quantum-model performance.
- Validate the scoring framework with finance and community-development experts.

## Author

Hasika Arkala

