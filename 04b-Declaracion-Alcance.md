# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

## 1. Objetivos del proyecto

| Objetivo | Descripción |
| -------- | ----------- |
| **OG. General** |  Desarrollar una herramienta de software, FinAnalyze, que optimice el análisis financiero de una PYME de comercio electrónico, promoviendo la toma de decisiones estratégicas informadas. _(Modelo verbal, §3)_           |
| **OE-1. Integración de datos** | Integrar múltiples fuentes de datos financieros, entre ellas el ERP y el sistema contable de la empresa, para analizarlas de forma conjunta. _(Modelo verbal, §3; módulo MOD-02)_ |
| **OE-2. Dashboard interactivo** | Desarrollar un dashboard interactivo que presente información clara y concisa, con KPIs en tiempo real, reportes automáticos y recomendaciones, con un tiempo de respuesta máximo de 2 segundos y una puntuación SUS mínima de 80. _(Modelo verbal, §3, §4 y §6; módulos MOD-03 y MOD-04)_ |
| **OE-3. Análisis predictivo** | Implementar algoritmos de análisis predictivo que generen proyecciones basadas en datos históricos y permitan simular escenarios, mejorando en un 30 % la precisión de las proyecciones. _(Modelo verbal, §3 y §4; módulo MOD-05; RNF-15)_ |
| **OE-4. Eficiencia del análisis** | Reducir en un 50 % el tiempo que la empresa dedica al análisis financiero. _(Modelo verbal, §3; RNF-16)_ |
| **OE-5. Alertas tempranas de flujo de caja** | Anticipar problemas de liquidez mediante alertas preventivas cuando los saldos reales o las proyecciones caigan por debajo de los umbrales definidos por el director financiero, entregadas en un máximo de 5 minutos en el 95 % de los casos y correctamente en al menos el 99 %. **Decisión del equipo** (extensión del modelo verbal, EXT-1 a EXT-3; módulo MOD-06). |
| **OE-6. Calidad del servicio** | Garantizar seguridad (autenticación de dos factores, encriptación de datos sensibles y nivel 3 de seguridad), disponibilidad del 99,9 %, funcionamiento sin fallos en al menos el 98 % de las sesiones, cambios implementados en menos de 24 horas y soporte de hasta 1000 usuarios simultáneos. _(Modelo verbal, §5 y §6; módulos MOD-00 y MOD-01)_ |
| **OE-7. Gestión del proyecto** | Ejecutar el proyecto en seis meses, cubriendo las fases de investigación, desarrollo, pruebas y despliegue. _(Modelo verbal, §3)_ |
## 2. Restricciones del proyecto

| Tipo | Restricción |
| ---- | ----------- |
| Tiempo | Duración estimada de seis meses, que incluye las fases de investigación, desarrollo, pruebas y despliegue (§3). |
| Tecnológica | Lenguajes de programación como Python y JavaScript, D3.js para la visualización de datos y bases de datos SQL para la gestión de la información (§3). |
| Gestión | Modelo de ciclo de vida iterativo incremental (definido en [04c](04c-Modelo-Ciclo-Vida)), con entregas por incremento dentro de los seis meses del proyecto. Equipo fijo de cuatro integrantes. La planeación y la documentación siguen ISO/IEC/IEEE 12207:2017, CMMI y la estructura del PMP de ISO/IEC/IEEE 16326:2009, y se gestionan en GitHub (wiki, issues y Project). |
| Calidad | Los umbrales del enunciado son compromisos del proyecto: tiempo de respuesta máximo de 2 s (§5, §6), hasta 1000 usuarios simultáneos y 99,9 % de disponibilidad (§5), SUS ≥ 80, funcionamiento sin fallos en al menos el 98 % de las sesiones y cambios implementados en menos de 24 h (§6), autenticación de dos factores, encriptación de datos sensibles y nivel 3 de seguridad (§6), y pautas de diseño inclusivo (§5). |
| Integración | El sistema se integra con los sistemas existentes de la empresa (ERP y contabilidad) y no los reemplaza (§3). Las interfaces concretas se detallan en [02e](02e-Requisitos-Interfaz). |
| Legal | Los datos personales y financieros se tratan conforme a la ley de protección de datos aplicable. Ley 1581 de 2012 (Colombia) |
| Dependencia del cliente | La empresa debe dar acceso a su ERP y sistema contable, y aportar su historial financiero: sin historial suficiente no se pueden generar proyecciones (§3). También debe aportar la línea base de su método actual para poder medir las metas de reducir en un 50 % el tiempo de análisis y mejorar en un 30 % la precisión (§3). Un retraso en estos accesos afecta las pruebas de integración y de proyecciones. |
| Dependencia de terceros | Las alertas de flujo de caja por correo electrónico dependen de un servicio externo de correo (extensión EXT-2). |

## 3. Qué entra en el alcance

