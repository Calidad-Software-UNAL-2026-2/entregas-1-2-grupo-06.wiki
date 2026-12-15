# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

>Revisión cruzada · Revisor: Andrés Muñoz · Fecha: 14/12/2026

>Alcance: KPI del proceso 06a.

>Verificado: Revisión cruzada: E2-06a Introducción a Estimación, Cronograma y Presupuesto — revisor Andrés Muñoz; sin hallazgos.

>Hallazgos: Ninguno.

>Resultado: Aprobado.

Redactar una breve introducción de cómo el equipo abordará la
estimación de esfuerzos, el cronograma y el presupuesto, mediante un
ejercicio de *tailoring* de los procesos correspondientes de la norma
de ciclo de vida (ISO/IEC/IEEE 12207:2017) y de los objetivos y
prácticas específicas y genéricas del CMMI asociados a dichos procesos.

## Cómo abordará el equipo la estimación, el cronograma y el presupuesto

La estimación, el cronograma y el presupuesto de FinAnalyze se construyen sobre la línea base ya aprobada: los 40 requisitos funcionales y 23 no funcionales de los siete módulos (Paso 2), el modelo de ciclo de vida iterativo e incremental (Paso 4, 04c) y la EDT con sus cuatro incrementos y la fase de inicio (04b). El orden de trabajo es el que exige la dependencia entre los tres productos: primero se estima el esfuerzo, con él se construye el cronograma y con el cronograma se calcula el presupuesto.

Estimación de esfuerzos. Se aplican dos técnicas independientes sobre el mismo conjunto de requisitos. El Análisis de Puntos de Función (FPA) mide el tamaño funcional del sistema contando sus funciones de datos y transaccionales, lo ajusta con las catorce características generales del sistema y lo convierte en horas-persona con una productividad declarada. El Planning Poker estima el esfuerzo relativo de cada requisito funcional con la escala de Fibonacci, mediante votación independiente de los cuatro integrantes y discusión hasta alcanzar consenso, y lo convierte en horas con un equivalente declarado por punto de historia. Los resultados se comparan por esfuerzo total y por proporción por módulo; la diferencia entre las dos técnicas se usa como rango (optimista, más probable y pesimista) y no se promedia a ciegas. Todos los parámetros de conversión son supuestos del equipo, están visibles en la hoja de cálculo y pueden recalibrarse al finalizar cada incremento.

Cronograma. Los paquetes de trabajo de la EDT se agrupan en hitos que coinciden con la fase de inicio y con la entrega de cada versión (V1 a V4). Cada hito es un Milestone del repositorio y cada actividad es un Issue [ACT-XX] con su estimación PERT (optimista, más probable y pesimista, en días), sus predecesoras y su posición en la ruta crítica. El análisis de ruta crítica se realiza sobre la red de actividades, el resultado se organiza en semanas y el diagrama de Gantt se obtiene de la vista Roadmap del Project. Si el análisis de riesgos lo justifica, se agrega una reserva de cronograma.

Presupuesto. El costo base se calcula a partir de las horas-persona del cronograma y de la tarifa declarada ($45.000 por hora-persona, detallada en 06b). Sobre ese costo se establece una reserva de contingencia, dimensionada con el Registro de Riesgos del Paso 5, y una reserva de gestión para lo no identificado. La integración del costo por semana, acumulado en el tiempo, da la curva S que sirve de línea base para el seguimiento.

Como el modelo es incremental, las estimaciones no se congelan: al cerrar cada incremento, el equipo compara el esfuerzo real con el estimado y reestima los incrementos siguientes. El proceso de estimación se ejecuta con GitHub como sistema habilitante, de modo que cada decisión queda en el historial de la wiki, los issues y el Project.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quien lideró el Paso 5, de modo que — junto con los tres
> (3) procesos mínimos del Paso 7 — cada uno de los cuatro integrantes
> del equipo realice un ejercicio completo e independiente de
> *tailoring* de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

**Fuentes utilizadas**

| Fuente | Páginas | Uso en este ejercicio |
| --- | --- | --- |
| ISO/IEC/IEEE 12207:2017(E) | Cláusulas 6.3.1 y 6.3.2, pp. 38 a 43 | Citas textuales; cuando la cláusula es larga se abrevia con `[...]` |
| *Una Introducción a CMMI* (Axentia), documento base del curso | pp. 12 y 17 | Objetivos y prácticas del área PP y del objetivo genérico GG 2. El documento solo trae el título de cada práctica, por lo que las justificaciones se apoyan en esos títulos y en el propósito del área |

