# Entrega 2 · Paso 3d — KPI del proceso Diseño de arquitectura y componentes
 
>Revisión cruzada · Revisor: Andrés Muñoz · Fecha: 14/12/2026
>Alcance: KPI del proceso Diseño de arquitectura y componentes, 03d.
>Verificado: Revisión cruzada: E2-03d KPI Proceso Diseño de arquitectura y componentes — revisor Andrés Muñoz; sin hallazgos.
>Hallazgos: Ninguno.
>Resultado: Aprobado.
---
 
## 1. Identificación del proceso
 
- **Proceso:** Diseño de arquitectura y componentes. Responsable (líder del proceso): Tomás Ospina.
- **Caracterización en la Entrega 1:** [[07e-Proceso-Diseño-de-arquitectura-y-componentes]]
- **Por qué fue crítico:** según [[07a-Aplicacion-Normativa]] toca 16 RNF (tabla 1.1: rendimiento, disponibilidad, escalabilidad, seguridad, interoperabilidad y mantenibilidad), los riesgos RSG-01, RSG-02, RSG-03 y RSG-04 (tabla 1.2) y cinco actividades de la ruta crítica: ACT-02 (arquitectura global) y ACT-05, 16, 27 y 35 (diseño de cada incremento) (tabla 1.3). Es anterior a la implementación y a las pruebas, por lo que sus defectos se propagan, y un diseño inadecuado aumenta los riesgos técnicos y retrasa la implementación y la integración.
 
## 2. Objetivo GQM
 
*"Analizar [el proceso] con el propósito de [controlarlo / mejorarlo] con respecto a [foco], desde el punto de vista de [rol del proyecto], en el contexto de [proyecto]."*
 
> Objetivo: **Analizar el proceso de diseño de arquitectura y componentes con el propósito de controlarlo con respecto a la cobertura de los requisitos no funcionales en las decisiones de diseño, a la evaluación de las decisiones críticas y al retrabajo de diseño, desde el punto de vista del responsable del proceso (Tomás Ospina), en el contexto del proyecto FinAnalyze.**
 
## 3. Preguntas
 
| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Tiene cada requisito no funcional que depende del diseño una decisión arquitectónica documentada que lo atienda y que indique cómo se verificará? | Los 16 RNF que 07a asigna a este proceso, por ejemplo RNF-01 (#9, 2 s), RNF-02 (#10, 1000 usuarios), RNF-03 (#11, disponibilidad) y RNF-07 (#15, escalabilidad) |
| P2 | ¿Se evalúan con alternativas y criterios las decisiones que responden a los riesgos técnicos y a los requisitos de mayor exigencia? | RSG-01 (#71, latencia), RSG-02 (#72, algoritmo predictivo), RSG-03 (#73, nube) y RSG-04 (#74, datos del cliente) |
| P3 | ¿Se mantiene el diseño sin cambios importantes después de empezar la implementación, de la que es predecesor? | Actividades de la ruta crítica ACT-02 (#77), ACT-05 (#80), ACT-16 (#91), ACT-27 (#102) y ACT-35 (#110) |
 
## 4. KPI
 
| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1. Cobertura de RNF en decisiones de diseño** | P1 | **Fórmula:** K = (N_dec / N_rnf) × 100.<br>**N_rnf:** RNF que 07a asigna al diseño y que corresponden al incremento (16 en el diseño global de ACT-02; en cada incremento, los de sus módulos).<br>**N_dec:** RNF con una decisión arquitectónica registrada que indica qué componente o mecanismo lo atiende y cómo se verificará.<br>**Fuente:** registro de decisiones y tabla de trazabilidad en la wiki de diseño; el origen del RNF se consulta en su Issue.<br>**Cuándo:** al cerrar ACT-02 y la actividad de diseño de cada incremento (ACT-05, 16, 27 y 35). | Razón (%) | 100 % | < 90 % | **Meta:** cada RNF sin decisión de diseño se descubre en integración, donde corregirlo cuesta más; 07e exige trazar el diseño a los requisitos.<br>**Umbral:** con 16 RNF, el 90 % tolera 1 sin decisión, que se puede resolver en el incremento siguiente; con 2 o más (< 90 %) el diseño global no atiende a suficientes requisitos como para empezar la implementación. |
| **KPI-2. Decisiones críticas evaluadas** | P2 | **Fórmula:** Q = (D_eval / D_crit) × 100.<br>**D_crit:** decisiones arquitectónicas críticas identificadas en ACT-02, como mínimo las que responden a RSG-01 a RSG-04 y a RNF-01 y RNF-02, es decir, al menos 6.<br>**D_eval:** decisiones críticas registradas con, al menos, dos alternativas, los criterios de evaluación y la razón de la elección.<br>**Fuente:** registro de decisiones de la wiki de diseño.<br>**Cuándo:** al cerrar ACT-02 y al cerrar cada actividad de diseño de incremento si surgen nuevas decisiones críticas. | Razón (%) | 100 % | < 100 % | **Meta y umbral coinciden:** las decisiones críticas son pocas (al menos 6) y están ligadas a riesgos de impacto alto (RSG-01, 02 y 03) o a los RNF más exigentes; con tan pocas, una sola decisión sin evaluar ya es una proporción grande (1 de 6 = 17 %) y no hay margen de tolerancia. 07e aplica DAR para registrar la elección y su razón. |
| **KPI-3. Retrabajo de diseño** | P3 | **Fórmula:** R = (C_mod / C_inc) × 100.<br>**C_mod:** componentes del incremento cuyo diseño tuvo que modificarse después de iniciada su implementación (ACT-09, 11, 17, 19, 28, 30, 36 o 38) por un defecto o una omisión de diseño. Se identifican por Issues `bug` marcados con origen «diseño» o por un cambio fechado en la página de diseño.<br>**C_inc:** componentes diseñados en el incremento, según la tabla de componentes de la wiki.<br>**Fuente:** Issues `bug` y historial de la wiki de diseño.<br>**Cuándo:** al cierre de cada hito de versión. | Razón (%) (menor es mejor) | ≤ 10 % | > 20 % | **Meta:** el 10 % coincide con el margen que el PMP tolera antes de actuar sobre el cronograma (SPI < 0,9, cláusula 6.3) y con la reserva de contingencia (10 % del costo base).<br>**Umbral:** el doble del margen. Como la implementación y las pruebas dependen del diseño y están en la ruta crítica, un rediseño de más de una quinta parte de los componentes no cabe en las reservas. Ambos valores son referencias propuestas por el equipo. |
 
## 5. Convenciones de registro
 
- Los valores se calculan al cierre de cada hito y se informan en la revisión de hito (PMP, cláusulas 8.7 y 8.8). Otro integrante distinto de Tomás Ospina revisa el cálculo.
- El registro de decisiones y la tabla de componentes y de trazabilidad se crean en la wiki de diseño de cada incremento, tal como lo describe 07e.
- Los Issues `bug` incluirían el campo «Origen del defecto» (requisitos, diseño o implementación). Es la convención de 07c, simulada con propósitos académicos.
- Como el sistema aún no está construido, en esta entrega no se calculan valores reales: el valor que dispara el ciclo PDCA es simulado (Paso 4).