# Monitoreo de inundaciones y predicción de riesgo con ML en CDMX

**ESP32 · Medición hidrostática de nivel · Registro SD · Python/Flask · Regresión Random Forest**

[English](README.md) | Español

Prototipo académico IoT para monitoreo del nivel de agua y estimación del riesgo de inundación mediante aprendizaje automático. Integra un transmisor hidrostático de nivel, adquisición con ESP32 y un modelo de regresión Random Forest; combina el riesgo de la ubicación con las mediciones del sensor para mostrar alertas en una interfaz web.

Desarrollado en UPIITA–IPN por **[Alejandro Emiliano Reyes Hernández](https://github.com/aleemireyhdz-star)**, **Armando Rodríguez Blanco** y **[Sergio Zaldívar Díaz](https://github.com/serchzal)** como proyecto de titulación de Ingeniería Mecatrónica, desde 2024 hasta la defensa final en enero de 2026. Título académico original: *Sistema de detección de inundaciones con predicción inteligente y sensores IoT*.

![Integración electrónica y de alimentación dentro del gabinete del prototipo](docs/assets/electronics-integration.jpg)

*Montaje electrónico y de alimentación del prototipo: controlador de carga, batería, placas ESP32, interfaz SD, convertidores, cableado y fusibles.*

## Trabajo de ingeniería

- **Adquisición:** una ESP32 lee la señal de 4–20 mA de un transmisor hidrostático de nivel de agua mediante una resistencia de 150 Ω, promedia 1000 lecturas ADC y registra voltaje y porcentaje en una tarjeta SD.
- **Integración:** la transmisión HTTP conecta el dispositivo con una API Flask y una interfaz web con mapa y estado de alerta.
- **Prototipo físico:** integración de electrónica, alimentación con batería/solar, gabinete, estructura y seguidor solar de un eje. El reporte final documenta las pruebas realizadas con niveles de agua entre 0 y 55 cm.

### Contribuciones del equipo

| Integrante | Responsabilidades principales |
| --- | --- |
| Emiliano | Diseño y CAD de la estructura principal; integración electrónica y de alimentación; firmware de adquisición del sensor; montaje y comprobaciones de hardware por etapas. |
| Armando | Diseño del sistema energético, incluida la generación solar, el seguimiento y el almacenamiento en batería; procesamiento del dataset, modelo predictivo, lógica de alertas e interfaz web; verificación de las alertas e introducción del flujo de trabajo con VS Code/GitHub. |
| Sergio | Diseño del sistema de medición y del montaje del sensor; arquitectura de comunicación y almacenamiento de datos; diseño del mecanismo, impresión 3D y firmware del seguidor solar; implementación de telemetría Wi-Fi y comprobaciones de conectividad. |

La tabla identifica las responsabilidades principales entre diseño e implementación. La selección de componentes, el registro SD, las pruebas de integración y los ajustes finales incluyeron trabajo compartido y colaboraciones en parejas.

### Aportación de Emiliano

| Área | Aportación |
| --- | --- |
| Diseño mecánico | Propuesta de estructura principal, cálculos y CAD; adaptación y montaje del prototipo físico reducido. |
| Electrónica e integración | Esquemáticos/ruteo de PCB, integración de alimentación, soldadura, cableado y comprobaciones por etapas; selección de componentes y ajustes colaborativos. |
| Firmware de adquisición | Desarrollo e implementación del firmware de adquisición del sensor, con ajustes posteriores mediante pruebas y revisiones conjuntas. |
| Colaboración | Integración del sistema, registro SD, publicación/documentación del repositorio y participación en cambios de visualización. |

<details>
<summary>Vista del prototipo, prueba con agua y distribución de componentes de PCB</summary>

![Panel, mecanismo de seguimiento y gabinete electrónico del prototipo](docs/assets/prototype-overview.jpg)

*Panel, mecanismo de seguimiento y gabinete electrónico abierto del prototipo.*

![Transmisor hidrostático de nivel de agua sumergido en un recipiente de prueba](docs/assets/water-sensor-test.jpg)

*Transmisor hidrostático de nivel de agua en el montaje de prueba.*

![Distribución de componentes de la placa del prototipo](docs/assets/pcb-component-layout.png)

*Plano de distribución de componentes de la PCB, con las posiciones de montaje de dos módulos ESP32, la interfaz SD y los puntos de conexión. El origen del archivo y su preparación para publicarlo se explican en la documentación enlazada.*

[Abrir el PDF vectorial](docs/assets/pcb-component-layout.pdf) · [Procedencia y preparación del material](docs/assets/README.md)

</details>

## Recorrido de los datos

```mermaid
flowchart TD
    A["Atlas de Riesgo de Inundaciones CDMX"] --> P["Preprocesamiento + entrenamiento Random Forest"]
    P -->|"Datos procesados + modelo entrenado"| R["Puntaje de riesgo: consulta + predicción de respaldo"]
    C["Coordenadas configuradas"] --> R
    S["Transmisor hidrostático de nivel: 4–20 mA"] --> E["Resistencia de 150 Ω + ESP32"]
    E --> D["SD: voltaje, porcentaje y tiempo desde arranque"]
    E -->|"HTTP POST /ingest"| F["API Flask"]
    R -->|"Puntaje de riesgo"| F
    F -->|"GET /api/status"| W["Interfaz web"]
```

El componente predictivo utiliza datos procesados del [Atlas de Riesgo de Inundaciones de CDMX](https://datos.cdmx.gob.mx/es/dataset/atlas-de-riesgo-inundaciones) para entrenar un modelo Random Forest que estima el puntaje de riesgo de una ubicación a partir de su latitud y longitud. El puntaje utilizado para entrenarlo se calcula con las categorías de intensidad de precipitación y área inundable del dataset.

Durante la operación, el sistema consulta el puntaje de un registro cercano cuando existe una coincidencia y recurre al modelo entrenado en los demás casos, para después combinar la categoría de riesgo resultante con los niveles 0–3 del sensor y determinar la alerta.

El firmware espera **10 segundos después de cada ciclo**, además del tiempo de adquisición/red. La web consulta cada **2 segundos**. El firmware publicado transmite voltaje y porcentaje, en lugar de una altura continua en centímetros.

## Demostración local del software

La revisión local reportó una configuración funcional con Python 3.12.14 y las dependencias directas de [requirements-review-py312.txt](requirements-review-py312.txt). Difiere del [requirements.txt](requirements.txt) original: NumPy 1.26.4 y scikit-learn 1.7.2, versión de entrenamiento reportada por el modelo serializado. No es un bloqueo completo de todas las versiones del entorno.

```bash
git clone https://github.com/aleemireyhdz-star/TT2.git
cd TT2
python -m venv .venv
```

PowerShell, utilizando Python 3.12:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-review-py312.txt
.\.venv\Scripts\python.exe -m flask --app src/Flask_Server.py run --host 127.0.0.1 --port 5000
```

En macOS/Linux, utiliza `.venv/bin/python` para los mismos comandos. Abre `http://127.0.0.1:5000`. La demostración puede recibir lecturas de ejemplo sin ESP32; el mapa carga recursos externos de Leaflet/OpenStreetMap.

Envía una lectura simulada desde otra terminal. En PowerShell:

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:5000/ingest -ContentType "application/json" -Body '{"v":0.78,"pct":7.5}'
Invoke-RestMethod -Uri http://127.0.0.1:5000/api/status
```

En una terminal de macOS/Linux:

```bash
curl -X POST http://127.0.0.1:5000/ingest -H "Content-Type: application/json" -d '{"v":0.78,"pct":7.5}'
curl http://127.0.0.1:5000/api/status
```

El ejemplo introduce una lectura simulada. El voltaje corresponde al nivel 2; el color depende de la zona configurada. No ejercita ADC, SD o comunicación inalámbrica.

La ubicación se configura manualmente (sin GPS) y los umbrales de voltaje se obtuvieron con pruebas de altura de agua sobre el prototipo. Una réplica necesita coordenadas explícitas y umbrales medidos propios; consulta las [notas bilingües de hardware y replicación](docs/replication-notes.md).

Para una implementación física, configura localmente la placa, Wi-Fi y servidor en [Sensor.ino](Sensor.ino), y evita incluir credenciales en nuevos commits.

## Comprobaciones y alcance

El repositorio documenta el prototipo presentado en enero de 2026 y, por separado, las mejoras posteriores de software.

| Evidencia | Alcance |
| --- | --- |
| Prototipo histórico | El equipo confirma la compilación del firmware y la operación física para la defensa. Las fotos y el reporte final documentan el montaje y las pruebas con agua. |
| Comprobaciones de software posteriores a la defensa | **21 métodos de prueba Python con subcasos y 3 pruebas JavaScript** aprobados en el entorno Linux registrado: validación de API, transiciones de estado y lógica de la interfaz. |
| Evaluación de Random Forest | La repetición del entrenamiento obtuvo **R² 0.6944** y **RMSE 5.5829 puntos del score** con la partición aleatoria documentada y el objetivo de riesgo calculado. |

El modelo predice un puntaje de riesgo calculado a partir de los indicadores del atlas; no cuenta con validación de campo que establezca pronóstico de inundaciones futuras, probabilidad calibrada o anticipación. La suite automatizada reciente no cubre renderizado en navegador ni telemetría física.

[Ejecutar las pruebas de software](docs/api-validation.md) · [Registro detallado de verificación](docs/verification.md) · [Supuestos de hardware y replicación](docs/replication-notes.md)

## Explorar la implementación

- [Adquisición con ESP32](Sensor.ino)
- [API Flask](src/Flask_Server.py)
- [Predicción del puntaje de riesgo y reglas de alerta](src/Realtime.py)
- [Procesamiento de datos](src/procesar_dataset.py) y [entrenamiento de Random Forest](src/Modelo.py)
- [Scripts históricos de diagnóstico](tests/) — revisar las notas de verificación antes de interpretar sus salidas.
- **Fuente pública de datos:** [Atlas de riesgo – Inundaciones](https://datos.cdmx.gob.mx/es/dataset/atlas-de-riesgo-inundaciones), publicado por la Secretaría de Gestión Integral de Riesgos y Protección Civil (SGIRPC) en Datos Abiertos CDMX. Los datos públicos se procesan para calcular el puntaje de riesgo y entrenar el modelo de esta implementación.

## Difusión institucional y cobertura en medios

El proyecto fue presentado en comunicados institucionales, reportajes y medios de divulgación universitaria.

- **Instituto Politécnico Nacional:** [Comunicado oficial en español](https://www.ipn.mx/imageninstitucional/comunicados/ver-comunicado.html?y=2026&n=9) · [Official release in English](https://www.ipn.mx/english/press-releases/view-press-release.html?y=2026&n=10&t=18).
- **Gaceta Politécnica:** [Número 1932, 15 de marzo de 2026, pp. 22–24 (PDF en español)](https://www.ipn.mx/assets/files/imageninstitucional/docs/gaceta-quincenal/2026/03/g-1932.pdf#page=22). Reportaje sobre el prototipo y sus desarrolladores.
- **Canal Once / Once Noticias (español):** [Reportaje oficial con entrevistas](https://oncenoticias.digital/once-lab/ingenieria-politecnica-para-alertar-inundaciones-en-minutos/543440/) · [Nota televisiva compartida en Facebook](https://www.facebook.com/watch/?v=1560518291828714). Presentación del prototipo y sus desarrolladores.
- **TV Mexiquense (español):** [Entrevista televisiva sobre el prototipo](https://youtu.be/KQ_ejGe91zY). Entrevista realizada el 5 de marzo de 2026 y compartida con autorización y créditos a TV Mexiquense.
- **Generación Universitaria · EL UNIVERSAL:** [Nota sobre el prototipo de monitoreo de inundaciones](https://www.generacionuniversitaria.com.mx/campus/alumnos-del-ipn-desarrollan-sistema-de-deteccion-de-inundaciones/).