---

**1. ISO/IEC/IEEE 12207:2017 — procesos de gestión técnica**

**1.1 Selección de procesos**

| Proceso | Decisión | Justificación |
| --- | --- | --- |
| **6.3.1 Proceso de Planificación del Proyecto**, actividad b) *Plan project and technical management* | **Se aplica** (proceso central) | En el Paso 4 se aplicó la actividad a) (definir el proyecto) y se pospuso la b). La b) cubre el cronograma, los costos y el presupuesto, los roles y la infraestructura |
| **6.3.2 Proceso de Evaluación y Control del Proyecto** | **Se aplica de forma parcial** | El cronograma y el presupuesto solo sirven si se pueden verificar y comparar con lo ejecutado. Se toman las tareas que evalúan si el plan es viable y las que comparan el avance real con la línea base al cierre de cada incremento |
| 6.3.4 Proceso de Gestión de Riesgos | No se vuelve a aplicar: es **entrada** | Ya tuvo su *tailoring* en [05a](05a-Intro-Gestion-Riesgos). Aquí se usa su Registro de Riesgos para dimensionar las reservas |
| 6.3.3 Gestión de Decisiones, 6.3.5 Gestión de la Configuración, 6.3.6 Gestión de la Información, 6.3.7 Medición y 6.3.8 Aseguramiento de la Calidad | No se aplican | No aportan directamente a estimar, programar ni presupuestar en esta entrega. El FPA se trata como técnica de estimación dentro de la planificación, no como un programa de medición |

**Limitación de la norma y cómo se atiende**

| Limitación | Cómo se atiende en el proyecto |
| --- | --- |
| Una nota de la p. 38 aclara que los procesos de gestión técnica de la norma no constituyen un sistema completo de gestión de proyectos | El equipo la complementa con las prácticas de CMMI y con técnicas de estimación y programación que la norma no prescribe: FPA, Planning Poker, PERT y ruta crítica (Ejercicios solicitados para el proyecto) |

**1.2 Cláusulas seleccionadas de 6.3.1 Proceso de Planificación del Proyecto**

| Cláusula | Cita textual (12207:2017, pp. 38 a 40) | Aplicación en FinAnalyze |
| --- | --- | --- |
| **6.3.1.1 Propósito** | *"[...] to produce and coordinate effective and workable plans."* | El cronograma y el presupuesto deben ser realizables y coherentes con el alcance, la EDT y el ciclo de vida iterativo incremental |
| **6.3.1.2 Resultados, a)** | *"Objectives and plans are defined."* | Los objetivos están en [04b](04b-Declaracion-Alcance); este paso entrega los planes de esfuerzo, tiempo y costo |
| **6.3.1.2 Resultados, b)** | *"Roles, responsibilities, accountabilities, and authorities are defined."* | Reparto del equipo por actividad, que sustenta la capacidad disponible |
| **6.3.1.3 b) 1** | *"Define and maintain a project schedule [...] work estimates."* | Cronograma con hitos y dependencias, calculado a partir de las estimaciones de FPA y Planning Poker (PERT, ruta crítica, semanas y *Roadmap*). La nota de la tarea prevé reservas de cronograma para riesgos, que el equipo evalúa incluir |
| **6.3.1.3 b) 2** | *"Define achievement criteria for the life cycle stage decision gates, delivery dates [...]"* | Los hitos del cronograma son el cierre de la fase de inicio y la entrega de cada versión (V1 a V4), con criterios de aceptación tomados de los requisitos no funcionales |
| **6.3.1.3 b) 3** | *"Define the costs and plan a budget."* | Costo base por horas-persona, reserva de contingencia (dimensionada con el Registro de Riesgos, como prevé la nota de la tarea) y curva S, en [06b](06b-Presupuesto-Curva-S) |
| **6.3.1.3 b) 4** | *"Define roles, responsibilities, accountabilities, and authorities."* | Capacidad y tarifa de cada integrante, necesarias para pasar de esfuerzo a duración y costo |
| **6.3.1.3 b) 5** (parcial) | *"Define the infrastructure and services required."* | Solo en cuanto afecta el costo: herramientas y entornos del proyecto |

**Tareas de 6.3.1 no seleccionadas**

