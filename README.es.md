# Automotive OEM Validation Automation

[English](README.md) · [Español](README.es.md) · [Portfolio](https://matiasmaher78.github.io/automation/python/scraping/2026/01/21/validacion-oem.html)

Diseñé, implementé y operé un flujo de verificación de referencias OEM. Separé la adquisición controlada con navegador del procesamiento de datos, conservé resultados trazables y mantuve revisión humana cuando faltaba evidencia suficiente.

Ejecuté campañas documentadas de **4.907 y 2.132 filas**. En la segunda registré **2.109 consultas**, **549 aciertos de caché**, **1.560 fallos de caché**, **43 referencias omitidas por caracteres no admitidos**, **cero errores y cero timeouts registrados**, y una duración aproximada de **4 h 51 min**, equivalente al resumen de **8,21 s por fila**.

## Flujo que construí

![Automotive OEM Validation Automation](assets/architecture/validation-original-es.svg)

**Stack:** Python · Pandas · Playwright · OpenPyXL · Excel Automation · Browser Automation · JSONL Logging · CLI · Batch Processing.

| Tecnología / capacidad | Mi responsabilidad |
|---|---|
| Python | Coordiné los adaptadores de entrada, el worker de adquisición y la preparación de salidas. |
| Pandas | Leí y preparé el Excel local conservando las referencias como texto. |
| Playwright | Ejecuté búsquedas controladas, scroll, paginación y conteo de enlaces únicos. |
| OpenPyXL | Escribí columnas de revisión, guardados parciales y libros XLSX finales. |
| Excel Automation | Conecté entrada de hojas de cálculo, validación, autosave y salida para revisión. |
| Browser Automation | Reutilicé el navegador y controlé paginación, timeouts y ritmo de solicitudes. |
| JSONL Logging | Registré estados, conteos, tiempos y errores por fila para trazabilidad y recuperación. |
| CLI | Expuse parámetros locales de lote, inicio, autosave, resume y conexión. |
| Batch Processing | Segmenté filas en campañas controladas con recuperación del progreso. |

## Demo pública y alcance ejecutable

En esta demo publico procesamiento local de Excel y adquisición con Playwright. Conservo el proveedor de catálogo público identificado en el código; saniticé los datos y omití artefactos empresariales, sin anonimizar completamente el conector. Conservo las instrucciones reales de instalación y ejecución del flujo local.

Utilizo Pandas, Playwright y OpenPyXL en el paquete mantenido. `requests` permite el control opcional de conexión; BeautifulSoup permanece en las dependencias por los componentes legacy, no como parser del paquete mantenido. Conservo todas las dependencias y archivos existentes.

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
- Registro por fila: `run_artifacts/run_log.jsonl`, con estados, conteos, tiempos, caché y errores.
- Resumen: `run_artifacts/summary.json`, con totales y métricas de ejecución.

### Estructura

```text
README.md / README.es.md # Documentación del proyecto
assets/architecture/     # Diagramas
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
