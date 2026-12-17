# Plataforma de datos para recetas y wearables

Proyecto del curso **Plataformas Big Data para Data Science**.

* **Estudiante:** José Jiménez G. (Magíster en Estadística UC)
* **Profesor:** Sebastián Hagedorn
* **Ayudante:** Tomás Werth

## Caso de uso

**Sistema de recomendación nutricional y seguimiento post-entrenamiento:**
La plataforma integra el catálogo de recetas de *Food.com* con registros de actividad física de relojes inteligentes (*wearables*) para sugerir preparaciones acordes al desgaste energético diario del usuario (por ejemplo, priorizando proteínas tras sesiones de fuerza o carbohidratos tras ejercicio cardiovascular), respetando el régimen alimentario y las alergias declaradas por cada usuario.

## Entregables

| Entrega | Fecha | Contenido |
| :--- | :--- | :--- |
| **E1 · Diseño de datos** | 16-11-2026 | [Informe PDF](entregas/E1/informe1.pdf) |
| **E2 · Ingesta y procesamiento** | 03-12-2026 | [Informe PDF](entregas/E2/informe2.pdf) · [Notebook](entregas/E2/src/pipeline_E2_Jose_Jimenez.ipynb) |
| **E3 · Datos para ML y arquitectura final** | 16-12-2026 | [Informe PDF](entregas/E3/informe3.pdf) · [Notebook](entregas/E3/src/pipeline_E3_Jose_Jimenez.ipynb) |

* **Registro de decisiones:** [decisiones.md](decisiones.md) (6 decisiones de la E1, 9 de la E2 y 7 de la E3).

## Evolución por entrega

### E1 — Diseño de datos

* Definición del objetivo, usuarios y decisiones que soporta el producto de datos.
* Caracterización inicial de las fuentes de *Food.com* y del wearable.
* Diseño del modelo operacional (PostgreSQL para usuarios, recetas, dispositivos y comidas) y analítico (Lakehouse con capas bronze, silver y gold en Parquet particionado por fecha, y tablas de hechos separadas por granularidad).
* Consultas OLTP, OLAP (4, 5 y 6) y consulta de frontera (Consulta 7, barra de progreso calórico diario con caché en memoria).

### E2 — Ingesta, transformación y procesamiento

El pipeline sigue un enfoque **ELT** con **Python y DuckDB 2.0.1** en una sola máquina, procesando todos los datos entregados: el catálogo completo de *Food.com* (522.517 recetas y 1,4 M de reseñas) y los 61 días del wearable (300 usuarios y 15,5 M de mediciones).

* **Capas:** *bronze* lee los archivos crudos sin modificarlos; *silver* unifica los dos formatos de reloj, limpia los datos y los guarda en Parquet particionado por `anio/mes/dia` (60 particiones diarias de mediciones); *gold* construye el modelo estrella (`dim_usuario`, `dim_receta`, `dim_tiempo`, `hechos_actividad_diaria`, `hechos_sesiones` y `hechos_consumo`) con 0 claves huérfanas.
* **Ajustes desde la E1:** régimen y alergias pasan a ser atributos declarados en el OLTP (`usuarios.regimen` y `usuario_alergias`), con aviso de revisar ingredientes en recetas `sin_gluten_probable`; se agrega la tabla `sesiones` al OLTP para soportar la Consulta 7 y se mantiene `mediciones` fuera del OLTP.
* **Calidad, idempotencia y atrasos:** cada regla registra las filas afectadas y conserva los `NULL` en métricas faltantes para no sesgar promedios. Las particiones diarias se borran y reescriben completas con una ventana de 6 días (retraso máximo observado: 108 h), validado con una simulación de falla, reintento con duplicados y dato atrasado.
* **Medición y escala:** Parquet particionado lee 0,80 MB frente a 1.777,32 MB en CSV (~606× más rápido). El análisis de escala concluye que no se justifica Spark todavía: en el escenario realista (15 %, 40.786 usuarios), la carga diaria usa ~3,9 GB de RAM y tarda ~10 min; el primer límite es el disco local de 1 TB a 3 años (~127 mil usuarios, resoluble con S3/GCS) y Spark recién se justifica sobre ~330 mil usuarios diarios.