| Tarea | Decisión | Justificación |
| --- | --- | --- |
| 6.3.1.3 b) 6 (adquisición de materiales y servicios externos) | No se aplica | `04b` excluye de este proyecto la adquisición de licencias y servicios de terceros |
| 6.3.1.3 b) 7 (generar y comunicar el plan) | No se aplica aquí | Corresponde al PMP en [08a](08a-PMP) |
| 6.3.1.3 c) Activar el proyecto | No se aplica | Igual que en el Paso 4: supone la aprobación formal y el arranque de la ejecución real |

**1.3 Cláusulas seleccionadas de 6.3.2 Proceso de Evaluación y Control del Proyecto**

| Cláusula | Cita textual (12207:2017, pp. 40 a 43) | Aplicación en FinAnalyze |
| --- | --- | --- |
| **6.3.2.1 Propósito** | *"[...] assess if the plans are aligned and feasible; [...] direct execution [...] within projected budgets [...]"* | El plan se verifica contra la capacidad real del equipo y se compara con lo ejecutado |
| **6.3.2.3 a) 1** | *"Define the project assessment and control strategy."* | Estrategia: revisión del avance al cierre de cada incremento |
| **6.3.2.3 b) 2** | *"Assess management and technical plans against objectives to determine adequacy and feasibility."* | Comprobación de que el esfuerzo estimado cabe en el tiempo y en la dedicación disponibles |
| **6.3.2.3 b) 3** | *"Assess project and technical status against appropriate plans [...] cost, schedule, and performance variances."* | Comparación de horas, fechas y costo reales contra la línea base (curva S) |
| **6.3.2.3 b) 6** | *"Assess progress using measured achievement and milestone completion."* | Avance medido por requisitos entregados y por hitos cumplidos |
| **6.3.2.3 c) 2** | *"Initiate necessary project replanning."* | Reestimación y ajuste del cronograma de los incrementos siguientes |
| **6.3.2.3 c) 4** | *"Authorize the project to proceed toward the next milestone or event, if justified."* | La entrega de un incremento autoriza el paso al siguiente |

---

**2. CMMI — objetivos y prácticas**

**2.1 Área de proceso Planificación del Proyecto (PP)**

| Elemento | Cita textual (Axentia, p. 17) | Decisión | Justificación |
| --- | --- | --- | --- |
| **Propósito del área PP** | *"[...] establecer y mantener el plan que será empleado para ejecutar y monitorear el proyecto."* | Aplica | Marco general de este paso |
| **SG 1 Establecer estimaciones** | *"Se realizan y mantienen estimaciones de las magnitudes del proyecto."* | Aplica | Sustenta las dos técnicas de estimación |
| SP 1.2 Estimar atributos de las tareas y de los productos del proyecto | *"Estimar atributos de las tareas y de los productos del proyecto"* | Aplica | En el Paso 4 se aplicó con profundidad acotada. Aquí se mide el tamaño funcional con FPA |
| SP 1.4 Estimar esfuerzo y costo del proyecto | *"Estimar esfuerzo y costo del proyecto"* | Aplica | Convierte tamaño en horas y en costo con parámetros declarados |
| SP 1.1 y SP 1.3 | — | No se aplican | Se cubrieron en el Paso 4 (alcance y ciclo de vida) |
| **SG 2 Desarrollar el plan de proyecto** | *"Se establece y mantiene un plan de proyecto que es empleado para administrar el proyecto."* | Aplica parcialmente | Solo las prácticas de cronograma, presupuesto y recursos |
| SP 2.1 Establecer el cronograma y el presupuesto del proyecto | *"Establecer el cronograma y el presupuesto del proyecto"* | Aplica | Núcleo de este paso: hitos, actividades, ruta crítica, reservas y línea base de costo |
| SP 2.4 Planificar recursos necesarios para el proyecto | *"Planificar recursos necesarios para el proyecto"* | Aplica | Capacidad y tarifas del equipo |
| SP 2.2 Identificar los riesgos del proyecto | — | No se aplica | Es el Paso 5; solo se usa su resultado para las reservas |
| SP 2.3, 2.5, 2.6 y 2.7 | — | No se aplican | Datos del proyecto, adquisición de conocimiento, interesados y plan consolidado (este último es el PMP) exceden este paso |
| **SG 3 Obtener el compromiso de los interesados acerca del plan de proyecto** | *"[...] formalmente establecidos y son mantenidos a lo largo del proyecto."* | Aplica parcialmente | Solo la práctica que ajusta el plan a los recursos disponibles |
| SP 3.2 Ajustar el plan de proyecto para reflejar recursos estimados vs. disponibles | *"Ajustar el plan de proyecto para reflejar recursos estimados vs. disponibles"* | Aplica | La estimación indica una dedicación mayor a la prevista; esta práctica obliga a conciliar esfuerzo y capacidad |
| SP 3.1 y SP 3.3 | — | No se aplican | Revisión de otros planes y compromisos formales exceden esta entrega |