- **Producto: 7 módulos, 40 requisitos funcionales y 23 no funcionales**, gestionados como issues en el repositorio:
  - MOD-01 Administración y seguridad (RF-01 a RF-07): acceso con segundo factor, usuarios, roles y permisos, sesiones y parámetros de la empresa.
  - MOD-02 Integración de datos (RF-08 a RF-15): conexión con el ERP, el sistema contable y otras fuentes (pasarela de pagos, plataforma de comercio electrónico), importación de archivos CSV o Excel, sincronización programada, normalización y conservación de datos históricos.
  - MOD-03 Dashboard y KPIs (RF-16 a RF-23): KPIs en tiempo real, flujo de caja, gráficos interactivos, comparación de periodos, indicadores propios y personalización.
  - MOD-04 Reportes y recomendaciones (RF-24 a RF-28): informes detallados, reportes automáticos, exportación a PDF y Excel, recomendaciones y notificaciones dentro de la plataforma.
  - MOD-05 Análisis predictivo y simulación (RF-29 a RF-34): proyecciones a partir de datos históricos, simulación de escenarios, evaluación de la precisión y horizontes de proyección.
  - MOD-06 Alertas tempranas de flujo de caja (RF-35 a RF-40): umbrales configurables, evaluación de saldos reales y proyecciones, y notificaciones dentro de la plataforma y por correo electrónico. **Decisión del equipo** (extensión del modelo verbal).
  - MOD-00 Transversal: los 14 requisitos de calidad que aplican a todo el sistema, y los demás RNF asignados a cada módulo.
- **Interfaces con sistemas externos** descritas en [02e](02e-Requisitos-Interfaz): ERP, sistema contable, plataforma de comercio electrónico y pasarela de pagos, y servicio de correo electrónico.
- **Ciclo de desarrollo completo** dentro de los seis meses: requisitos, diseño, implementación y pruebas del backend y del frontend, integración y pruebas del sistema, y despliegue de una versión funcional en el entorno de destino (§3).
- **Documentación técnica y de uso**: arquitectura, modelo de datos, API, instalación y utilización.
- **Verificación del cumplimiento de los umbrales de calidad** definidos en los RNF.

## 4. Qué NO entra en el alcance

- **Reemplazo o modificación del ERP, del sistema contable y de la plataforma de comercio electrónico.** FinAnalyze se integra con los sistemas existentes y no los sustituye (§3).
- **Registro de transacciones o contabilidad.** El sistema analiza y proyecta datos que provienen de otras fuentes; no es un sistema contable.
- **Corrección de datos en los sistemas de origen.** FinAnalyze marca los registros que no puede normalizar (RF-14), pero no los corrige en el ERP ni en la contabilidad.
- **Ejecución automática de decisiones o movimientos de dinero.** El sistema recomienda y alerta; las decisiones las toman los usuarios.
- **Aplicaciones móviles nativas.** El acceso es por navegador (RNF-19).
- **Otras funcionalidades evaluadas como extensión y no seleccionadas**, como multimoneda e impuestos por país o la explicación detallada de las proyecciones. Solo se incorporó la extensión de alertas de flujo de caja.
- **Adquisición de licencias o servicios de terceros** (ERP, sistema contable, servicio de correo electrónico): los aporta la empresa o el proveedor correspondiente.
- **Soporte y operación posteriores a la entrega final**, más allá de los seis meses del proyecto.

> Los criterios de aceptación y las exclusiones no se redactan como
> secciones separadas: quedan cubiertos implícitamente por los
> requisitos no funcionales y por lo declarado aquí como fuera de alcance.

## 5. EDT / WBS

_Herramienta libre (diagrams.net, PowerPoint, Excel, a mano, etc.).
Arrastra la imagen/captura directamente a este editor — GitHub la sube
y genera el enlace automáticamente._

<img width="1920" height="1080" alt="FinAnalyze" src="https://github.com/user-attachments/assets/dff7be7e-693d-471f-a5de-59d2cd6c3915" />

## 6. Índice de entregables del proyecto

A continuación se enumeran todos los artefactos que componen este proyecto, dónde viven y qué contienen, a modo de índice rápido de todo el repositorio.

