# Teoría de respaldo — tu bloque: Portada a Q04

> **Aviso de reparto:** el `GUION-PRESENTACION.md` del repo (commit
> `8b200b3`) todavía dice "Sergio 1–10 / Arbués 11–20". Este documento asume
> el **acuerdo nuevo, verbal, fuera del repo**: tú tomas **portada,
> contenido, cómo leer el dataset, tipos de preguntas y Q01–Q04**; Sergio
> expone **a partir de Q05** (Q05 en adelante, más conclusiones y
> referencias). Si el `.md`/`.tex` del repo se actualiza para reflejar esto,
> dímelo y ajusto este documento a esa versión.

Formato: datos concretos primero, para que los puedas soltar en la
exposición sin dudar. Prosa mínima.

---

## 1. Hadoop en una tabla

| Pieza | Qué hace | En este lab |
| --- | --- | --- |
| HDFS (NameNode + DataNode) | Guarda archivos partidos en bloques | Replicación = 1, sin tolerancia real a fallos |
| YARN (ResourceManager + NodeManager) | Reparte CPU/memoria y ejecuta tareas | Un solo nodo, 5 contenedores Docker |
| MapReduce | Map → Shuffle/Sort → Reduce | API antigua `mapred`/`JobConf`, no la moderna |
| JobHistory Server | Historial de jobs terminados | Puerto `19888` |

- Map: procesa una línea, emite `(clave, valor)`.
- Shuffle/Sort: agrupa todos los valores de la misma clave en el mismo
  Reducer — esto es lo que hace posible agrupar por año, departamento, etc.
- Reduce: agrega la lista de valores de una clave → una salida.
- Puertos: `9870` NameNode, `8088` ResourceManager, `8042` NodeManager,
  `19888` JobHistory.
- Qué NO demuestra este lab: escalamiento horizontal real, alta
  disponibilidad, tolerancia a fallos.

---

## 2. El dataset — datos duros

| Dato | Valor |
| --- | --- |
| Fuente | MINCETUR, Plataforma Nacional de Datos Abiertos |
| Nombre oficial | "Indicadores mensuales de ocupabilidad de establecimientos de hospedaje colectivo" |
| Archivos originales | 7 CSV (2019, 2020, 2021, 2022, 2023, 2024, 2025-I) |
| Registros consolidados | **38,730** |
| Columnas | 24 |
| Rango temporal | 2019 a junio 2025 (2025 solo 1er semestre) |
| Departamentos | 25 |
| Uso del filtro TT/TT | 1,950 filas TT/TT en todo el dataset (usado en Q06 y varias más) |

**Por qué se eligió:** respaldo normativo (MEF lo usa para estimar demanda
en inversión pública turística) + uso previo en tesis regionales, pero
**nadie lo había procesado con Hadoop/ML**. No es big data por volumen —
es por variedad (25 dep. × clases × categorías) y por lo sucio del esquema.

**Problemas reales resueltos al consolidar:**
1. Esquema distinto 2019–2023 (23 col., sin ID) vs. 2024–2025 (24 col., con
   `ID_CLASE`/`ID_CATEGORIA`/`FECHA_CORTE`). Solo `MES`, `CLASE`,
   `DEPARTAMENTO` se mantienen igual.
2. Decimales con coma (`9,36`) → punto.
3. Encoding Latin-1 → UTF-8.
4. Separador `;`, no coma.
5. Filas TT/TT mezcladas con desagregadas (ver abajo).
6. 2025 incompleto (enero–junio).

**Códigos `TT`:** son reales, vienen en `ID_CLASE` e `ID_CATEGORIA` (texto
"TODAS CONSOLIDADAS"). Clase `01`=HOTEL, categoría `01`=1 estrella, por
ejemplo. `TT`/`TT` = total departamental del mes, sumando todo internamente.
Sin filtrarlo, cualquier suma nacional/departamental **se duplica**.

**Definiciones clave:**
- TNOH = ocupación de **habitaciones**. TNOC = ocupación de **plazas-cama**
  (una habitación doble = 2 plazas-cama).
- Arribo = huésped al **llegar** (1 vez). Pernoctación = cada **noche** que
  se queda (alguien 3 noches = 1 arribo + 3 pernoctaciones).

---

## 3. Las 14 preguntas por familia (diapositiva "Tipos y preguntas")

| Ítem práctica | Consultas | Familia | Diseño MapReduce |
| --- | --- | --- | --- |
| 1a–1e | Q01–Q05 | Agregación con 2+ campos | Una etapa: Mapper arma clave, Reducer suma/promedia |
| 2 | Q06 | Estadística descriptiva | Clave global única, un Reducer calcula media/mediana/desv. |
| 3 | Q07 | Búsqueda de texto | Sin Reducer (map-only) |
| 4 | Q08 | Extremos | Un Reducer con `HashMap` en memoria |
| 5a–5b | Q09–Q10 | Comparación encadenada | Dos jobs MapReduce (el 2° lee la salida del 1°) |
| 6a–6b | Q11–Q12 | Clasificación | Reducer entrena Naive Bayes / logística |
| 7a–7b | Q13–Q14 | Regresión | Reducer entrena lineal / Ridge |

---

## 4. Tus cuatro consultas (Q01–Q04, ítems 1a–1d)

