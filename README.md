# MeterWise - Electricity Use Analytics

MeterWise is a Python project for organizing, analyzing, and visualizing electricity-use data. The repository is set up for a local analytics workflow using pandas, Polars, DuckDB, PyArrow, Pandera, Streamlit, and pytest.

## Features

- Load and prepare electricity meter data
- Validate raw meter readings
- Analyze consumption patterns
- Generate reusable reports
- Build interactive analytics with Streamlit

The source, scripts, reports, raw data, and tests directories are intended for the components of this workflow as it is developed.

## Project structure

```text
raw/          Source and meter data
src/          Application and analysis modules
scripts/      Data processing and reporting scripts
reports/      Generated analysis output
tests/        Automated tests
requirements.txt
LICENSE
```

Generated files and local data should not be committed when they contain sensitive or unnecessary information.

## Requirements

- Python 3.10 or newer
- pip

## Setup

Clone the repository and create a virtual environment:

```powershell
git clone https://github.com/AyushBoghara/MeterWise-Electricity-Use-Analytics.git
cd MeterWise-Electricity-Use-Analytics

py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

On macOS or Linux:

```bash
git clone https://github.com/AyushBoghara/MeterWise-Electricity-Use-Analytics.git
cd MeterWise-Electricity-Use-Analytics

python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Usage

Place source meter data in `raw/`. Application modules can be added under `src/`, repeatable processing commands under `scripts/`, and generated output under `reports/`.

Once the project scripts and Streamlit application are implemented, run them from the repository root. For example:

```powershell
python scripts\<script-name>.py
streamlit run src\<app-name>.py
pytest
```

Replace the placeholder script and application names with the actual file names.

## Testing

Run the test suite with:

```bash
pytest
```

Add tests under `tests/` for data validation, transformations, calculations, and application behavior.

## Dependencies

- [pandas](https://pandas.pydata.org/) - tabular data analysis
- [Polars](https://pola.rs/) - fast DataFrame processing
- [DuckDB](https://duckdb.org/) - embedded analytical queries
- [PyArrow](https://arrow.apache.org/docs/python/) - columnar data interoperability
- [Pandera](https://pandera.readthedocs.io/) - DataFrame schema validation
- [Streamlit](https://streamlit.io/) - interactive web applications
- [pytest](https://docs.pytest.org/) - automated testing

## Contributing

Contributions are welcome. Please keep changes focused, follow the existing project structure, add or update tests for behavior changes, and document new scripts or commands.

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.