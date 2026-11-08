# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

Redactar una breve introducción de cómo el equipo abordará la
estimación de esfuerzos, el cronograma y el presupuesto, mediante un
ejercicio de *tailoring* de los procesos correspondientes de la norma
de ciclo de vida (ISO/IEC/IEEE 12207:2017) y de los objetivos y
prácticas específicas y genéricas del CMMI asociados a dichos procesos.

## Cómo abordará el equipo la estimación, el cronograma y el presupuesto

La estimación, el cronograma y el presupuesto de FinAnalyze se construyen sobre la línea base ya aprobada: los 40 requisitos funcionales y 23 no funcionales de los siete módulos (Paso 2), el modelo de ciclo de vida iterativo e incremental (Paso 4, 04c) y la EDT con sus cuatro incrementos y la fase de inicio (04b). El orden de trabajo es el que exige la dependencia entre los tres productos: primero se estima el esfuerzo, con él se construye el cronograma y con el cronograma se calcula el presupuesto.

Estimación de esfuerzos. Se aplican dos técnicas independientes sobre el mismo conjunto de requisitos. El Análisis de Puntos de Función (FPA) mide el tamaño funcional del sistema contando sus funciones de datos y transaccionales, lo ajusta con las catorce características generales del sistema y lo convierte en horas-persona con una productividad declarada. El Planning Poker estima el esfuerzo relativo de cada requisito funcional con la escala de Fibonacci, mediante votación independiente de los cuatro integrantes y discusión hasta alcanzar consenso, y lo convierte en horas con un equivalente declarado por punto de historia. Los resultados se comparan por esfuerzo total y por proporción por módulo; la diferencia entre las dos técnicas se usa como rango (optimista, más probable y pesimista) y no se promedia a ciegas. Todos los parámetros de conversión son supuestos del equipo, están visibles en la hoja de cálculo y pueden recalibrarse al finalizar cada incremento.

Cronograma. Los paquetes de trabajo de la EDT se agrupan en hitos que coinciden con la fase de inicio y con la entrega de cada versión (V1 a V4). Cada hito es un Milestone del repositorio y cada actividad es un Issue [ACT-XX] con su estimación PERT (optimista, más probable y pesimista, en días), sus predecesoras y su posición en la ruta crítica. El análisis de ruta crítica se realiza sobre la red de actividades, el resultado se organiza en semanas y el diagrama de Gantt se obtiene de la vista Roadmap del Project. Si el análisis de riesgos lo justifica, se agrega una reserva de cronograma.

Presupuesto. El costo base se calcula a partir de las horas-persona del cronograma y de las tarifas declaradas. Sobre ese costo se establece una reserva de contingencia, dimensionada con el Registro de Riesgos del Paso 5, y una reserva de gestión para lo no identificado. La integración del costo por semana, acumulado en el tiempo, da la curva S que sirve de línea base para el seguimiento.

Como el modelo es incremental, las estimaciones no se congelan: al cerrar cada incremento, el equipo compara el esfuerzo real con el estimado y reestima los incrementos siguientes. El proceso de estimación se ejecuta con GitHub como sistema habilitante, de modo que cada decisión queda en el historial de la wiki, los issues y el Project.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quien lideró el Paso 5, de modo que — junto con los tres
> (3) procesos mínimos del Paso 7 — cada uno de los cinco integrantes
> del equipo realice un ejercicio completo e independiente de
> *tailoring* de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

_(redactar aquí)_

---

## Estimación de esfuerzos (FPA + Planning Poker)

_Desarrollar en una hoja de cálculo externa (Excel/Sheets) y adjuntarla
arrastrándola a este editor. Debajo, agregar la tabla-resumen con los
resultados finales de ambas técnicas._

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | | |
| Planning Poker | | |

<!-- Arrastra aquí el archivo de Excel con el detalle completo -->

---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].
