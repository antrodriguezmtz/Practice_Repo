## Flujo de Prism
```mermaid
    graph TD
    %% Flujo de Prism
    subgraph Prism_Workflow[Flujo en GraphPad Prism UI-Driven]
        A1[Seleccionar Tipo de Tabla: XY, Column, Grouped] --> B1[Ingresar Datos Brutos]
        B1 --> C1{Botón Analyze}
        C1 --> D1[Elegir Modelo/Prueba basado en la Tabla]
        D1 --> E1[Generación Automática de Resultados y Gráficos]
        E1 --> F1[Ajuste Visual con Mouse]
    end

    %% Equivalencia a Código
    subgraph Code_Workflow[Equivalencia en Python / R Code-Driven]
        A2[Cargar Librerías: pandas, scipy, ggplot2] --> B2[Limpieza de Datos / Data Wrangling / Tidy Data]
        B2 --> C2[Definir Modelo Estadístico: sm.OLS o aov]
        C2 --> D2[Ejecutar Test / Fit]
        D2 --> E2[Extraer Métricas y P-values]
        E2 --> F2[Programar Gráfico: seaborn, matplotlib, plotly]
    end

    %% Conexiones de equivalencia
    A1 -.-> A2
    B1 -.-> B2
    D1 -.-> C2
    E1 -.-> F2
```

## Flujo Tentativo
```mermaid
graph TD
    A[4 Bases de Datos Separadas] --> B[Fusionar datos usando ID único de paciente]
    B --> C[Estadística Descriptiva y Gráficos]
    C --> D{¿Los datos siguen una distribución Normal?}
    
    D -- Sí (Paramétrico) --> E[Prueba de Esfericidad de Mauchly]
    D -- No (No paramétrico) --> F[Prueba de Friedman]
    
    E -- Cumple --> G[ANOVA de Medidas Repetidas]
    E -- No Cumple --> H[ANOVA MR con Corrección <br> ej. Greenhouse-Geisser]
    
    G --> I{¿Valor p < 0.05?}
    H --> I
    F --> J{¿Valor p < 0.05?}
    
    I -- Sí --> K[Comparaciones par a par <br> T de Student pareada + Ajuste Bonferroni]
    I -- No --> L[Fin: No hay cambios significativos en el tiempo]
    
    J -- Sí --> M[Comparaciones par a par <br> Prueba de Wilcoxon + Ajuste Bonferroni]
    J -- No --> L
    
    K --> N[Reporte de Resultados: Magnitud del cambio <br> y Tamaño del Efecto]
    M --> N
```

## Flujo de Procedimiento propuesto

1. Manipulacion y preparacion de datos
2. Carga de datos
3. Limipieza y Transformacion de datos
3. Agregaciones, joins
4. EDA
5. Estadistica Descriptiva
6. Analisi de destribuciones y outliers
7. Correlacion y analisis bivariado
8. Generacion de hipotesis apartir del EDA
9. Test de hipotesis
9. Interpretacion de resultados y limitaciones.

Este es un excelente esquema de trabajo. Aplicado a tu estudio clínico de seguimiento postquirúrgico (escalas VAS, DN4, DASH, etc.), el proceso se vería de la siguiente manera para asegurar que el análisis sea robusto y publicable:

---

### 1. Manipulación y Preparación de Datos
Antes de tocar el software, define la estructura.
* **Identificación de variables:** Clasifica tus variables en dependientes (puntajes de las escalas) e independientes (tiempo: 1, 2, 3, 4).
* **Formato de archivos:** Asegúrate de que todas las bases (meses 1 al 4) tengan el mismo formato de nombres de columnas (ej: `ID_Paciente`, `VAS`, `DASH`).

### 2. Carga de Datos
* Importación de los archivos (CSV, Excel o SQL).
* Verificación de que los tipos de datos sean correctos (ej: que el puntaje de VAS sea numérico y no texto).

### 3. Limpieza y Transformación de Datos
* **Manejo de valores nulos:** En estudios clínicos es vital identificar quién no asistió a los meses 6 o 9 (pérdida de seguimiento). ¿Vas a eliminar a esos pacientes o usarás imputación de datos?
* **Estandarización:** Verificar que las escalas estén en los rangos correctos (ej: VAS de 0 a 10).

### 3. [Bis] Agregaciones y Joins
* **El "Merge" Longitudinal:** Unir las 4 bases mediante la columna `ID_Paciente`.
* **Transformación de formato:** Para el análisis estadístico, a veces necesitarás el formato **"Wide"** (una fila por paciente con 4 columnas de tiempo) o el formato **"Long"** (cuatro filas por paciente, una por cada tiempo).

