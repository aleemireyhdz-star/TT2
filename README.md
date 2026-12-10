# CDMX Flood Monitoring & ML-Based Risk Prediction

**ESP32 · Hydrostatic Level Sensing · SD Logging · Python/Flask · Random Forest Regression**

English | [Español](README.es.md)

An academic IoT prototype for water-level monitoring and flood-risk estimation using machine learning. It integrates a hydrostatic level transmitter, ESP32 acquisition and a Random Forest regression model, combining location risk with sensor measurements to display alerts on a web dashboard.

Developed at UPIITA–IPN by **[Alejandro Emiliano Reyes Hernández](https://github.com/aleemireyhdz-star)**, **Armando Rodríguez Blanco** and **[Sergio Zaldívar Díaz](https://github.com/serchzal)** as a Mechatronics Engineering degree project, from 2024 through the final defense in January 2026. Original academic title: *Sistema de detección de inundaciones con predicción inteligente y sensores IoT*.

![Electronics and power integration inside the prototype enclosure](docs/assets/electronics-integration.jpg)

*Electronics and power assembly of the prototype: charge controller, battery, ESP32 boards, SD interface, power converters, wiring and fuses.*

## Engineering work

- **Acquisition:** an ESP32 reads a hydrostatic water-level transmitter's 4–20 mA signal through a 150 Ω shunt, averages 1,000 ADC readings, and records voltage and percentage to an SD card.
- **Integration:** HTTP telemetry connects the embedded device to a Flask API and a web dashboard with a map and alert state.
- **Physical prototype:** integration of electronics, battery/solar power, an enclosure, a support structure, and a one-axis solar tracker. The final report documents historical water tests over 0–55 cm.

### Team contributions

| Contributor | Main responsibilities |
| --- | --- |
| Emiliano | Main support-structure design and CAD; electronics and power integration; sensor-acquisition firmware; prototype assembly and staged hardware checks. |
| Armando | Energy-system design, including solar generation, tracking and battery storage; dataset processing, predictive model, alert logic and web dashboard; verification of the alert implementation and introduction of the VS Code/GitHub workflow. |
| Sergio | Measurement-system and sensor-mount design; data communication/storage architecture; solar-tracker mechanism design, 3D printing and firmware; Wi-Fi telemetry implementation and connectivity checks. |

The table identifies each contributor's main responsibilities across design and implementation. Component selection, SD logging, integration tests and final refinements involved shared work and collaboration in pairs.

### Emiliano's contribution

| Area | Contribution |
| --- | --- |
| Mechanical design | Main support-structure proposal, calculations and CAD; adaptation and assembly of the reduced physical prototype. |
| Electronics and integration | Schematics/PCB routing, power integration, soldering, wiring and staged checks; collaborative component selection and refinements. |
| Acquisition firmware | Development and implementation of the sensor-acquisition firmware, with subsequent refinements through joint testing and review. |
| Collaboration | System integration, SD logging, repository publication/documentation and participation in visualization changes. |

<details>
<summary>Prototype overview, water-test setup and PCB component placement</summary>

![Panel, tracker mechanism and electronics enclosure of the prototype](docs/assets/prototype-overview.jpg)

*Panel, tracking mechanism and open electronics enclosure of the prototype.*

![Hydrostatic water-level transmitter immersed in a test container](docs/assets/water-sensor-test.jpg)

*Hydrostatic water-level transmitter in the water-test setup.*

![Component-placement drawing for the prototype PCB](docs/assets/pcb-component-layout.png)

*PCB component placement: two ESP32 module footprints, an SD interface and connection points. This export is a placement drawing; see the media notes for source details.*

[Open the vector PDF](docs/assets/pcb-component-layout.pdf) · [Media provenance and preparation](docs/assets/README.md)

</details>

## Data path

```mermaid
flowchart TD
    A["CDMX Flood Risk Atlas"] --> P["Preprocessing + Random Forest training"]
    P -->|"Processed data + trained model"| R["Risk scoring: lookup + model fallback"]
    C["Configured coordinates"] --> R
    S["Hydrostatic level transmitter: 4–20 mA"] --> E["150 Ω shunt + ESP32"]
    E --> D["SD: voltage, percentage, uptime"]
    E -->|"HTTP POST /ingest"| F["Flask API"]
    R -->|"Risk score"| F
    F -->|"GET /api/status"| W["Web dashboard"]
```

The predictive component uses processed data from the [CDMX Flood Risk Atlas](https://datos.cdmx.gob.mx/es/dataset/atlas-de-riesgo-inundaciones) to train a Random Forest model that estimates a location's risk score from its latitude and longitude. Its training target is calculated from the dataset's rainfall-intensity and floodable-area categories.

At runtime, the system retrieves the score from a nearby dataset record when one is available and otherwise uses the trained model, then combines the resulting risk category with sensor levels 0–3 to determine the alert.

The firmware waits **10 seconds after each cycle**, in addition to acquisition/network time. The dashboard polls every **2 seconds**. The published firmware transmits voltage and percentage, rather than a continuous water height in centimeters.

## Run a local software demonstration

The local review reported a working Python 3.12.14 configuration with the direct dependencies in [requirements-review-py312.txt](requirements-review-py312.txt). It differs from the original [requirements.txt](requirements.txt): NumPy is 1.26.4 and scikit-learn is 1.7.2, matching the serialized model's reported training version. It is not a complete environment lock.

```bash
git clone https://github.com/aleemireyhdz-star/TT2.git
cd TT2
python -m venv .venv
```

PowerShell, with Python 3.12:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-review-py312.txt
.\.venv\Scripts\python.exe -m flask --app src/Flask_Server.py run --host 127.0.0.1 --port 5000
```

On macOS/Linux, use `.venv/bin/python` for the same install and Flask commands. Open `http://127.0.0.1:5000`. The software demo can receive example readings without an ESP32; the map uses external Leaflet/OpenStreetMap resources.

Send a simulated reading from a second terminal. In PowerShell:

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:5000/ingest -ContentType "application/json" -Body '{"v":0.78,"pct":7.5}'
Invoke-RestMethod -Uri http://127.0.0.1:5000/api/status
```

In a macOS/Linux shell:

```bash
curl -X POST http://127.0.0.1:5000/ingest -H "Content-Type: application/json" -d '{"v":0.78,"pct":7.5}'
curl http://127.0.0.1:5000/api/status
```

This example supplies a simulated reading. Its voltage maps to sensor level 2; the alert color depends on the configured zone. It does not exercise the ADC, SD card or wireless link.

The location is configured manually (no GPS), and the voltage thresholds were obtained from water-height experiments on the prototype. A replica needs explicit coordinates and its own measured thresholds; see the bilingual [hardware and replication notes](docs/replication-notes.md).

For a physical implementation, configure the board, Wi-Fi and server connection in [Sensor.ino](Sensor.ino) locally, and keep connection credentials out of future commits.

## Verification and scope

The repository documents the January 2026 prototype and later software improvements separately.

| Evidence | Scope |
| --- | --- |
| Historical prototype | The project team confirms firmware compilation and physical operation for the defense. Photos and the final report document the assembly and water tests. |
| Post-defense software checks | **21 Python test methods with subtests and 3 JavaScript tests** passed in the recorded Linux environment, exercising API validation, state transitions and dashboard logic. |
| Random Forest evaluation | Re-running the training script gave **R² 0.6944** and **RMSE 5.5829 score points** for the documented random split and calculated risk target. |

The model predicts a risk score calculated from the atlas indicators; it has no field validation establishing future-flood forecasting, calibrated probability or lead time. The recent automated suite does not cover browser rendering or physical telemetry.

[Run the software checks](docs/api-validation.md) · [Detailed verification record](docs/verification.md) · [Hardware and replication assumptions](docs/replication-notes.md)

## Explore the implementation

- [ESP32 acquisition](Sensor.ino)
- [Flask API](src/Flask_Server.py)
- [Predictive risk scoring and alert rules](src/Realtime.py)
- [Dataset processing](src/procesar_dataset.py) and [Random Forest training](src/Modelo.py)
- [Historical diagnostic scripts](tests/) — see the verification notes before interpreting their output.
- **Public data source:** [Atlas de riesgo – Inundaciones](https://datos.cdmx.gob.mx/es/dataset/atlas-de-riesgo-inundaciones), published by the Secretaría de Gestión Integral de Riesgos y Protección Civil (SGIRPC) through CDMX Open Data. The public source data is processed for this implementation's risk-score calculation and model training.

## Press and media coverage

The project was featured in institutional announcements, news reporting and university-focused media coverage.

- **Instituto Politécnico Nacional:** [Official release in English](https://www.ipn.mx/english/press-releases/view-press-release.html?y=2026&n=10&t=18) · [Comunicado oficial en español](https://www.ipn.mx/imageninstitucional/comunicados/ver-comunicado.html?y=2026&n=9).
- **Gaceta Politécnica:** [Issue 1932, 15 March 2026, pp. 22–24 (Spanish PDF)](https://www.ipn.mx/assets/files/imageninstitucional/docs/gaceta-quincenal/2026/03/g-1932.pdf#page=22). Feature on the prototype and its developers.
- **Canal Once / Once Noticias (Spanish):** [Official report and interviews](https://oncenoticias.digital/once-lab/ingenieria-politecnica-para-alertar-inundaciones-en-minutos/543440/) · [TV segment shared on Facebook](https://www.facebook.com/watch/?v=1560518291828714). Coverage of the prototype and its developers.
- **TV Mexiquense (Spanish):** [TV interview about the prototype](https://youtu.be/KQ_ejGe91zY). Recorded on 5 March 2026 and shared with permission, with audiovisual credit to TV Mexiquense.
- **Generación Universitaria · EL UNIVERSAL:** [Coverage of the flood-monitoring prototype](https://www.generacionuniversitaria.com.mx/campus/alumnos-del-ipn-desarrollan-sistema-de-deteccion-de-inundaciones/).
