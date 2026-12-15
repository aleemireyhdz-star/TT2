# Flood alert system tests

English | [Español](README.es.md)

## Automated tests added after the final presentation

These tests use the real Flask routes and check the expected results. Run them from the repository root:

```bash
python -m unittest discover -s tests -p test_api_validation.py -v
node --test tests/test_dashboard.js
```

See the [API validation rules, test environment and coverage](../docs/api-validation.md). The historical scripts described below are diagnostic tools; their success messages do not show that the automated tests have passed.

This folder contains test files for checking the flood alert prediction system.

## Test files:

### `test_coordenadas_especificas.py`

- **Purpose**: Tests the requested coordinates.
- **Coordinates**: (19.4949629462, -99.1486655987).
- **Functionality**:
  - Checks whether the coordinates are within CDMX.
  - Tests all four sensor levels (0–3).
  - Analyzes alert patterns.
  - Compares results with dataset records when available.

### `test_correccion.py` (if present)

- **Purpose**: Checks the fixes for the original issues.
- **Test cases**:
  - Coordinates with a low percentage of floodable area.
  - Coordinates hardcoded in the system.
  - Coordinates outside CDMX.
  - Different sensor levels.

### `prueba_final.py` (if present)

- **Purpose**: Checks the corrected system as a whole.
- **Checks**:
  - Corrected thresholds.
  - Geographic validation.
  - Appropriate alerts.

## How to run the tests:

```bash
# From the project folder
cd /Users/armyb/Documents/TT2

# Run the specific-coordinate test
python tests/test_coordenadas_especificas.py

# Or run it from the tests folder
cd tests
python test_coordenadas_especificas.py
```

## System structure:

```
TT2/
├── src/
│   ├── Modelo.py                # Model training
│   ├── Realtime.py              # Real-time prediction system
│   ├── Flask_Server.py          # Web server
│   ├── procesar_dataset.py      # Data processing
│   ├── modelo_predictivo.pkl    # Trained model
│   └── dataset_procesado.csv    # Processed dataset
├── tests/
│   ├── README.md                # This file
│   └── test_*.py                # Test files
└── requirements.txt             # Dependencies
```

## Implemented fixes:

✅ **Corrected thresholds**: BAJO (low) ≤45, MEDIO (medium) ≤65, ALTO (high) >65.  
✅ **Geographic validation**: Warnings for coordinates outside CDMX.  
✅ **Appropriate alerts**: Rules adjusted to avoid unwarranted red alerts in zones with a low percentage of floodable area.  
✅ **20 BAJO zones (low risk)**: The dataset now includes 20 low-risk zones.  
