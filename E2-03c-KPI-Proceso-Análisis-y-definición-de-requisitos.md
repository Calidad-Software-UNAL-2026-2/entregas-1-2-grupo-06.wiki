# Entrega 2 · Paso 3c — KPI del proceso Análisis y definición de requisitos
 
---
 
## 1. Identificación del proceso
 
- **Proceso:** Análisis y definición de requisitos. Responsable (líder del proceso): Andrés Felipe Muñoz.
- **Caracterización en la Entrega 1:** [[07d-Proceso-Analisis-y-definicion-de-requisitos]]
- **Por qué fue crítico:** según [[07a-Aplicacion-Normativa]] es el segundo proceso con mayor peso (30 de 219 relaciones). Toca los 23 RNF (tabla 1.1), los riesgos RSG-02 y RSG-04 (tabla 1.2) y cinco actividades de la ruta crítica: ACT-01 (línea base) y ACT-04, 15, 26 y 34 (refinamiento de cada incremento) (tabla 1.3). Una definición incompleta o incorrecta produce incumplimientos de calidad, afecta la precisión de las predicciones y provoca reprocesos en las actividades de diseño e implementación que dependen de ella.
 
## 2. Objetivo GQM
 
*"Analizar [el proceso] con el propósito de [controlarlo / mejorarlo] con respecto a [foco], desde el punto de vista de [rol del proyecto], en el contexto de [proyecto]."*
 
> Objetivo: **Analizar el proceso de análisis y definición de requisitos con el propósito de controlarlo con respecto a la completitud verificable de la especificación, a la validación previa con el interesado y a la estabilidad de la línea base de cada incremento, desde el punto de vista del responsable del proceso (Andrés Felipe Muñoz), en el contexto del proyecto FinAnalyze.**
 
## 3. Preguntas
 
| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Queda cada requisito especificado de forma que se pueda verificar: criterios de aceptación en los funcionales, y métrica y umbral numéricos en los no funcionales? | RNF-01 a RNF-23 (07a, tabla 1.1), por ejemplo RNF-22 (#66, 5 min en el 95 % de los casos) y RNF-15 (#59, mejora del 30 % medida con MAPE) |
| P2 | ¿Se validan los requisitos del incremento con el interesado antes de que empiece su diseño, en particular las condiciones de los cálculos predictivos y los formatos de datos del cliente? | RSG-02 (#72, desviación del algoritmo predictivo) y RSG-04 (#74, estructuras de datos incompatibles) |
| P3 | ¿Permanece estable la línea base de cada incremento después de refinada, de modo que no se rehagan las actividades de diseño que dependen de ella? | Actividades de la ruta crítica ACT-04 (#79), ACT-15 (#90), ACT-26 (#101) y ACT-34 (#109), y ACT-01 (#76) para la línea base inicial |
 
## 4. KPI
 
| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1. Completitud verificable de la especificación** | P1 | **Fórmula:** C = (R_ok / R_inc) × 100.<br>**R_inc:** requisitos funcionales y no funcionales del incremento (sub-issues de sus módulos).<br>**R_ok:** requisitos cuyo Issue cumple la lista de control: los funcionales, con criterios de aceptación en formato Dado/Cuando/Entonces, módulo asignado y necesidad u objetivo de origen; los no funcionales, con métrica y umbral numéricos y su origen.<br>**Fuente:** Issues de los requisitos, revisados por otro integrante con la lista de control.<br>**Cuándo:** al cerrar la actividad de refinamiento (ACT-01, 04, 15, 26 y 34). | Razón (%) | 100 % | < 90 % | **Meta:** sin criterios o umbrales medibles no se puede verificar el requisito (KPI-2 de 07c), y el PMP (cláusula 6.1) exige criterios de aceptación en cada requisito.<br>**Umbral:** con 19 requisitos (V1), el 90 % tolera 1 requisito incompleto, que se puede completar en el diseño; con 2 o más ya hay una proporción mayor al 10 % que obliga a rehacer la especificación antes de diseñar. |
| **KPI-2. Requisitos validados con el interesado antes de su diseño** | P2 | **Fórmula:** V = (R_val / R_inc) × 100.<br>**R_val:** requisitos del incremento cuyos criterios de aceptación fueron revisados y aprobados por el docente o monitor (interesado hipotético), con comentario de aprobación fechado en su Issue, antes del inicio de la actividad de diseño del incremento (ACT-05, 16, 27 o 35).<br>**Fuente:** Issues de los requisitos y fecha de inicio de la actividad de diseño en el Roadmap.<br>**Cuándo:** el día en que inicia la actividad de diseño. Además, el 100 % de los requisitos de MOD-02 (RF-08 a RF-15, RNF-17 y RNF-21) debe estar validado antes del diseño del incremento 1. | Razón (%) | 100 % | < 90 % | **Meta:** 07d responde a RSG-04, riesgo de probabilidad alta, definiendo los formatos y reglas de los datos del cliente (estrategia «Evitar»), y a RSG-02 con las condiciones esperadas para los cálculos; ambas respuestas solo sirven si el interesado las valida antes del diseño.<br>**Umbral:** el 90 % tolera 1 requisito sin validar en V1; más de uno deja sin revisar condiciones que luego se descubren en integración, donde corregirlas es más costoso. |
| **KPI-3. Estabilidad de la línea base del incremento** | P3 | **Fórmula:** E = (C_post / R_base) × 100.<br>**C_post:** solicitudes de cambio aprobadas sobre requisitos de la línea base del incremento, después de cerrar su actividad de refinamiento y antes de cerrar el hito.<br>**R_base:** requisitos de la línea base del incremento.<br>**Fuente:** Issues de cambio (etiqueta `cambio`, PMP cláusula 6.1) con su fecha de aprobación, y sub-issues de los módulos.<br>**Cuándo:** al cierre de cada hito de versión. | Razón (%) (menor es mejor) | ≤ 5 % | > 10 % | **Meta:** el 5 % es el porcentaje de la reserva de gestión del PMP (cláusula 5.2.4) para cambios aprobados y riesgos no identificados; se toma como el nivel de cambio que el plan asume.<br>**Umbral:** el doble de lo asumido. Un cambio tardío reabre el diseño (ACT-05, 16, 27 y 35 dependen del refinamiento) y las actividades siguientes están en la ruta crítica, así que la reserva ya no cubriría el efecto. Ambos valores son referencias propuestas por el equipo. |
 
## 5. Convenciones de registro
 
- Los valores se calculan al cierre de cada hito y se informan en la revisión de hito (PMP, cláusulas 8.7 y 8.8). Otro integrante distinto de Andrés Felipe Muñoz revisa el cálculo.
- La etiqueta `cambio` se agregaría a los Issues de solicitud de cambio de requisitos (PMP, cláusula 6.1) durante el desarrollo. Es una convención simulada con propósitos académicos, porque el producto no se desarrollará.
- Como el sistema aún no está construido, en esta entrega no se calculan valores reales: el valor que dispara el ciclo PDCA es simulado (Paso 4).