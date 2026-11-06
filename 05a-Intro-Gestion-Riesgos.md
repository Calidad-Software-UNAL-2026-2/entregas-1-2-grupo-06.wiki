# Paso 5.1 — Introducción a la Gestión de Riesgos

## Enfoque Metodológico del Equipo
El proyecto **FinAnalyze** opera en un entorno crítico de comercio electrónico donde la toma de decisiones financieras depende del análisis de datos en tiempo real y proyecciones predictivas confiables. Para asegurar la estabilidad técnica, operativa y estratégica del sistema, el equipo adopta un marco formal de Gestión de Riesgos fundamentado en la adaptación (*tailoring*) de estándares internacionales de ingeniería de software.

La gestión de riesgos se abordará de manera iterativa y transparente mediante el repositorio de GitHub. Cada amenaza identificada se registrará como un *Issue* individual etiquetado con la marca `riesgo` y asignado a un responsable específico (*Assignee*). Las amenazas se priorizarán periódicamente en la vista *"Registro de Riesgos"* de GitHub Projects aplicando un análisis cualitativo basado en probabilidad e impacto.

---

## Desarrollo del Tailoring Normativo

### 1. Adaptación de la ISO/IEC/IEEE 12207:2017 (Procesos del Ciclo de Vida del Software)
Se selecciona el proceso **6.3.4 Risk Management Process** (Proceso de Gestión de Riesgos) perteneciente a los procesos de gestión técnica.

- **Cláusula 6.3.4.1 Propósito:** 
  > *"The purpose of the Risk Management Process is to identify, analyze, treat and monitor risks continually."*
  * **Justificación e Implementación:** Se adopta para estructurar un monitoreo continuo sobre el sistema FinAnalyze, previniendo fallos en la integración de ERPs, problemas de latencia o imprecisiones en los algoritmos predictivos antes de que afecten la liquidez de la PYME.

- **Cláusula 6.3.4.3.c Analizar riesgos (Analyze risks - Identificación y Evaluación):** 
  > *"Identify risks in the categories described in the risk management context [...] Estimate the likelihood of occurrence and consequences of each identified risk."*
  * **Justificación e Implementación:** Aplica a la detección temprana y evaluación cualitativa/cuantitativa de amenazas técnicas (como respuestas del servidor superiores a 2s o latencia en APIs) y de proyecto (como desviaciones en estimaciones o retrasos en el cronograma).

- **Cláusula 6.3.4.3.d Tratar riesgos (Treat risks):** 
  > *"Identify recommended alternatives for risk treatment [...] Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable."*
  * **Justificación e Implementación:** Sustenta la definición de las 4 estrategias de respuesta (evitar, mitigar, transferir o aceptar) que se documentan formalmente en cada *Issue* de riesgo del proyecto dentro de GitHub.

---

### 2. Adaptación del Modelo CMMI (Área de Proceso: Gestión del Riesgo - RSKM)
Para complementar el estándar ISO/IEC/IEEE 12207:2017, se adoptan los objetivos y prácticas específicas y genéricas del Área de Proceso **Gestión del Riesgo (RSKM - Risk Management)**, perteneciente al Nivel 3 de Madurez (Definido) de CMMI.

- **Objetivo Específico SG 1 Preparar la Gestión del Riesgo:** 
  > *"Se establece y mantiene una estrategia para identificar, analizar y mitigar riesgos."*
  * **Práctica Específica SP 1.1 (Determinar Fuentes y Categorías de Riesgo):** 
    * **Justificación e Implementación:** Clasificamos los riesgos de FinAnalyze en tres categorías operativas dentro del proyecto: **Técnicos/Arquitectura** (latencia en APIs de ERPs, problemas de disponibilidad 99%), **De Negocio/Dominio** (desviaciones en las proyecciones de flujo de caja para la PYME) y **De Gestión/Proyecto** (desviación en estimaciones de cronograma y esfuerzo).

- **Objetivo Específico SG 2 Identificar y Analizar Riesgos:** 
  > *"Los riesgos son identificados y analizados para determinar su importancia relativa."*
  * **Práctica Específica SP 2.1 (Identificar Riesgos):** 
    * **Justificación e Implementación:** Sustenta la creación estructurada de *Issues* `[RSG-XX]` en GitHub, documentando causa, efecto y asignando un responsable (*Assignee*).
  * **Práctica Específica SP 2.2 (Evaluar, Categorizar y Priorizar Riesgos):** 
    * **Justificación e Implementación:** Se implementa mediante el cálculo del nivel de severidad (Probabilidad $\times$ Impacto) para ordenar y priorizar la atención de las amenazas en el tablero *Registro de Riesgos* de GitHub Projects.

- **Objetivo Genérico GG 2 Institucionalizar un Proceso Administrado:** 
  > *"El proceso se institucionaliza como un proceso administrado."*
  * **Práctica Genérica GP 2.6 (Administrar la Configuración):** 
    * **Justificación e Implementación:** Garantiza que el Registro de Riesgos y sus planes de respuesta estén bajo control de versiones en GitHub, registrando cualquier cambio en la gestión de amenazas mediante el historial de *commits* e *issues*.