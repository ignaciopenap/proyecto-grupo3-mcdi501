# Reporte de Resultados Validados — Evaluación Sumativa 2 (Insumo para Sumativa 3)
**Proyecto:** Análisis Estadístico e Inferencial del Riesgo de Enfermedad Coronaria a 10 Años (*Framingham Heart Study*)  
**Grupo 3:** Victoria Álvarez Pinto, Raúl Hormazábal Figueroa e Ignacio Peña Pizarro  
**Semilla de reproducibilidad:** `42`

## 1. Parámetros Validados (Bootstrap 10.000 remuestras)
- **Edad (`age`, n=4.238):** media = 49,58 años | Clásico [49,33; 49,84] | Percentil [49,33; 49,85] | BCa [49,33; 49,85] -> **Robusto**.
- **Presión sistólica (`sysBP`, n=4.238):** media = 132,35 mmHg | Clásico [131,69; 133,02] | Percentil [131,69; 133,01] | BCa [131,70; 133,02] -> **Robusto**.
- **Colesterol total (`totChol`, n=4.188):** media = 236,72 mg/dL | Clásico [235,37; 238,07] | Percentil [235,37; 238,05] | BCa [235,40; 238,10] -> **Robusto**.
- **Glucosa (`glucose`, n=3.850; 388 faltantes reales = 9,16%):** media = 81,97 mg/dL (BCa [81,25; 82,78], a=+0,01668, SE=0,3825) vs. mediana = 78,00 mg/dL (IC [77,00; 78,00], SE=0,1686); brecha = +3,97 mg/dL (IC [+3,27; +4,77]) -> **Cautela (preferir mediana)**.
- **Diferencias y d de Cohen (CHD - Sin CHD):**
  - `age`: dif = +5,38 años (IC [+4,70; +6,05]) | d de Cohen = +0,644 (IC [+0,561; +0,729]) -> **Robusto**.
  - `sysBP`: dif = +13,29 mmHg (IC [+11,12; +15,44]) | d de Cohen = +0,617 (IC [+0,518; +0,716]) -> **Robusto**.

## 2. Pruebas de Hipótesis Validadas (Permutación 10.000 repeticiones)
- **Edad:** +5,378 años | p_perm = 0,00010 | S1 Welch t = 15,58 (casos completos n=3.656: +5,57 años, t = 15,03) -> **Robusto**.
- **Presión sistólica:** +13,285 mmHg | p_perm = 0,00010 | S1 Welch t = 12,02 (casos completos n=3.656: +13,70 mmHg, t = 11,42) -> **Robusto**.
- **Hipertensión prevalente (`prevalentHyp`):** +13,78 pp (24,70% vs. 10,92%) | p_perm = 0,00010 | S1 Chi² = 132,61 -> **Robusto**.
- **Diabetes mellitus (`diabetes`):** +22,07 pp (36,70% vs. 14,63%) | p_perm = 0,00010 | S1 Chi² = 38,44 -> **Robusto**.

## 3. Estabilidad de Correlaciones (Bootstrap 5.000 remuestras) y Diagnóstico VIF
- **Robustas:** `sysBP` vs. `diaBP` (r=+0,784; [0,769; 0,799]), `age` vs. `TenYearCHD` (r=+0,225; [0,196; 0,253]), `sysBP` vs. `TenYearCHD` (r=+0,216; [0,182; 0,250]).
- **Sensibles a outliers (>P99):** `glucose` vs. `diabetes` (r=+0,618 cae a +0,336 sin top 1%; Spearman +0,225) y `glucose` vs. `TenYearCHD` (r=+0,126 cae a +0,059 sin top 1%).
- **Inestable:** `currentSmoker` vs. `TenYearCHD` (r=+0,019; IC 95% [-0,010; +0,050], cruza cero).
- **VIF de la tríada tensional (revisión obligatoria para S3):** solo cuantitativas -> `sysBP` = 3,11, `diaBP` = 2,85; con los 15 predictores -> `sysBP` = 3,77, `diaBP` = 3,00, `prevalentHyp` = 2,05.

## 4. Simulación Monte Carlo Validada (10.000 cohortes, parámetros de S1)
- **Cohorte N=1.000:** tasa media = 15,19% (teórico 15,20%), MCSE = 0,0113 pp, Rango 95% [13,0%; 17,4%], P99 = 17,9%, P(>17%) = 5,19%.
- **Efecto tamaño:** ancho 95% baja de 13,0 pp (N=100) a 2,0 pp (N=5.000).
- **Sensibilidad preventiva:** variar HTA en +/-5 pp desplaza la tasa media entre 14,50% (P99=17,1%) y 15,87% (P99=18,6%).

## 5. Observaciones Influyentes Identificadas (Jackknife)
- `glucose`: **fila 2893** (394,0 mg/dL) | Jackknife SE = 0,3862 mg/dL.
- `totChol`: **fila 3160** (696,0 mg/dL) | Jackknife SE = 0,6890 mg/dL.
- `sysBP`: **fila 481** (295,0 mmHg) | Jackknife SE = 0,3385 mmHg.

## 6. Recomendaciones Metodológicas para Sumativa 3
1. Tratar los **388 faltantes reales de `glucose` (9,16 %)** y variables sesgadas mediante imputación por mediana dentro de `Pipeline` (sin *data leakage*), e imputar `cigsPerDay` condicionando a `currentSmoker == 1`.
2. Evaluar la tríada colineal **`sysBP` (VIF 3,11 -> 3,77), `diaBP` (2,85 -> 3,00) y `prevalentHyp` (2,05)** (p. ej. conservando `sysBP` + `prevalentHyp` o aplicando regularización L1/L2) junto con `currentSmoker`/`cigsPerDay`.
3. Aplicar `RobustScaler` o transformación logarítmica sobre `glucose` y `totChol` monitoreando las filas influyentes 2893, 3160 y 481.
4. Abordar el desbalance de `TenYearCHD` (15,20%) con `class_weight='balanced'` o remuestreo en entrenamiento y métricas sensibles a la clase minoritaria (Recall, F1, ROC-AUC y PR-AUC).
