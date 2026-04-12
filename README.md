# 🤖 Agente SQL — Incendios Forestales México (2015–2025)

**Laboratorio de Agentes de IA · Ciencia de Datos · Cuarto Semestre**

Este proyecto implementa un **agente ReAct** que convierte preguntas en lenguaje natural a consultas SQL, las ejecuta sobre datos reales de incendios forestales de México y responde en español. Todo construido sin frameworks externos — solo Groq + Python puro.

---

## 🛠️ Tecnologías utilizadas

| Herramienta | Función | Costo |
|---|---|---|
| **Groq API** (Llama 3.3 70B) | Cerebro del agente — genera el SQL | Gratis |
| **SQLite** | Base de datos en memoria | Gratis |
| **Pandas** | Lectura de CSVs y visualización | Gratis |
| **Google Colab** | Entorno de ejecución | Gratis |

---

## 🗄️ Bases de datos

El agente trabaja con **dos tablas simultáneamente** (requisito R7 — Multi-BD):

| Tabla SQLite | Archivo fuente | Separador | Registros |
|---|---|---|---|
| `incendios_historico` | `estadisticasincendiosforestales2015-2024.csv` | `,` | 71,089 |
| `incendios_2025` | `2025_Incendios_forestales.csv` | `;` | 7,016 |

> ⚠️ Las dos tablas **no tienen los mismos nombres de columna**. Por ejemplo, las hectáreas se llaman `TOTAL_HECTAREAS` en el histórico y `TOTAL_HA` en 2025. El agente maneja esto gracias a la tabla de equivalencias en `get_schema()`.

---

## ✅ Requisitos cumplidos

| Requisito | Estado | Implementación |
|---|---|---|
| **R1** — Conexión a la BD | ✅ | `sqlite3.connect(':memory:')` con 2 CSVs — Celda 3 |
| **R2** — `execute_sql` | ✅ | Ejecuta SQL y devuelve resultado como texto — Celda 5 |
| **R3** — `get_schema` | ✅ | Schema completo con tabla de equivalencias — Celda 4 |
| **R4** — Ciclo ReAct manual | ✅ | Loop `while` sin LangChain ni LlamaIndex — Celda 7 |
| **R5** — 3 preguntas | ✅ | Análisis temporal, geográfico y multi-BD — Celda 9 |
| **R6** — Traza visible | ✅ | `💭 PENSAMIENTO → ⚡ ACCION → 👁️ OBSERVACION` — Celda 7 |
| **R7** — Multi-BD *(opcional)* | ✅ | Cruza `incendios_historico` + `incendios_2025` — Celda 9 |

---

## 💬 Preguntas respondidas por el agente

### Celda 7 — Prueba de funcionamiento

**Pregunta:** ¿Cuántos incendios hay en total en la base histórica y cuántos en 2025?

El agente ejecutó dos consultas separadas y combinó los resultados:

```
✅ RESPUESTA: Hay un total de 71,089 incendios en la base histórica
              y 7,016 incendios en 2025.
```

**Pregunta:** ¿Cuál año tiene más incendios?

El agente detectó un error de SQL incompleto en la primera iteración, lo corrigió solo agregando el alias faltante a la subconsulta, y respondió correctamente:

```
✅ RESPUESTA: El año con más incendios es 2017, con un total de 8,896 incendios.
```

---

### Celda 9 — Las 3 preguntas requeridas (R5)

#### 🟢 Pregunta 1 — Análisis temporal

**¿Cuál fue el año con mayor número de incendios forestales en el período 2015-2024 y cuántos incendios registró?**

- El agente consultó `incendios_historico`, agrupó por `ANIO` y ordenó descendente.
- Resolvió en **1 sola iteración**.

```
✅ RESPUESTA: El año con mayor número de incendios fue 2017,
              con un total de 8,896 incendios registrados.
```

#### 🔵 Pregunta 2 — Análisis geográfico

**¿Cuáles son los 5 estados con mayor superficie total afectada en hectáreas en la base histórica 2015-2024?**

- Usó `SUM(COALESCE(TOTAL_HECTAREAS, 0))` para manejar valores nulos correctamente.
- Resolvió en **1 sola iteración**.

```
✅ RESPUESTA:
   1. Guerrero   — 874,687 ha
   2. Jalisco    — 872,254 ha
   3. Chihuahua  — 753,451 ha
   4. Durango    — 491,634 ha
   5. Oaxaca     — 451,837 ha
```

#### 🟠 Pregunta 3 — Comparación Multi-BD (R7)

**Compara el total de incendios y hectáreas afectadas de 2025 con el promedio anual del período 2015-2024. ¿Está 2025 por encima o por debajo del promedio histórico?**

- Combinó **las dos tablas** con `UNION ALL`, usando los nombres correctos de columna para cada una.
- El agente encontró un error de SQL incompleto en la primera iteración, lo corrigió en la segunda usando una subconsulta con `AVG`, y respondió en la tercera.

```
                     Incendios    Hectáreas
Promedio 2015-2024    7,108.9     670,439
2025 (en curso)       7,016       934,476
```

```
✅ RESPUESTA: 2025 está ligeramente por DEBAJO del promedio en número
              de incendios (7,016 vs 7,109), pero significativamente
              por ENCIMA en hectáreas afectadas (934,476 vs 670,439).
              Esto indica que en 2025 hay menos incendios pero
              son más destructivos que el promedio histórico.
```

---

## 🔬 Análisis avanzados — Celda 10 (columnas exclusivas de 2025)

