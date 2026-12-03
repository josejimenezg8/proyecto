# Plataforma de datos para recetas y wearables

Proyecto del curso **Plataformas Big Data para Data Science**.

* **Estudiante:** José Jiménez G. (Magíster en Estadística UC)
* **Profesor:** Sebastián Hagedorn
* **Ayudante:** Tomás Werth

---

## Caso de uso
**Sistema de recomendación nutricional y seguimiento post-entrenamiento:**
La plataforma integra el catálogo de recetas de *Food.com* con registros de actividad física de relojes inteligentes (*wearables*) para sugerir preparaciones acordes al desgaste energético diario del usuario (por ejemplo, priorizando proteínas tras sesiones de fuerza o carbohidratos tras ejercicio cardiovascular), filtrando estrictamente según sus restricciones y regímenes alimentarios (vegano, celíaco, alergias, etc.).

---

## Organización del repositorio

El repositorio está organizado por etapas según las entregas del curso:

* **Entrega 1 (E1) — Diseño de datos (objetivo, fuentes, OLTP/OLAP y consultas):**
  * [Informe E1 (PDF)](entregas/E1/informe1.pdf)
* **Entrega 2 (E2) — Ingesta, transformación y procesamiento:** *(30 de noviembre de 2026)*
  * [Informe E2 PDF](entregas/E2/informe2.pdf)
* **Entrega 3 (E3) — Datos para ML y arquitectura final:** *(14 de diciembre de 2026)*
* **[Registro de decisiones](decisiones.md):** Aquí se anotan las decisiones y cambios realizados a lo largo del proyecto.
## Entregables

| Entrega | Fecha | Contenido |
| :--- | :--- | :--- |
| **E1 · Diseño de datos** | 16-11-2026 | [Informe PDF](entregas/E1/informe1.pdf) |
| **E2 · Ingesta y procesamiento** | 30-11-2026 | [Informe PDF](entregas/E2/informe2.pdf) · [Notebook](entregas/E2/src/pipeline_E2_Jose_Jimenez.ipynb) |
| **E3 · Datos para ML y arquitectura final** | 14-12-2026 | Pendiente |

- **Registro de decisiones:** [decisiones.md](decisiones.md) (6 decisiones de la E1 y 9 de la E2).

## E1

- Definición del objetivo, usuarios y decisiones que soporta el producto de datos.
- Caracterización inicial de las fuentes de *Food.com* y del wearable.
- Diseño del modelo operacional (PostgreSQL para usuarios, recetas, dispositivos y comidas) y analítico (Lakehouse con capas bronze, silver y gold en Parquet particionado por fecha, y tablas de hechos separadas por granularidad).
- Consultas OLTP, OLAP (4, 5 y 6) y consulta de frontera (Consulta 7, barra de progreso calórico diario con caché en memoria).

## E2

El pipeline sigue un enfoque **ELT** con **Python y DuckDB 2.0.1** en una sola máquina, procesando todos los datos entregados: el catálogo completo de *Food.com* (522.517 recetas y 1,4 M de reseñas) y los 61 días del wearable (300 usuarios y 15,5 M de mediciones).

- **Capas:** *bronze* lee los archivos crudos sin modificarlos; *silver* unifica los dos formatos de reloj, limpia los datos y los guarda en Parquet particionado por `anio/mes/dia` (154,7 MB totales, 60 particiones diarias de mediciones); *gold* construye el modelo estrella (`dim_usuario`, `dim_receta`, `dim_tiempo`, `hechos_actividad_diaria`, `hechos_sesiones` y `hechos_consumo`) con 0 claves huérfanas.
- **Ajustes desde la E1:** régimen y alergias pasan a ser atributos declarados en el OLTP (`usuarios.regimen` y `usuario_alergias`), con aviso de revisar ingredientes en recetas `sin_gluten_probable`; se agrega la tabla `sesiones` al OLTP para soportar la Consulta 7 y se mantiene `mediciones` fuera del OLTP.
- **Calidad, idempotencia y atrasos:** cada regla registra las filas afectadas y conserva los `NULL` en métricas faltantes para no sesgar promedios. Los problemas reales encontrados fueron duplicados por reintento (345.599 en mediciones y 48 en sesiones), FC faltante (4,31 % en *FitBand 2* y 2 % en *Pulso S*) y 48 comidas con recetas inexistentes. Las particiones diarias se borran y reescriben completas con una ventana de 6 días (retraso máximo observado: 108 h), validado en el notebook con una simulación de falla, reintento con duplicados y dato atrasado.
- **Consultas, medición y escala:** se ejecutan las consultas 4, 5, 6 y 7; en la comparación sobre un día (`2008-01-26`), Parquet particionado lee 0,81 MB frente a 1.777,31 MB en CSV (421,5× más rápido: 26,77 ms vs. 11.284,04 ms). El análisis de escala concluye que por ahora no se necesita Spark: en el escenario realista (15 %, 40.786 usuarios), la carga diaria usa ~3,9 GB de RAM y tarda ~9,4 min; el primer límite es el disco local de 1 TB a 3 años (~126 mil usuarios, resoluble con S3/GCS) y el procesamiento distribuido recién se justifica sobre ~330 mil usuarios diarios o en el escenario ×100.

## Estructura del repositorio

```text
proyecto/
├── README.md
├── decisiones.md               # Registro de decisiones (E1 y E2)
├── datos/
│   └── README.md               # Descripción y origen de los datos (no se versionan)
└── entregas/
    ├── E1/
    │   └── informe1.pdf        # Informe entrega 1
    └── E2/
        ├── informe2.pdf         # Informe entrega 2 (7 páginas + Anexo OLTP)
        └── src/
            └── pipeline_E2_Jose_Jimenez.ipynb  # Notebook ejecutable con salidas guardadas
```

## Cómo reproducir la E2

La forma más directa es en **Google Colab**:

1. Abrir `entregas/E2/src/pipeline_E2_Jose_Jimenez` en Colab.
2. Ejecutar **Entorno de ejecución → Reiniciar y ejecutar todo**.

La primera celda instala `duckdb==2.0.1` y `gdown`, descarga `datos_inf3862.zip` desde un enlace público de Google Drive, lo descomprime y construye el lakehouse desde cero.

Si prefieres ejecutarlo en local, instala `duckdb==2.0.1`, `pandas`, `gdown` y `jupyter`, y corre el mismo notebook. Si ya tienes los datos de Canvas descomprimidos en `./datos/`, la primera celda omite la descarga.
