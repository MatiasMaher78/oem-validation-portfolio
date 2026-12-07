# Automotive OEM Validation Automation

[English](README.md) · [Español](README.es.md)

[Portfolio](https://matiasmaher78.github.io/automation/python/scraping/2026/01/21/validacion-oem.html)

## Sistema implementado y arquitectura documentada

Diseñé, implementé y operé un flujo de cribado de referencias OEM. Separé la adquisición controlada con navegador del procesamiento de datos, conservé resultados trazables y mantuve revisión humana cuando faltaba evidencia suficiente.

Procesé campañas por fabricante, con lotes documentados de **4.907 y 2.132 filas**; no atribuyo a esas ejecuciones cobertura del inventario completo.

### Pipeline y decisiones técnicas

Leía inventarios Excel con Pandas y evaluaba por separado referencias originales y aftermarket. Construía consultas con descripción de pieza y OEM; Playwright recorría resultados mediante scroll y paginación, deduplicaba enlaces y obtenía un conteo para cada consulta. Escribía resultados con OpenPyXL y registraba la ejecución por fila en JSONL, junto con un resumen agregado.

```text
Azure Data Factory → Excel/Pandas → ADLS Gen2
→ Azure Databricks / PySpark / Apache Spark: consultas únicas
→ Azure Batch / Python / Playwright → observaciones en ADLS Gen2
→ PySpark + SQL → Delta Lake → OpenPyXL: Excel de revisión
→ registros JSONL, CLI local y lotes recuperables → decisiones humanas
```

Reutilicé navegador, contexto y página; incorporé cache en memoria por ejecución, timeouts, demoras entre filas y un umbral configurable de parada. Añadí autosave y recuperación desde JSONL para continuar un lote interrumpido. Separé las campañas por fabricante para mantener control sobre las ejecuciones largas.

Interpreto la presencia de resultados como señal de cribado; no demuestra compatibilidad mecánica o semántica. Los casos sin resultados requieren revisión. Las entradas no consultables y los fallos deben distinguirse de una búsqueda completada sin coincidencias.

### Resultados y alcance operativo

La documentación registra ejecuciones de **4.907 y 2.132 filas**. En la segunda registré **2.109 consultas**, **549 cache hits**, **1.560 cache misses**, **43 referencias omitidas por caracteres no admitidos**, **cero errores y cero timeouts registrados**, y una duración aproximada de **4 h 51 min**, equivalente al resumen de **8,21 s por fila**.

Cache hits no son coincidencias OEM; filas, referencias y consultas son unidades distintas. El proceso manual se estimaba en unos cinco minutos por referencia, una unidad distinta al tiempo automático por fila; no calculo una aceleración con esos valores. Mantuve la continuidad de las campañas mediante autosave, recuperación y registro por fila.

### Adquisición controlada y procesamiento distribuido

Documenté las responsabilidades de la automatización local implementada y de la arquitectura distribuida dentro del mismo flujo de campaña:

| Tecnología / capacidad | Responsabilidad |
|---|---|
| Python | Coordinar los adaptadores de entrada, el worker de adquisición y la preparación de salidas. |
| SQL | Consultar y conciliar tablas Delta en Databricks con conteos y estados por lote. |
| Pandas | Leer y preparar el Excel local conservando las referencias como texto. |
| Playwright | Ejecutar búsquedas controladas, scroll, paginación y conteo de enlaces únicos. |
| OpenPyXL | Escribir columnas de revisión, guardados parciales y libros XLSX finales. |
| PySpark | Expresar normalización, deduplicación y joins mediante DataFrames en Python. |
| Apache Spark | Aportar el motor de ejecución distribuida utilizado por PySpark. |
| Azure Databricks | Ejecutar la preparación y conciliación sobre los datos almacenados. |
| Delta Lake | Persistir observaciones y evaluaciones como tablas transaccionales versionadas. |
| Azure Data Factory | Coordinar parámetros de campaña, notebooks, worker de adquisición y controles. |
| Azure Batch | Alojar el worker Python/Playwright invocado por Custom Activity de ADF. |
| ADLS Gen2 | Almacenar entradas, observaciones, manifiestos, tablas Delta y exportaciones. |
| Excel Automation | Conectar entrada de hojas de cálculo, validación, autosave y salida para revisión. |
| Browser Automation | Reutilizar el navegador y controlar paginación, timeouts y ritmo de solicitudes. |
| JSONL Logging | Registrar estados, conteos, tiempos y errores por fila para trazabilidad y recuperación. |
| CLI | Exponer parámetros locales de lote, inicio, autosave, resume y conexión. |
| Batch Processing | Segmentar filas en campañas controladas con recuperación del progreso. |

El flujo distribuido documentado conserva el mapa entre cada consulta y sus filas de origen. PySpark, la API Python de Apache Spark, se ocupa de normalización y left joins; estado de consulta, conteo y decisión humana permanecen separados. ADF coordina notebooks y el worker Azure Batch, manteniendo las solicitudes del navegador fuera de los executors Spark. Delta Lake sobre ADLS Gen2 almacena observaciones y evaluaciones.

**Stack:** Python · SQL · Pandas · Playwright · OpenPyXL · PySpark · Apache Spark · Azure Databricks · Delta Lake · Azure Data Factory · Azure Batch · ADLS Gen2 · Excel Automation · Browser Automation · JSONL Logging · CLI · Batch Processing.

La implementación verificada es el flujo local Python, Pandas, Playwright y OpenPyXL, con automatización de Excel/navegador, registro JSONL, CLI y procesamiento por lotes. SQL, PySpark, Apache Spark, Azure Databricks, Delta Lake, Azure Data Factory, Azure Batch y ADLS Gen2 describen la arquitectura documentada; la demo pública no incluye ni despliega esos componentes.

### Evidencia pública

El [repositorio sanitizado](https://github.com/MatiasMaher78/oem-validation-portfolio) documenta procesamiento por filas, conteos, autosave y recuperación JSONL. Describo los resultados por su significado funcional, sin equiparar automáticamente las etiquetas legadas `OK`/`EMPTY` con validez técnica. El código público no aporta los logs privados de las campañas históricas.

![Flujo empresarial; la demo no incluye esta infraestructura.](assets/architecture/validation-pipeline-es.svg)

## Demo pública y alcance ejecutable

Este repositorio contiene el procesamiento local de Excel y la adquisición con Playwright. Sus dependencias declaradas incluyen Playwright, Pandas, OpenPyXL, pytest, tqdm, BeautifulSoup y requests. No incluye una implementación desplegada de SQL, PySpark, Apache Spark, Azure Databricks, Delta Lake, Azure Data Factory, Azure Batch o ADLS Gen2. La arquitectura empresarial anterior da contexto al proyecto; no se instala ni se ejecuta con el CLI local.

La demo consulta un catálogo externo real, cuenta enlaces y escribe resultados para revisión. La presencia de enlaces no acredita compatibilidad técnica. No contiene inventario real, archivos XLSX productivos ni salidas `run_artifacts/`; esos artefactos se excluyen mediante `.gitignore`.

### Instalación

```powershell
python -m venv .venv
& ".\.venv\Scripts\Activate.ps1"
pip install -r verificacion_oem/requirements.txt
playwright install chromium
```

### Ejecución

El CLI recibe una carpeta con un único `.xlsx` y las columnas `Pieza`, `Ref. Original (Concesionarios)` y `Ref. Paralelo (Recambistas)`:

```powershell
python -m verificacion_oem.cli --folder "C:\Users\<usuario>\OneDrive\Desktop\Verificacion OEM" --batch 500 --start 0 --autosave 50 --delay 0.5 --max-pages 20 --per-page 30
```

Sin `--folder`, busca una carpeta `Verificacion OEM` en el Escritorio, incluido OneDrive, antes de usar el directorio actual.

- `--batch` / `--start`: filas a procesar e índice inicial, base cero.
- `--autosave`: guarda un XLSX parcial cada N filas; cero lo desactiva.
- `--resume`: recupera `run_artifacts/run_log.jsonl` y continúa tras las filas ya procesadas.
- `--headful`: muestra el navegador; el modo predeterminado es headless.
- `--max-pages` / `--per-page`: límites de paginación. La búsqueda también termina cuando alcanza el umbral `max_count` de `CounterConfig`; el conteo limitado no es el total del catálogo.
- `--proxy`, `--timeout`, `--require-country`: controles de red y conexión.

### Pruebas

```powershell
python -m pytest -q
```

### Salidas

- Parciales: `<input>_validated_partial_<start>_<end>.xlsx`.
- Resultado final: `<input>_validated.xlsx`, con `Validacion Original` y `Validacion Paralelo`.
- Registro por fila: `run_artifacts/run_log.jsonl`, con estados, conteos, tiempos, cache y errores.
- Resumen: `run_artifacts/summary.json`, con totales y métricas de ejecución.

### Estructura

```text
verificacion_oem/       # Paquete mantenido
  cli.py               # CLI y argumentos
  config.py            # AppConfig / CounterConfig
  excel_handler.py     # Lectura, validación y guardado Excel
  query_builder.py     # Consultas y filtros
  scraper.py           # Navegador Playwright
  processor.py         # Filas, consultas, conteos, logging y autosave
  logger.py            # JSONL, recuperación y resúmenes
tests/                 # Suite pytest
archive/               # Implementaciones anteriores
oem_verifier/          # Legacy
oem_verify_OK.py        # Legacy
```

El estado de consulta, el conteo y la decisión humana deben interpretarse por separado: las etiquetas legadas `OK`/`EMPTY` no son garantía automática de identidad o compatibilidad. El contenido público no aporta los logs privados de las campañas históricas.

## Stack de la demo pública

Python · Pandas · Playwright · OpenPyXL · Excel Automation · Browser Automation · JSONL Logging · CLI · Batch Processing.