> **Nota sobre límite de tokens:** Durante el desarrollo, la Celda 9 agotó el cupo
> diario gratuito de Groq (100,000 tokens/día), por lo que la Celda 10 se ejecutó
> con una segunda API Key. Esto ocurrió principalmente por tres razones:
> 1. El **System Prompt es muy largo** — incluye el schema completo de las dos tablas
>    con ejemplos de datos reales, lo que suma ~2,000 tokens en cada llamada.
> 2. El **ciclo ReAct acumula historial** — cada iteración reenvía toda la
>    conversación anterior al LLM, haciendo que las llamadas crezcan con cada paso.
> 3. El **modelo 70B consume más tokens** que modelos más pequeños por la
>    profundidad de sus razonamientos en el bloque PENSAMIENTO.

---

### 🔬 Análisis 1 — Total de combatientes en 2025

**¿Cuántos combatientes participaron en total en los incendios de 2025 y cuál fue el promedio de combatientes por incendio?**

- Usó la columna `TOTAL_COMBATIENTES`, exclusiva de `incendios_2025`.
- Resolvió en **1 sola iteración**.

```
✅ RESPUESTA: En 2025 participaron 363,065 combatientes en total,
              con un promedio de 51.75 combatientes por incendio.
```

---

### 🔬 Análisis 2 — Incendios en Áreas Naturales Protegidas

**¿Cuántos incendios de 2025 ocurrieron dentro de áreas naturales protegidas y cuántas hectáreas afectaron?**

- Usó la columna `AREA_NATURAL_PROTEGIDA`, exclusiva de `incendios_2025`.
- Resolvió en **2 iteraciones** — en la segunda calculó además el promedio de hectáreas por incendio.

```
✅ RESPUESTA: 7,016 incendios afectaron 934,476 hectáreas dentro
              de áreas naturales protegidas, con un promedio de
              133.19 hectáreas por incendio.
```

---

### 🔬 Análisis 3 — Tendencia histórica de hectáreas por incendio (2015–2024)

**¿Cómo ha variado el promedio de hectáreas afectadas por incendio entre 2015 y 2024?**

- Usó `incendios_historico`, agrupó por `ANIO` y calculó el promedio anual.
- Resolvió en **1 sola iteración**.

```
 ANIO  promedio_hectareas
 2015               23.32
 2016               32.39
 2017               81.65
 2018               70.04
 2019               85.52
 2020               64.08
 2021               90.06
 2022              109.42
 2023              137.63
 2024              208.97
```

```
✅ RESPUESTA: El promedio de hectáreas afectadas por incendio muestra
              una tendencia creciente sostenida. Entre 2015 y 2024
              el promedio se multiplicó casi 9 veces (de 23 a 209 ha).
              El salto más drástico fue entre 2023 y 2024, con un
              aumento del 51.7%, lo que indica que los incendios son
              cada vez más grandes e intensos año con año.
```

---

## 🔍 Análisis del ejercicio

### Cómo funciona el ciclo ReAct

El agente sigue un loop de tres pasos en cada iteración:

```
💭 PENSAMIENTO  →  El LLM razona qué columnas y tabla usar
       ↓
⚡ ACCIÓN        →  Python ejecuta la herramienta (execute_sql o get_schema)
       ↓
👁️ OBSERVACIÓN   →  El resultado se devuelve al LLM como texto
       ↓
   (repite hasta RESPUESTA FINAL o máximo 6 iteraciones)
```

### Hallazgos principales

**1. 2017 fue el año más crítico** del período 2015-2024, con 8,896 incendios — aproximadamente un 25% más que el promedio anual de 7,109.

**2. El occidente-norte concentra el daño.** Guerrero y Jalisco superan las 870,000 hectáreas afectadas cada uno, seguidos por Chihuahua y Durango en el norte. Estas cuatro entidades representan la mayor parte de la superficie afectada históricamente.

**3. 2025 muestra una tendencia preocupante.** Con un número de incendios similar al promedio histórico (7,016 vs 7,109), las hectáreas afectadas son un **39% superiores** al promedio (934,476 vs 670,439). Esto sugiere que los incendios de 2025 son de mayor magnitud individual.

**4. Los incendios son cada vez más grandes.** El promedio de hectáreas por incendio pasó de 23 ha en 2015 a 209 ha en 2024 — casi 9 veces más en una década. La tendencia es consistente y acelerada.

**5. El esfuerzo humano es masivo.** En 2025 se movilizaron 363,065 combatientes con un promedio de 51.75 por incendio, lo que refleja la escala del operativo de respuesta.

### Reto técnico superado

Las dos bases de datos tienen columnas con nombres distintos para el mismo concepto (`TOTAL_HECTAREAS` vs `TOTAL_HA`, `ESTADO` vs `ENTIDAD`, `CAUSA` vs `POSIBLE_CAUSA`). El agente resuelve esto gracias a:
- La **tabla de equivalencias** en `get_schema()` que le explica al LLM las diferencias
- Los **ejemplos few-shot** en el system prompt que muestran el patrón `UNION ALL` correcto
- La **capacidad de autocorrección** del ciclo ReAct, que detecta errores SQL y los repara en la siguiente iteración

---

## 🚀 Cómo ejecutar

1. Abre el notebook en Google Colab
2. Ve a [console.groq.com](https://console.groq.com) → crea una API Key (`gsk_...`)
3. Pega la key en la **Celda 2**
4. Sube los dos archivos CSV al entorno de Colab
5. Ejecuta las celdas en orden: **1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9**

---

*Datos: Incendios Forestales México 2015–2025 · CONAFOR*  
*Stack: Groq · Llama 3.3 70B · SQLite · Pandas · Google Colab*
