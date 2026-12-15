# Entrega 2 · Paso 03b — KPI del proceso Integración y pruebas del sistema
 
---
> Revisión cruzada · Revisor: Tomás Ospina · Fecha: 14/12/2026
> Alcance: KPI del proceso 07c.
> Verificado: Revisión cruzada: E2-03b KPI Proceso Integración y pruebas del sistema — revisor Tomas Ospina ; sin hallazgos.
> Hallazgos: Ninguno.
> Resultado: Aprovado. 

## 1. Identificación del proceso
 
- **Proceso:** Integración y pruebas del sistema. Responsable (líder del proceso): Alejandro Pérez.
- **Caracterización en la Entrega 1:** [[07c-Proceso-Integración-y-pruebas-del-sistema]]
- **Por qué fue crítico:** según [[07a-Aplicacion-Normativa]] es el proceso con mayor peso de los tres seleccionados (32 de 219 relaciones). Toca los 23 RNF (tabla 1.1), los riesgos RSG-01, RSG-02, RSG-03 y RSG-04 (tabla 1.2) y cinco actividades de la ruta crítica por incremento: ACT-12, 23, 31, 39 y 42 (tabla 1.3). Es el punto donde confluyen el backend en Python y el frontend en JavaScript y D3.js: un fallo aquí materializa el riesgo de latencia y compromete los RNF más estrictos (tiempo de respuesta, concurrencia y entrega de alertas).
 
## 2. Objetivo GQM
 
*"Analizar [el proceso] con el propósito de [controlarlo / mejorarlo] con respecto a [foco], desde el punto de vista de [rol del proyecto], en el contexto de [proyecto]."*
 
> Objetivo: **Analizar el proceso de integración y pruebas del sistema con el propósito de controlarlo con respecto al cumplimiento de su cronograma, a la cobertura de la verificación de los requisitos y a la eficacia con que detecta los defectos antes de la entrega, desde el punto de vista del responsable del proceso (Alejandro Pérez), en el contexto del proyecto FinAnalyze.**
 
## 3. Preguntas
 
| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Terminan en su fecha las actividades de integración y pruebas de cada incremento, que están en la ruta crítica? | Actividades de la ruta crítica ACT-12 (#87), ACT-23 (#98), ACT-31 (#106), ACT-39 (#114) y ACT-42 (#117); todas tienen holgura 0 |
| P2 | ¿Cada requisito del incremento llega a la entrega con evidencia registrada de que se verificó, en especial los de rendimiento, concurrencia y alertas? | RNF-01 (#9), RNF-02 (#10) y RNF-22 (#66), citados en la justificación de 07c; y RNF-20 (#47), exactitud de los cálculos, que 07c verifica contra el cálculo manual |
| P3 | ¿Detecta el equipo los defectos durante la integración y las pruebas, antes de que lleguen a la revisión de hito con el docente o al entorno desplegado? | RSG-01 (#71, latencia de sincronización), RSG-02 (#72, desviación del algoritmo predictivo) y RSG-04 (#74, estructuras de datos incompatibles), que 07a asigna a este proceso |
 
## 4. KPI
 
| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1. Desviación de cronograma de la integración y pruebas** | P1 | **Fórmula:** D = fecha real de cierre − fecha objetivo, en días hábiles (lunes a viernes).<br>**Qué se cuenta:** para cada incremento, la actividad de integración y pruebas (ACT-12, 23, 31, 39 o 42). Si cierra antes de su fecha, D se reporta como 0.<br>**Fuente:** fecha de cierre del Issue `[ACT-XX]` y *Target date* de la vista Roadmap del Project.<br>**Cuándo:** al cerrar cada actividad y se consolida al cierre del hito. | Razón (días hábiles) | D ≤ 0 | D > 1 día hábil | **Meta:** las cinco actividades están en la ruta crítica con holgura 0, y el PMP (cláusula 6.3) obliga a analizar cualquier atraso en ellas, por lo que la meta es cerrar en fecha.<br>**Umbral:** un día hábil es más de 2 desviaciones estándar PERT de cada actividad (σ = 0,46 d en ACT-12; 0,26 en ACT-23; 0,15 en ACT-31; 0,08 en ACT-39; 0,35 en ACT-42), así que un atraso mayor ya no es variación esperada. Además, la reserva de 3,8 semanas es compartida por 36 actividades críticas. |
| **KPI-2. Cobertura de verificación del incremento** | P2 | **Fórmula:** C = (R_ver / R_inc) × 100.<br>**R_inc:** requisitos funcionales y no funcionales del incremento, es decir, los sub-issues de sus módulos (V1: MOD-01 y MOD-02; V2: MOD-03 y MOD-04; V3: MOD-05; V4: MOD-06 y los RNF transversales de MOD-00). Por ejemplo, V1 tiene 19: RF-01 a RF-15 y RNF-08, 11, 17 y 21.<br>**R_ver:** requisitos con, al menos, un comentario de verificación en su Issue que indique método (prueba, demostración, análisis o inspección), fecha, resultado y evidencia.<br>**Fuente:** Issues de los requisitos.<br>**Cuándo:** al cerrar la actividad de integración y pruebas y al cierre del hito.<br>*Mide si se verificó, no si el requisito pasó: eso es producto.* | Razón (%) | 100 % al cierre del hito | < 90 % al cerrar la actividad de integración y pruebas | **Meta:** el PMP (cláusula 6.3) exige para cerrar un hito que los requisitos del incremento tengan sus criterios verificados y los umbrales medidos.<br>**Umbral:** con 90 % se tolera, en V1 (19 requisitos), como máximo 1 requisito sin verificar al cerrar la actividad, que aún puede completarse durante el despliegue y la revisión de cierre; con 2 o más (< 90 %) la verificación pendiente es significativa y, como las actividades siguientes también están en la ruta crítica, completarla retrasaría el hito. |
| **KPI-3. Eficacia de detección de defectos (DDE)** | P3 | **Fórmula:** DDE = D_eq / (D_eq + D_esc) × 100.<br>**D_eq:** Issues de defecto del incremento abiertos por el equipo mientras ejecuta la integración y pruebas (desde el inicio de la actividad hasta antes de la revisión de hito).<br>**D_esc:** Issues de defecto del mismo incremento detectados en la revisión de hito con el docente o después del despliegue.<br>**Fuente:** Issues con etiqueta `bug` (en 07c, «Issue de tipo bug») y su campo «Detectado en».<br>**Cuándo:** al cierre de cada hito de versión y al cierre de HIT-4.<br>Si D_eq + D_esc < 5, el valor se informa, pero no activa alerta, por la muestra pequeña. | Razón (%) | ≥ 90 % | < 85 % | **Referente externo:** Capers Jones (2011, «Software Defect Removal Efficiency») reporta que el promedio de eficiencia de remoción de defectos antes de la entrega ronda el 85 % y que los mejores proyectos superan el 95 %.<br>**Meta:** 90 %, por encima del promedio, porque el proceso es la principal barrera de calidad antes del despliegue (07c).<br>**Umbral:** 85 %, el promedio de la industria: por debajo de él el proceso detecta menos que un proceso típico. |
 
## 5. Convenciones de registro
 
- Los valores de los KPI se calculan al cierre de cada hito y se informan en la revisión de hito (PMP, cláusulas 8.7 y 8.8). Otro integrante distinto de Alejandro Pérez revisa el cálculo.
- La etiqueta `bug` y el campo «Detectado en» (integración y pruebas / revisión de hito / posterior al despliegue) se agregarían al Issue de defecto cuando el equipo lo cree. Es la convención de 07c, simulada con propósitos académicos.
- Como el sistema aún no está construido, en esta entrega no se calculan valores reales: el valor que dispara el ciclo PDCA es simulado (Paso 4).