### 4. EDA (Análisis Exploratorio de Datos)
* **Visualización de tendencias:** Gráficos de líneas individuales para ver cómo evolucionó cada paciente.
* **Detección visual:** ¿Hay una caída drástica del dolor (VAS) justo después del mes 1?

### 5. Estadística Descriptiva
* Generar una tabla resumen con **Media, Mediana, Desviación Estándar y Rangos** para cada escala en cada uno de los 4 momentos.
* Calcular el "Delta" (la diferencia neta) entre el mes 1 (pre-op) y el mes 4 (9 meses post-op).

### 6. Análisis de Distribuciones y Outliers
* **Pruebas de Normalidad:** Aplicar *Shapiro-Wilk* a cada escala. Esto determinará si usas ANOVA o Friedman.
* **Identificación de Outliers:** ¿Hay algún paciente que empeoró drásticamente mientras todos mejoraron? Estos casos deben analizarse clínicamente (¿hubo complicación quirúrgica?).

### 7. Correlación y Análisis Bivariado
* **Inter-escalas:** ¿La disminución en la escala DN4 (dolor neuropático) se correlaciona con una mejora en la escala DASH (funcionalidad)?
* **Uso de coeficientes:** *Pearson* (si hay normalidad) o *Spearman* (si no la hay).

### 8. Generación de Hipótesis a partir del EDA
* Ejemplo: "La mayor recuperación funcional (DASH) ocurre entre el mes 1 y el mes 3, estabilizándose después del mes 6".
* Ejemplo: "El componente neuropático (DN4) responde más lento que el dolor agudo (VAS)".

### 9. Test de Hipótesis
* **Prueba de significancia:** Ejecutar el **ANOVA de Medidas Repetidas** o **Prueba de Friedman** según lo decidido en el paso 6.
* **Post-Hoc:** Realizar comparaciones por pares (Mes 1 vs Mes 2, Mes 2 vs Mes 3, etc.) con ajuste de *Bonferroni* para ver exactamente cuándo ocurre la mejoría.

### 9. [Bis] Interpretación de Resultados y Limitaciones
* **Significancia vs. Relevancia Clínica:** Un cambio puede ser estadísticamente significativo ($p < 0.05$) pero no ser importante para la vida del paciente.
* **Limitaciones:** Declarar si hubo sesgos, si el tamaño de la muestra fue pequeño o si la pérdida de pacientes a los 9 meses afectó la potencia del estudio.

---

### Resumen del Flujo de Trabajo

| Fase | Acción Clave en tu caso |
| :--- | :--- |
| **Preparación** | Unificar nombres de columnas en los 4 meses. |
| **Limpieza** | Gestionar a los pacientes que no volvieron a consulta. |
| **EDA** | Ver si la curva de dolor baja o se mantiene plana. |
| **Test** | Comparar si la media del Mes 1 es diferente a la del Mes 4. |
| **Cierre** | Explicar qué significan esos números para la recuperación del paciente. |

¿Hay alguna escala en particular (como el DASH o el McGill) en la que sospeches que los datos tendrán mucha variación o valores perdidos?


### Diagramea de Flujo
```mermaid
    graph TD
    
    
    1[1. Manipulación y preparación de datos]:::fase -->|Estandarizar nombres de columnas y variables| 2[2. Carga de datos]:::fase
    
    2 -->|Importar archivos de los 4 momentos clínicos| 3a[3. Limpieza y transformación de datos]:::fase
    
    3a -->|Gestionar abandonos y verificar rangos de escalas| 3b[3. Agregaciones, joins]:::fase
    
    3b -->|Unir por ID de paciente en formato Wide o Long| 4[4. EDA]:::fase
    
    4 -->|Graficar evolución temporal de VAS, DASH, etc.| 5[5. Estadística descriptiva]:::fase
    
    5 -->|Calcular medias, medianas y deltas por mes| 6[6. Análisis de distribuciones y outliers]:::fase
    
    6 -->|Evaluar normalidad y detectar pacientes atípicos| 7[7. Correlación y análisis bivariado]:::fase
    
    7 -->|Relacionar escalas entre sí ej. Dolor vs Función| 8[8. Generación de hipótesis a partir del EDA]:::fase
    
    8 -->|Plantear qué meses presentan diferencias reales| 9a[9. Test de hipótesis]:::fase
    
    9a -->|Ejecutar ANOVA / Friedman y pruebas Post-Hoc| 9b[9. Interpretación de resultados y limitaciones]:::fase
    
    9b -->|Concluir relevancia clínica y admitir sesgos| FIN((Fin del Análisis))
```