**2.2 Objetivo genérico GG 2 Institucionalizar un proceso administrado**

| Práctica genérica | Cita textual (Axentia, p. 12) | Decisión | Cómo se cumple |
| --- | --- | --- | --- |
| GP 2.2 Planificar el proceso | *"Planificar el proceso"* | Aplica | Esta introducción define cómo se estima, se programa y se presupuesta, y en qué orden |
| GP 2.3 Proveer Recursos | *"Proveer Recursos"* | Aplica | GitHub (wiki, issues y Project), hojas de cálculo y tiempo del equipo |
| GP 2.4 Asignar responsabilidades | *"Asignar responsabilidades"* | Aplica | Un integrante lidera el ejercicio y los demás lo revisan; Planning Poker involucra a los cuatro |
| GP 2.6 Administrar la configuración | *"Administrar la configuración"* | Aplica | Estimaciones, cronograma y presupuesto quedan versionados en la wiki, los issues y el Project |
| GP 2.8 Monitorear y controlar los procesos | *"Monitorear y controlar los procesos"* | Aplica | Al cierre de cada incremento se compara lo estimado con lo real y se reestima |
| GP 2.10 Revisar el estado con la alta gerencia | *"Revisar el estado con la alta gerencia"* | Aplica | La estimación, el cronograma y el presupuesto se presentan al docente o monitor antes de darlos por línea base |
| GP 2.1, 2.5, 2.7 y 2.9 | — | No se aplican | Políticas organizacionales, entrenamiento, interesados y evaluación objetiva exceden el alcance |

---

**3. Correspondencia entre las dos normas**

| Producto de este paso | ISO/IEC/IEEE 12207:2017 | CMMI |
| --- | --- | --- |
| Estimación de esfuerzo (FPA y Planning Poker) | 6.3.1.3 b) 1 y b) 3 (estimaciones de trabajo y de tamaño que sustentan cronograma y costos) | SG 1; SP 1.2 y SP 1.4 |
| Cronograma, hitos y ruta crítica | 6.3.1.3 b) 1 y b) 2 | SP 2.1 |
| Presupuesto, reservas y curva S | 6.3.1.3 b) 3 | SP 1.4 y SP 2.1 |
| Roles, capacidad y tarifas | 6.3.1.3 b) 4 y b) 5 | SP 2.4 |
| Viabilidad del plan frente a la capacidad | 6.3.2.3 b) 2 | SP 3.2 |
| Seguimiento por incremento y reestimación | 6.3.2.3 b) 3, b) 6, c) 2 y c) 4 | GP 2.8 |

---


---

## Estimación de esfuerzos (FPA + Planning Poker)

_Desarrollar en una hoja de cálculo externa (Excel/Sheets) y adjuntarla
arrastrándola a este editor. Debajo, agregar la tabla-resumen con los
resultados finales de ambas técnicas._

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | 375 puntos de función sin ajustar; VAF 1,09; 408,75 puntos ajustados; 4.087,5 horas-persona (25,5 meses-persona) | 82 funciones: 15 ILF, 3 EIF, 29 EI, 21 EO y 14 EQ. Grado total de influencia de 44. Productividad supuesta de 10 horas por punto |
| Planning Poker | 254 puntos de historia; 2.032 horas base; 2.540 horas-persona con la sobrecarga (15,9 meses-persona) |Los 40 requisitos quedaron con consenso del equipo tras dos rondas de votación. Se asume 1 punto = 8 horas y una sobrecarga del 25 % por gestión, arquitectura, infraestructura, despliegue y calidad, que no están en las historias |
| Estimación consolidada | Optimista 2.540 h; más probable 3.313,75 h; pesimista 4.087,5 h; esperado (PERT) 3.313,75 h (20,7 meses-persona) | El más probable es el promedio de las dos técnicas. Planning Poker queda un 37,9 % por debajo de FPA, así que se adopta el rango entre ambas y no una sola técnica |


[FinAnalyze_Estimacion_FPA_PlanningPoker.xlsx](https://github.com/user-attachments/files/34602541/FinAnalyze_Estimacion_FPA_PlanningPoker.xlsx)

---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].