| Artefacto                                         | Ubicación                                                                                          | Contenido, según la rúbrica                                                                                                                                                                                                                |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Extensión del modelo verbal                       | Wiki: `01-Extension-Modelo-Verbal`                                                                 | Funcionalidad adicional no contemplada explícitamente en el enunciado, junto con el requisito de calidad asociado, señaladas como decisión del equipo.                                                                                     |
| Tailoring de requisitos (referencia)              | Wiki: `02a-Tailoring-Normativo-Requisitos`                                                         | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI, articulado con BABOK v3, para el proceso de requisitos. Material de referencia, no es un entregable evaluable por sí mismo.                                                  |
| Actores                                           | Wiki: `02b-Actores`                                                                                | Actores y roles mencionados o inferibles del modelo verbal y de su extensión.                                                                                                                                                              |
| Necesidades del negocio                           | Wiki: `02c-Necesidades-Negocio`                                                                    | El porqué de alto nivel del proyecto: qué problema de negocio resuelve.                                                                                                                                                                    |
| Necesidades de los interesados                    | Wiki: `02d-Necesidades-Interesados`                                                                | Necesidades derivadas de los actores y de las necesidades de negocio: qué requiere cada actor para que la necesidad de negocio se satisfaga.                                                                                               |
| Requisitos de interfaz                            | Wiki: `02e-Requisitos-Interfaz`                                                                    | Interacciones con otros sistemas o servicios mencionados o inferidos (APIs, pasarelas de pago, notificaciones, etc.).                                                                                                                      |
| Requisitos funcionales/no funcionales             | Issues: módulos (`tipo:modulo`, issues padre) y requisitos (`tipo:funcional` / `tipo:no-funcional`, sub-issues) + Project, vista **Registro de Requisitos** | Requisitos de solución: funcionales, agrupados por módulo del sistema, y no funcionales.                                                                                                                                                   |
| Mapa de procesos (completo)                       | Wiki: `03a-Mapa-Procesos-Caracterizacion`                                                           | Selección justificada de los procesos del ciclo de vida (estratégicos, de apoyo y clave), con su desglose de Entradas, Actividades, Salidas y Recursos, y el diagrama del mapa de procesos resultante.                                     |
| Mapa de procesos (clave, generado)                | `docs/mapa-procesos.md`                                                                            | Representación interactiva, generada por el workflow de GitHub Actions, de las Entradas, Actividades, Salidas y Recursos de los procesos clave seleccionados.                                                                              |
| Tailoring de planificación (referencia)           | Wiki: `04a-Tailoring-Normativo-Planificacion-Proyecto`                                             | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI para el proceso de planificación del proyecto. Material de referencia, no es un entregable evaluable por sí mismo.                                                            |
| Alcance, EDT y entregables                        | Wiki: `04b-Declaracion-Alcance`                                                                    | Objetivos, restricciones, declaración de alcance (qué entra y qué no entra en el proyecto) y Estructura de Desglose del Trabajo (EDT/WBS), con su diagrama correspondiente.                                                                |
| Modelo de ciclo de vida                           | Wiki: `04c-Modelo-Ciclo-Vida`                                                                      | Definición formal y justificada del modelo de ciclo de vida del proyecto, a partir del mapa de procesos del Paso 3, con su representación gráfica.                                                                                         |
| Introducción a gestión de riesgos                 | Wiki: `05a-Intro-Gestion-Riesgos`                                                                   | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la gestión de riesgos, con cita textual de las cláusulas seleccionadas, e introducción de cómo el equipo la abordará.                                                                  |
| Registro de riesgos                               | Issues (label `riesgo`) + Project, vista **Registro de Riesgos**                                   | Riesgos identificados, documentados con causa, efecto, responsable, análisis cualitativo (probabilidad × impacto) y plan de acción, consolidados como línea base de riesgos del proyecto.                                                  |
| Introducción a estimación + FPA/Planning Poker    | Wiki: `06a-Intro-Estimacion`                                                                        | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la estimación, el cronograma y el presupuesto, con cita textual de las cláusulas seleccionadas; estimación de esfuerzos mediante Análisis de Puntos de Función (FPA) y Planning Poker. |
| Cronograma, PERT y ruta crítica                   | Issues (label `actividad`) + Project, vista **Roadmap**                                            | Cronograma por hitos y actividades, con estimación PERT (optimista, más probable, pesimista), análisis de ruta crítica y diagrama de Gantt.                                                                                                |
| Presupuesto y curva S                             | Wiki: `06b-Presupuesto-Curva-S`                                                                     | Presupuesto con reservas de contingencia y de gestión, integrado en una tabla o gráfico de curva S.                                                                                                                                        |
| Aplicación normativa (identificación y selección) | Wiki: `07a-Aplicacion-Normativa`                                                                   | Identificación de los procesos involucrados en la gestión de calidad, riesgos y ruta crítica, y selección justificada de un mínimo de tres procesos críticos, siguiendo el principio de Pareto.                                            |
| Caracterización de procesos (una por proceso)     | Wiki: `07b-Molde-Caracterizacion-Proceso` (molde, no se modifica) y una página por proceso (`07c-Proceso-<Nombre>`, `07d-Proceso-<Nombre>`, ...)                  | Caracterización de cada proceso seleccionado según ISO/IEC/IEEE 12207 y CMMI, con cita textual de cada cláusula, y narrativa de implementación que integra explícitamente todos los elementos seleccionados.                               |
| PMP                                               | Wiki: `08a-PMP`                                                                                    | Estructura del Plan de Gestión del Proyecto según la ISO 16326:2009, con la cobertura explícita de cada sección de la norma a partir de lo desarrollado en los Pasos 1 a 7.                                                                |
| Contrato                                          | Wiki: `08b-Contrato`                                                                               | Contrato del proyecto, según la forma y estructura explicada en clase.                                                                                                                                                                     |

> **Nota:** cualquier página de wiki nueva que se genere durante el proyecto (por ejemplo, al duplicar el molde de caracterización del Paso 7 para procesos adicionales) debe añadirse **tanto a este índice como a la barra de navegación** (`_Sidebar.md`). Un artefacto que no aparece en ninguno de los dos lugares se considera, a efectos prácticos, inexistente para quien lo califica.