Patrón común: Mapper filtra **TT/TT** (total departamental del mes), arma
clave, Reducer agrega. Una sola etapa MapReduce en las cuatro. Q05 (ítem 1e,
estacionalidad) ya la expone Sergio — igual queda resumida en la sección 5
por si te preguntan.

### Q01 — Arribos nacionales vs. extranjeros por año (1a)

- **Mapper:** filtra TT/TT. Clave = año. Valor =
  `arribos_nacionales,arribos_extranjeros`.
- **Reducer:** dos sumas acumuladas (nacional y extranjero) por año.
- **Datos completos (nacional / extranjero, en millones):**

  | Año | Nacional | Extranjero |
  | --- | ---: | ---: |
  | 2019 | 54.90 | 8.26 |
  | 2020 | 34.59 | 1.78 |
  | 2021 | 45.71 | 2.06 |
  | 2022 | 48.23 | 5.03 |
  | 2023 | 48.47 | 4.51 |
  | 2024 | 50.88 | 6.69 |
  | 2025 (6 meses) | 26.36 | 3.61 |

  Caída de 2019→2020: −37 % nacional, −78 % extranjero. 2024 ya supera a
  2019 en extranjero relativo pero no en nacional. 2025 no se compara
  directo (solo 6 meses).

### Q02 — TNOH media por departamento y año (1b)

- **Mapper:** filtra TT/TT. Clave = `año;departamento`. Valor = `TNOH,1`.
- **Reducer:** `media = suma_TNOH / cantidad_meses`. Promedio simple, **no**
  ponderado por habitaciones.
- **2024:** Callao **41.60** (máximo), Loreto **12.99** (mínimo). Misma
  tabla que reutiliza Q08 para sacar extremos.

### Q03 — TNOH y TNOC por clase de hospedaje (1c)

- **Mapper:** conserva categoría `TT` pero **excluye** clase `TT` (compara
  HOTEL, HOSTAL, RESORT, etc. entre sí). Clave = `año;clase`. Valor =
  `TNOH,TNOC,1`.
- **Reducer:** promedia ambas tasas por separado.
- **2024, resorts:** TNOH **46.77**, TNOC **48.28**. TNOC > TNOH porque una
  habitación puede tener varias plazas-cama ocupadas.

### Q04 — Empleos por cada 100 habitaciones (1d)

- **Mapper:** filtra TT/TT. Clave = `año;departamento`. Valor =
  `empleo,habitaciones`.
- **Reducer:** suma empleo total y habitaciones total del año (no promedia
  razones mensuales), luego `100 × empleo / habitaciones`.
- **2024:** Lima **54.36** (máximo). No mide productividad ni calidad del
  empleo, solo intensidad relativa a capacidad instalada.

---

## 5. Lo que sigue (expone Sergio desde aquí) — resumen por si preguntan

### Q05 — Estacionalidad mensual (1e)

Mapper filtra TT/TT, clave = mes (01–12, sin año ni departamento), valor
`arribos,pernoctaciones`. Reducer suma todos los años/departamentos de ese
mes. Enero acumula más (33.59 M arribos, 43.79 M pernoctaciones) que
diciembre (27.47 M / 34.23 M), pero enero–junio incluyen 7 años
(2019–2025) y julio–diciembre solo 6 — esa asimetría explica en parte por
qué enero "gana".

A partir de aquí (Q06 estadística descriptiva, Q07 búsqueda, Q08 extremos,
Q09–Q10 jobs encadenados, Q11–Q14 clasificación/regresión, conclusiones y
referencias) es bloque de Sergio. Si quieres ese detalle documentado aquí
también, dímelo y lo agrego.

---

## 6. Preguntas trampa (respuesta corta)

- **¿Por qué Hadoop si el dataset es chico?** Variedad (25 dep. × clases ×
  categorías) y heterogeneidad de esquema 2019→2024, no volumen.
- **¿Qué es TT/TT?** Código real del dataset (`ID_CLASE`/`ID_CATEGORIA` =
  `TT`, "TODAS CONSOLIDADAS"). Sin filtrarlo se duplica cualquier suma.
- **¿Por qué Q02 no está ponderado?** Cada mes pesa igual, sin importar
  cuántas habitaciones tuvo ese departamento ese mes.
- **¿Por qué Q04 suma antes de dividir (no promedia razones mensuales)?**
  Para no darle igual peso a un mes con poca capacidad que a uno con mucha;
  se sostiene la razón sobre el total anual real.
- **¿Por qué enero "gana" en Q05?** Porque el rango enero–junio incluye 7
  años (2019–2025) y julio–diciembre solo 6 — no es 100 % comparable.
- **¿Esto es un clúster real?** Daemons reales, pero todos en una sola
  máquina vía Docker. Replicación 1 = sin tolerancia real a fallos.

---

## Glosario mínimo

- **TT/TT**: fila de resumen departamental del mes (código real del
  dataset, no inventado).
- **TNOH/TNOC**: ocupación de habitaciones / de plazas-cama.
- **Shuffle**: transporte de pares clave-valor hacia el Reducer que le
  corresponde a cada clave.
- **Job encadenado**: un MapReduce cuya entrada es la salida de otro
  (no aplica a Q01–Q05, todas son de una sola etapa).