### E3 — Datos para ML, modelo base y arquitectura final

* **Correcciones a E2 en Silver:** se añadió la regla `duplicados_contenido` (≤ 30 min) para enviar las 110 comidas repetidas y las 48 de `RecipeId` inexistente a `silver/cuarentena_comidas.parquet` (158 filas; `hechos_consumo` queda en 21.948 filas limpias); se amplió `CON_GLUTEN` para excluir *Easy Beef Stroganoff* (`12468`, quedando 261.218 recetas `sin_gluten_probable` y 1 verificada); y se cambió la deduplicación de mediciones a primera recepción (`ts_recepcion ASC`).
* **Dataset *point-in-time* y modelo base:** `gold/dataset_ml_v1.parquet` (16.330 filas, corte a las 17:00 hora local, incluyendo historial de 7 días filtrado estrictamente por `ts_recepcion`) se evaluó en tres tramos temporales (39/10/11 días). `HistGradientBoostingRegressor` obtuvo en prueba un MAE de **89,4 kcal** (RMSE 138,4; R² = 0,866) frente a **132,7 kcal** del baseline por usuario (-32,6 %) y **112,7 kcal** de `Ridge`. Segmentado por reloj: **77,5 kcal** en *Pulso S* (-42,4 %) y **109,5 kcal** en *FitBand 2* (-15,4 %, donde el 26,3 % de los días no tiene datos sincronizados a las 17:00).
* **Arquitectura final, operación y Fase 2:** lakehouse abierto sobre Amazon S3 + Delta Lake (escrito vía `deltalake`), Python + DuckDB en EC2 (proceso horario a Silver + inferencia de las 17:00 por zona horaria + ELT diario de 6 días), Apache Airflow, MLflow, PostgreSQL (RDS) y Redis (~USD 230–430/mes para ~41 mil usuarios), con plan de monitoreo, RBAC y diseño de Fase 2 para un asistente GenAI acotado sobre reseñas.
* **Reproducibilidad:** al ejecutar el notebook se generan `gold/dataset_ml_v1.parquet` y `gold/manifest_e3.json` (con hashes SHA-256 de todas las fuentes crudas y del dataset resultante, splits, parámetros, métricas y versiones fijadas de librerías), además de una copia local en `snapshots_ml/v1/` fuera de `lakehouse/`.

## Estructura del repositorio

```text
proyecto/
├── README.md
├── decisiones.md                            # Registro de decisiones (E1, E2 y E3)
├── datos/
│   └── README.md                            # Descripción y origen de los datos (no se versionan)
└── entregas/
    ├── E1/
    │   └── informe1.pdf                     # Informe entrega 1
    ├── E2/
    │   ├── informe2.pdf                     # Informe entrega 2 (7 páginas + Anexo OLTP)
    │   └── src/
    │       └── pipeline_E2_Jose_Jimenez.ipynb
    └── E3/
        ├── informe3.pdf                     # Informe final entrega 3 (7 páginas)
        └── src/
            └── pipeline_E3_Jose_Jimenez.ipynb
```

## Cómo reproducir la E3

La forma más directa es en **Google Colab**:

1. Abrir `entregas/E3/src/pipeline_E3_Jose_Jimenez.ipynb` en Colab.
2. Ejecutar **Entorno de ejecución → Reiniciar y ejecutar todo**.

La primera celda fija las dependencias (`duckdb==2.0.1`, `scikit-learn==1.6.1`, `gdown==5.2.0`), descarga `datos_inf3862.zip` desde un enlace público de Google Drive, lo descomprime y reconstruye el lakehouse, el dataset *point-in-time*, el modelo base y el manifiesto desde cero.

Si prefieres ejecutarlo en local (por ejemplo con `uv` o `pip`), instala `duckdb==2.0.1`, `scikit-learn==1.6.1`, `gdown==5.2.0`, `pandas`, `numpy` y `jupyter`, y corre el mismo notebook. Si ya tienes los datos de Canvas descomprimidos en `./datos/`, la primera celda omite la descarga.
