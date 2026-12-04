# Proyecto 8: Compras en Tiendas 🛒

Proyecto aplicado del módulo de **Apache Spark** (Big Data). Analiza unos 4 millones de compras en tiendas de EE. UU. con **PySpark**, usando RDD, DataFrames, agregaciones, `when/otherwise`, Parquet, Window Functions, Spark SQL y Structured Streaming.

**Integrante:** Andy

---

## 📂 Dataset

- **Archivo:** `purchases.txt.gz` (37 MB comprimido, ~4.1 millones de líneas)
- **Origen:** repositorio [josepgarcia/datos](https://github.com/josepgarcia/datos)
- **Formato:** texto separado por tabulador, sin cabecera, 6 campos:

| Campo | Ejemplo |
|-------|---------|
| fecha | 2012-01-01 |
| hora | 09:00 |
| ciudad | San Jose |
| categoria | Men's Clothing |
| monto | 214.05 |
| pago | Amex |

Descarga (desde el notebook):

```bash
!mkdir -p DATOS
!wget "https://raw.githubusercontent.com/josepgarcia/datos/main/purchases.txt.gz" -P ./DATOS
```

> La carpeta `DATOS/` no se sube al repo (está en `.gitignore`). Se genera al correr el notebook.

---

## 🐳 Cómo ejecutarlo

1. Abrir Docker Desktop.
2. En PowerShell, dentro de la carpeta del proyecto:

```powershell
docker run -it -p 8888:8888 -p 4040:4040 -v ${PWD}:/home/jovyan/work jupyter/pyspark-notebook
```

3. Abrir el link `http://127.0.0.1:8888/lab?token=...` que aparece en la terminal.
4. Entrar a la carpeta `work` y abrir `proyecto8_compras.ipynb`.
5. *Run → Run All Cells*.

- Spark UI: http://localhost:4040

---

## 🧩 Estructura del notebook

### Parte A: Limpieza y agregaciones
| Paso | Qué hace | Técnica |
|------|----------|---------|
| 1–3 | Descarga, sesión de Spark y revisión del formato con `take(5)` | RDD |
| 4 | Muestra del 1% para desarrollar rápido | `sample` |
| 5 | Parseo de cada línea y descarte de líneas inválidas | `map` / `filter` |
| 6 | Conversión a DataFrame con esquema y fecha tipo `date` | `StructType`, `to_date` |
| 7 | Ventas por ciudad y por categoría | `groupBy` / `agg` |
| 8 | Clasificación del ticket: Bajo (< 50), Medio (50–250), Alto (> 250) | `when` / `otherwise` |
| 9 | Guardado del DataFrame limpio | Parquet |

### Parte B: Window Functions, SQL y Streaming
| Paso | Qué hace | Técnica |
|------|----------|---------|
| 10 | Relectura del Parquet | `read.parquet` |
| 11 | Top 3 categorías con más ventas en cada ciudad | `Window` + `dense_rank` |
| 12 | % que aporta cada categoría a las ventas de su ciudad | `sum().over(Window)` |
| 13 | Método de pago más usado por ciudad y ventas por hora | Spark SQL |
| 14 | Ventas acumuladas por ciudad en tiempo real (bonus) | Structured Streaming |

---

## 📊 Resultados

- Se procesaron **~4.1 millones** de compras; en la muestra del 1% (41,115 líneas) el **100%** de las líneas fueron válidas.
- **Nivel de ticket:** el nivel *Alto* (> 250) es el más común (~50% de las compras), seguido de *Medio* (~40%) y *Bajo* (~10%). Esto se debe a que los montos están repartidos de forma bastante pareja entre 0 y 500.
- _Ciudad con más ventas:_ (completar)
- _Categoría con más ventas:_ (completar)
- _Método de pago dominante:_ (completar)
- _Hora pico:_ (completar)

---

## 📁 Archivos del repositorio

```
proyecto8-compras/
├── proyecto8_compras.ipynb   # Notebook con todo el proyecto
├── README.md
└── .gitignore                # Excluye DATOS/, ENTRADA/, CHECKPOINT/
```
