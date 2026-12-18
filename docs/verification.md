# Verification record and known limitations

[Project overview](../README.md) · [Resumen en español](../README.es.md)

## Evidence and reference

This record summarizes the project team's local review, `Revision_local_TT2.md`, from **October 2026**. The [academic commit](https://github.com/aleemireyhdz-star/TT2/commit/98920f97510750bad523c46adedeeedd7b159b4f) is the reference for the original implementation.

The results below are **reported local-review results**. The underlying harnesses, JSON records and execution logs referenced by that report have not been included in this repository; they must be added in a sanitized, reviewable form before this record becomes a self-contained reproduction package. Private filesystem paths and personal material are omitted.

The team's original working copy, Git index and published model were preserved. Tests and retraining used separate copies. No firmware was flashed, public server started or tunnel created. The review exercised Flask's test client rather than the full browser/hardware path.

## Environment

The reported platform was Windows 11 AMD64 with Python 3.12.14.

| Direct dependency | Academic requirements | Review phase A | Review phase B |
| --- | --- | --- | --- |
| scikit-learn | 1.3.2 | 1.3.2 | 1.7.2 |
| pandas | 2.1.4 | 2.1.4 | 2.1.4 |
| NumPy | 1.24.4 | 1.26.4 | 1.26.4 |
| matplotlib | 3.8.2 | 3.8.2 | 3.8.2 |
| Flask | 3.0.0 | 3.0.0 | 3.0.0 |
| joblib | 1.3.2 | 1.3.2 | 1.3.2 |

Installing the original requirements with Python 3.12 and wheels only failed because NumPy 1.24.4 had no compatible wheel in that attempt. This does not establish failure on every Python version.

Both alternative configurations passed `pip check`. The published pickle loaded in phase A with a scikit-learn version warning identifying 1.7.2 as its training version; it loaded in phase B without that warning. The original environment used for the final presentation was not reconstructed.

[requirements-review-py312.txt](../requirements-review-py312.txt) records the six direct versions from phase B. Complete transitive version locks and verification on other operating systems remain pending. The local launch command in the README is a loopback-only demonstration procedure; that CLI/browser launch was not part of the reported Flask test-client checks.

## API checks

The actual `Flask_Server` application was imported and tested with `app.test_client()`.

| Check | Reported observation |
| --- | --- |
| GET `/` | HTTP 200 with the real HTML template. |
| Initial GET `/api/status` | GRIS (gray), unknown zone, score 0, sensor level -1 and a waiting message. |
| POST/GET `/api/coords` | Coordinates were saved and read back in the disposable copy. |
| Voltage 0.65 / 0.72 / 0.78 / 0.85 V | Levels 0 / 1 / 2 / 3. For the tested ALTO (high) zone, the corresponding alerts were VERDE (green) / AMARILLO (yellow) / ROJO (red) / ROJO (red). |
| Each boundary ±0.000001 V | Nine comparisons matched the thresholds below. |

There were **13 explicit sensor-level checks**, not 13 checks covering every component.

| Sensor level | Voltage rule |
| --- | --- |
| 0 | v ≤ 0.695 V |
| 1 | 0.695 V < v ≤ 0.759 V |
| 2 | 0.759 V < v ≤ 0.812 V |
| 3 | v > 0.812 V |

The current server classifies **voltage**, not the supplied percentage. Coordinates drive geographic scoring; rainfall intensity is part of the derived dataset rather than a live weather input.

### Reproduced edge cases in the academic snapshot

The subsequent [API validation update](api-validation.md) addresses the request-validation and sample-state behaviors below. This section retains the October 2026 observations for the academic reference, rather than describing those defects as current behavior on the updated branch.

- Missing, textual or malformed ingestion values can return HTTP 200/`ok:true` while leaving the previous state untouched.
- Out-of-range values, booleans and non-finite numbers are not consistently rejected.
- JSON arrays can trigger HTTP 500 because handlers expect objects.
- The geographic check uses a bounding rectangle and only warns for out-of-range coordinates; those coordinates can still be saved and scored. Non-finite coordinates can also lead to invalid state or errors.
- A coordinate change does not replace the previous alert result until another ingestion.
- Code inspection shows no sensor-reading expiry in the current status response. The frontend refresh time reflects polling, rather than a sensor acquisition timestamp.

These observations belong to the academic version. The later implementation and its executable regression suite are documented separately.

### Historical diagnostic scripts

Some scripts repeat alert/model logic internally and print success-style messages without asserting expected outcomes. They are diagnostics, not evidence of complete API coverage.

In particular, `python prueba_final.py` from `tests/` failed to find `modelo_predictivo.pkl`. Running it from `src/` as `python ../tests/prueba_final.py` completed, but completion alone did not validate the API. A printed expected score of 42.2 differed from the model's roughly 46.2 in that diagnostic. A future test suite should call production functions/routes and fail on mismatches.

## Model evaluation

The published training script was executed in a disposable copy with a noninteractive plotting backend. Retrained artifacts did not replace the published pickle.

| Configuration | Train/test rows | MSE | R² | RMSE |
| --- | --- | --- | --- | --- |
| scikit-learn 1.3.2, published processed CSV | 244 / 62 | 31.168269848 | 0.694422336 | 5.582854991 |
| scikit-learn 1.3.2, regenerated CSV | 244 / 62 | 31.168269848 | 0.694422336 | 5.582854991 |
| scikit-learn 1.7.2, regenerated CSV | 244 / 62 | 31.168269848 | 0.694422336 | 5.582854991 |

Parameters: 100 trees, maximum depth 10, model seed 42, 20% random test split with seed 42. Inputs: latitude/longitude. Target: `riesgo_zona_score`.

Preprocessing reduced 612 source rows to 306 processed rows; the regenerated CSV differed in bytes but matched the published DataFrame. The review counted 228 ALTO, 58 MEDIO and 20 BAJO rows.

The target is constructed as **0.6 × mapped rainfall intensity + 0.4 × mapped floodable-area percentage**, using numeric values assigned to categorical ranges. The final report describes synthetic/derived data with Atlas de Riesgos / SGIRPC / CDMX open-data background. Exact source resources, versions and preparation lineage remain unresolved.

Important interpretation:

- R²≈0.694 is a reported re-run result for this target and split, not a percentage of flood-prediction accuracy.
- RMSE is measured in score points, not a confidence interval.
- A diagnostic of the published pickle on the same 62 selected rows gave MSE 32.383710492 and R² 0.682506002. Its original training-row membership is unknown, so this is not a certified held-out evaluation of that artifact.
- At runtime, `Realtime` first looks up a nearby dataset record within 0.0001° and uses the forest when no match is found. Demonstrating an alert at a known dataset coordinate does not independently validate the forest.
- This experiment has no temporal or spatially independent holdout establishing future flood events, calibrated probabilities, lead time or field performance.

## Firmware and physical evidence

The ESP32 reads the sensor signal through a 150 Ω shunt and averages 1,000 ADC readings. The firmware sends voltage and percentage over HTTP, logs both values to the SD card with the time since startup, and waits 10 seconds after each cycle. The prototype used the default ESP32 board settings.

The prototype photographs, PCB layout and water-test setup are documented in the [project overview](../README.md#engineering-work) and the [replication notes](replication-notes.md).

## Remaining documentation and reproduction work

1. Retain the archived harness and output from the October 2026 review when available. The later [API suite and pinned test environment](api-validation.md) provide executable checks for the new implementation.
2. See the [API validation and regression testing guide](api-validation.md) for input validation, error responses and reading freshness checks introduced after the final presentation.
3. Separate local connection configuration from firmware source; rotate any exposed credential that is still in use.
