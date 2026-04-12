# 🤖 SQL Agent — Mexico Wildfire Data (2015–2025)
 
**AI Agents Lab · Data Science · Fourth Semester, Daniela Gonzalez and Belen Dueñas**
 
This project implements a **ReAct agent** that converts natural language questions into SQL queries, executes them on real wildfire data from Mexico, and responds in Spanish. Built entirely without external frameworks — just Groq + pure Python.
 
---
 
## 🛠️ Technologies used
 
| Tool | Purpose | Cost |
|---|---|---|
| **Groq API** (Llama 3.3 70B) | Agent brain — generates the SQL | Free |
| **SQLite** | In-memory database | Free |
| **Pandas** | CSV reading and result display | Free |
| **Google Colab** | Runtime environment | Free |
 
---
 
## 🗄️ Databases
 
The agent works with **two tables simultaneously** (requirement R7 — Multi-DB):
 
| SQLite Table | Source file | Separator | Records | Access |
|---|---|---|---|---|
| `incendios_historico` | `estadisticasincendiosforestales2015-2024.csv` | `,` | 71,089 | [📂 Download](https://drive.google.com/file/d/1Lw4NJHMfVGirmUo500tEtJs3umFJ2XN_/view?usp=sharing) |
| `incendios_2025` | `2025_Incendios_forestales.csv` | `;` | 7,016 | [📂 Download](https://drive.google.com/file/d/1txA6ER9y50yywLCg0jij5w_NFaE2sljp/view?usp=sharing) |
 
> ⚠️ The two tables **do not share the same column names**. For example, hectares are called `TOTAL_HECTAREAS` in the historical table and `TOTAL_HA` in 2025. The agent handles this through the equivalence table inside `get_schema()`.
 
---
 
## ✅ Requirements met
 
| Requirement | Status | Implementation |
|---|---|---|
| **R1** — DB Connection | ✅ | `sqlite3.connect(':memory:')` with 2 CSVs — Cell 3 |
| **R2** — `execute_sql` | ✅ | Runs SQL and returns result as text — Cell 5 |
| **R3** — `get_schema` | ✅ | Full schema with column equivalence table — Cell 4 |
| **R4** — Manual ReAct loop | ✅ | `while` loop without LangChain or LlamaIndex — Cell 7 |
| **R5** — 3 questions | ✅ | Temporal, geographic and multi-DB analysis — Cell 9 |
| **R6** — Visible trace | ✅ | `💭 THOUGHT → ⚡ ACTION → 👁️ OBSERVATION` — Cell 7 |
| **R7** — Multi-DB *(optional)* | ✅ | Crosses `incendios_historico` + `incendios_2025` — Cell 9 |
 
---
 
## 💬 Questions answered by the agent
 
### Cell 7 — Functionality test
 
**Question:** How many wildfires are in the historical database and how many in 2025?
 
The agent ran two separate queries and combined the results:
 
```
✅ ANSWER: There are 71,089 wildfires in the historical database
           and 7,016 wildfires in 2025.
```
 
**Question:** Which year had the most wildfires?
 
The agent detected an incomplete SQL error on the first iteration, self-corrected by adding the missing alias to the subquery, and answered correctly:
 
```
✅ ANSWER: The year with the most wildfires is 2017,
           with a total of 8,896 recorded fires.
```
 
---
 
### Cell 9 — The 3 required questions (R5)
 
#### 🟢 Question 1 — Temporal analysis
 
**Which year had the highest number of wildfires in the 2015-2024 period and how many did it record?**
 
- The agent queried `incendios_historico`, grouped by `ANIO` and sorted descending.
- Solved in **1 single iteration**.
 
```
✅ ANSWER: The year with the most wildfires was 2017,
           with a total of 8,896 recorded fires.
```
 
#### 🔵 Question 2 — Geographic analysis
 
**What are the 5 states with the largest total area affected in hectares in the 2015-2024 historical database?**
 
- Used `SUM(COALESCE(TOTAL_HECTAREAS, 0))` to correctly handle null values.
- Solved in **1 single iteration**.
 
```
✅ ANSWER:
   1. Guerrero   — 874,687 ha
   2. Jalisco    — 872,254 ha
   3. Chihuahua  — 753,451 ha
   4. Durango    — 491,634 ha
   5. Oaxaca     — 451,837 ha
```
 
#### 🟠 Question 3 — Multi-DB comparison (R7)
 
**Compare the total wildfires and hectares affected in 2025 with the annual average for the 2015-2024 period. Is 2025 above or below the historical average?**
 
- Combined **both tables** with `UNION ALL`, using the correct column names for each.
- The agent found an incomplete SQL error on the first iteration, corrected it on the second using a subquery with `AVG`, and answered on the third.
 
```
                     Wildfires    Hectares
Average 2015-2024     7,108.9     670,439
2025 (ongoing)        7,016       934,476
```
 
```
✅ ANSWER: 2025 is slightly BELOW the average in number of wildfires
           (7,016 vs 7,109), but significantly ABOVE average in
           hectares affected (934,476 vs 670,439). This indicates
           that in 2025 there are fewer but more destructive fires
           than the historical average.
```
 
---
 
## 🔬 Advanced analysis — Cell 10 (exclusive 2025 columns)
 
> **Note on token limits:** During development, Cell 9 exhausted the free daily
> Groq quota (100,000 tokens/day), so Cell 10 was run using a second API Key.
> This happened mainly for three reasons:
> 1. The **System Prompt is very long** — it includes the full schema of both tables
>    with real data samples, adding ~2,000 tokens per call.
> 2. The **ReAct cycle accumulates history** — each iteration resends the entire
>    conversation to the LLM, making calls grow with every step.
> 3. The **70B model consumes more tokens** than smaller models due to the
>    depth of its reasoning in the THOUGHT block.
 
---
 
### 🔬 Analysis 1 — Total firefighters in 2025
 
**How many firefighters participated in total in the 2025 wildfires and what was the average per fire?**
 
- Used the `TOTAL_COMBATIENTES` column, exclusive to `incendios_2025`.
- Solved in **1 single iteration**.
 
```
✅ ANSWER: In 2025, a total of 363,065 firefighters participated in combating fires,
with an average of approximately 51.75 firefighters per fire.

```
 
---
 
### 🔬 Analysis 2 — Wildfires in Protected Natural Areas
 
**How many 2025 wildfires occurred inside protected natural areas and how many hectares did they affect?**
 
- Used the `AREA_NATURAL_PROTEGIDA` column, exclusive to `incendios_2025`.
- Solved in **2 iterations** — in the second it also calculated the average hectares per fire.
 
```
✅ ANSWER: According to the query results, a total of 7016 wildfires occurred
 inside protected natural areas in 2025, affecting a total of 934476.48 hectares.
However, please note that the accuracy of these results may be limited by the available data.

```
 
---
 
### 🔬 Analysis 3 — Historical trend of hectares per fire (2015–2024)
 
**How has the average hectares affected per wildfire changed between 2015 and 2024?**
 
- Used `incendios_historico`, grouped by `ANIO` and calculated the annual average.
- Solved in **1 single iteration**.
 
```
 YEAR  avg_hectares
 2015         23.32
 2016         32.39
 2017         81.65
 2018         70.04
 2019         85.52
 2020         64.08
 2021         90.06
 2022        109.42
 2023        137.63
 2024        208.97
```
 
```
✅ ANSWER:The average hectares affected per wildfire in Mexico has increased dramatically
from 23.32 hectares in 2015 to 208.97 hectares in 2024, representing a percentage increase
of approximately 796.48% over the past decade, with an overall average of 94.31 hectares per fire
for the entire period.

```
 
---
 
## 🔍 Exercise analysis
 
### How the ReAct cycle works
 
The agent follows a three-step loop on each iteration:
 
```
💭 THOUGHT       →  The LLM reasons which columns and table to use
       ↓
⚡ ACTION         →  Python executes the tool (execute_sql or get_schema)
       ↓
👁️ OBSERVATION   →  The result is returned to the LLM as text
       ↓
   (repeats until FINAL ANSWER or maximum 6 iterations)
```
 
### Key findings
 
**1. 2017 was the most critical year** of the 2015-2024 period, with 8,896 fires — approximately 25% more than the annual average of 7,109.
 
**2. The west-north region concentrates the damage.** Guerrero and Jalisco each exceed 870,000 hectares affected, followed by Chihuahua and Durango in the north. These four states account for the largest share of historically affected area.
 
**3. 2025 shows a worrying trend.** With a similar number of fires to the historical average (7,016 vs 7,109), the hectares affected are **39% above** average (934,476 vs 670,439). This suggests that 2025 fires are individually larger in scale.
 
**4. Wildfires are getting bigger.** The average hectares per fire went from 23 ha in 2015 to 209 ha in 2024 — nearly 9 times more in a decade. The trend is consistent and accelerating.
 
**5. The human effort is massive.** In 2025, 363,065 firefighters were mobilized with an average of 51.75 per fire, reflecting the scale of the emergency response operation.
 
### Technical challenge overcome
 
The two databases have columns with different names for the same concept (`TOTAL_HECTAREAS` vs `TOTAL_HA`, `ESTADO` vs `ENTIDAD`, `CAUSA` vs `POSIBLE_CAUSA`). The agent handles this through:
- The **equivalence table** in `get_schema()` that explains the differences to the LLM
- The **few-shot examples** in the system prompt showing the correct `UNION ALL` pattern
- The **self-correction capability** of the ReAct cycle, which detects SQL errors and repairs them in the next iteration
 
---
