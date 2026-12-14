# Paso 8.2 — Plan de Gestión del Proyecto (PMP)

# Plan de Gestión del Proyecto (PMP) — FinAnalyze
 
> Estructura de ISO/IEC/IEEE 16326:2009 (cláusula 5, Figura 1).
 
## Materia preliminar
 
**Portada**
 
| Campo | Valor |
|---|---|
| Proyecto | FinAnalyze: herramienta de análisis financiero para PYMES de comercio electrónico |
| Documento | Plan de Gestión del Proyecto (PMP) |
| Identificador | PMP-FinAnalyze-v2.0 |
| Fecha de emisión | 13/12/2026 |
| Organización emisora | Grupo 06, Calidad de Software, Universidad Nacional de Colombia |
 
**Página de firmas.** Revisan y aprueban el PMP los cuatro integrantes del equipo (Alejandro Pérez, Andrés Felipe Muñoz, Juan Mateo Mayorga y Tomás Ospina) y el docente o monitor, quien en el escenario de la licitación cumple el rol de la alta gerencia y del comité de selección. Firma por el equipo docente el profesor Albeiro Espinosa Bedoya o, en su ausencia, el monitor Edinson Andres Ariza Mendoza.
 
**Historial de cambios**
 
| Versión | Fecha | Secciones que cambiaron | Por qué |
|---|---|---|---|
| 1.0 | 13/11/2026 | Versión inicial: cláusulas 1 a 9, materia preliminar y final, y brechas declaradas | Entrega 1 |
| 2.0 | 13/12/2026 | Cláusulas 2 (referencias), 4.2 (plan de mejora del proceso), 5.1.4 (plan de capacitación), 6.3 (control del cronograma), 6.5 (aseguramiento de la calidad), 8.6, 8.7 (medición), 8.8 (revisiones y auditorías), 8.9 (verificación y validación) y brechas declaradas | Entrega 2: se incorporan el plan de calidad de producto y de calidad en uso, los KPI de los tres procesos críticos, el primer ciclo de mejora (PDCA) y las prácticas de mejora continua. Es una actualización no programada (cláusula 1.2). El contrato no cambia |
 
**Prefacio.** Este plan describe cómo el equipo gestionará el desarrollo de FinAnalyze durante seis meses, en un escenario académico en el que el equipo actúa como una consultora que responde a una licitación. Sigue la estructura de la ISO/IEC/IEEE 16326:2009 y se apoya en los procesos de ISO/IEC/IEEE 12207:2017 y en CMMI. Está dirigido al docente o monitor que evalúa la propuesta y a los integrantes del equipo, que deben poder defender cualquier sección.
 
**Índices.** La tabla de contenido y las listas de figuras y de tablas se generan al consolidar el documento.
 
---
 
## 1. Visión general del proyecto
 
### 1.1 Resumen del proyecto
 
**1.1.1 Propósito, alcance y objetivos.** FinAnalyze resuelve un problema concreto de las PYMES de comercio electrónico: su análisis financiero se apoya en métodos rudimentarios, con datos dispersos entre el ERP, el sistema contable y las plataformas de venta, lo que consume tiempo y produce proyecciones poco precisas. El objetivo general es desarrollar una herramienta que optimice ese análisis y apoye decisiones estratégicas informadas. Los objetivos de negocio son reducir en un 50 % o más el tiempo de análisis, mejorar en un 30 % o más la exactitud de las proyecciones, lograr una latencia menor a 5 minutos entre las fuentes y el panel de control, y anticipar crisis de flujo de caja con alertas preventivas.
 
El producto son siete módulos (administración y seguridad, integración de datos, panel de indicadores, reportes y recomendaciones, análisis predictivo, alertas tempranas de flujo de caja y un módulo transversal de calidad), con 40 requisitos funcionales y 23 no funcionales. Las alertas tempranas son una decisión del equipo que extiende el enunciado. El alcance excluye reemplazar el ERP o el sistema contable, registrar transacciones, ejecutar decisiones o movimientos de dinero, desarrollar aplicaciones móviles nativas y dar soporte posterior a la entrega final. La satisfacción se determinará con los criterios de aceptación de cada requisito y con los umbrales de calidad (cláusula 4.5). El enunciado oficial es el modelo verbal «Grupo06 – herramienta de análisis financiero FinAnalyze». FinAnalyze no se integra con otros proyectos: es autónomo y se conecta a los sistemas existentes de la empresa.
 
**1.1.2 Supuestos y restricciones.**
 
| Tipo | Descripción |
|---|---|
| Supuestos | La empresa cliente concede acceso a su ERP y sistema contable y aporta su historial financiero; sin historial suficiente no hay proyecciones. También aporta la línea base de su método actual para medir las metas de tiempo y precisión. Los interesados reales no están disponibles: el docente o monitor actúa como interesado hipotético. |
| Tiempo | Seis meses, con fase de investigación, desarrollo, pruebas y despliegue. El plan esperado dura 22,2 semanas de 26. |
| Presupuesto | Línea base de costo de $164.030.625 y presupuesto total de $172.232.156 (cláusula 5.2.4). |
| Recursos | Equipo fijo de cuatro integrantes, con una dedicación mínima de 34 horas semanales cada uno. |
| Tecnología | Python, JavaScript, D3.js y bases de datos SQL. |
| Software reutilizado | Bibliotecas y servicios de código abierto (Pydantic para la validación de datos, Celery y Redis para la cola de tareas y la caché, y D3.js para la visualización) y el servicio de correo electrónico (API de Gmail) para las alertas. |
| Interfaces | ERP, sistema contable, plataforma de comercio electrónico con pasarela de pagos y servicio de correo. |
| Legal | Los datos personales y financieros se tratan según la Ley 1581 de 2012 (Colombia). |
| Calidad | Tiempo de respuesta de máximo 2 s, 1000 usuarios simultáneos, disponibilidad del 99,9 %, SUS de al menos 80, funcionamiento sin fallos en al menos el 98 % de las sesiones y cambios implementados en menos de 24 h. |
| Nivel de integridad | Bajo: el sistema recomienda y alerta, pero no ejecuta movimientos de dinero ni decisiones, y un fallo no pone en riesgo la seguridad de personas. Por eso no se aplican las medidas de aseguramiento propias de niveles altos de integridad. Esta es una decisión del equipo. |
 
**1.1.3 Entregables.**
 
| Entregable | Contenido | Tipo | Fecha | Medio y lugar |
|---|---|---|---|---|
| HIT-0, fase de inicio | Línea base de requisitos validada y congelada (ACT-01), arquitectura global y modelo de datos base (ACT-02), infraestructura y herramientas preparadas (ACT-03) | Interno | 04/12/2026 | Repositorio y wiki del equipo |
| HIT-1, versión V1 | MOD-01 Administración y seguridad (RF-01 a RF-07) y MOD-02 Integración de datos (RF-08 a RF-15): 15 requisitos funcionales | Al adquirente | 21/01/2027 | Código en el repositorio y versión desplegada en el entorno de destino (cláusula 4.3) |
| HIT-2, versión V2 | MOD-03 Panel de indicadores (RF-16 a RF-23) y MOD-04 Reportes y recomendaciones (RF-24 a RF-28): 13 requisitos funcionales | Al adquirente | 05/03/2027 | Ídem |
| HIT-3, versión V3 | MOD-05 Análisis predictivo y simulación (RF-29 a RF-34): 6 requisitos funcionales | Al adquirente | 30/03/2027 | Ídem |
| HIT-4, versión V4 y entrega final | MOD-06 Alertas tempranas de flujo de caja (RF-35 a RF-40): 6 requisitos funcionales, más la verificación de los requisitos no funcionales transversales (MOD-00) y la documentación de la entrega final | Al adquirente | 19/04/2027 | Ídem, con la documentación técnica y de uso completa |
| Documentación técnica y de uso: arquitectura, modelo de datos, API, instalación y utilización | Se actualiza con cada versión | Al adquirente | Con cada versión | Wiki del repositorio |
| Resultados de pruebas y de verificación de los umbrales de calidad | Por incremento | Al adquirente | Con cada versión | Issues y wiki |
| Artefactos de planificación (alcance, riesgos, cronograma, presupuesto) y registros internos de cada fase | Continuo | Interno | Continuo | Wiki, Issues y Project |
 
Cada versión incluye también los requisitos no funcionales asignados a sus módulos, que se verifican en la integración y pruebas del incremento. No hay entrega física, empaquetado ni cantidades: todo se entrega por medios electrónicos.
 
**1.1.4 Resumen de cronograma y presupuesto.** El trabajo se organiza en una fase de inicio y cuatro incrementos, cada uno con su hito. El presupuesto resume así: costo base de $149.118.750 (3.313,75 horas a una tarifa de referencia de $45.000 por hora-persona), reserva de contingencia de $14.911.875 (10 %), línea base de costo de $164.030.625, reserva de gestión de $8.201.531 (5 %) y presupuesto total de $172.232.156. 
 
*Adaptación al contexto académico.* La norma pide detallar pagos y su calendario. En este proyecto no habrá pagos reales: es una simulación con fines académicos. El presupuesto se trata como el precio ofertado en la licitación y el calendario de pagos, ligado a los hitos de entrega, se formaliza como simulación en el contrato. El precio contractual es la línea base de costo, y la reserva de gestión queda fuera del precio.
 
### 1.2 Evolución del plan
El PMP se actualiza al cerrar cada hito (actualización programada) y cuando un cambio de alcance, un riesgo materializado o una desviación relevante lo exija (no programada). Cada versión queda registrada en el historial de cambios con fecha y descripción, y se difunde avisando al equipo y al docente de la nueva versión. El plan vive en la wiki del repositorio, que conserva el historial de ediciones y permite reconstruir qué cambió, quién y cuándo. La versión aprobada es la línea base del plan y los cambios posteriores siguen el procedimiento de control de cambios de la cláusula 8.4.
 
## 2. Referencias
 
| Documento | Organización | Uso |
|---|---|---|
| ISO/IEC/IEEE 16326:2009, Systems and software engineering, Life cycle processes, Project management | ISO, IEC e IEEE | Estructura de este plan |
| ISO/IEC/IEEE 12207:2017, Systems and software engineering, Software life cycle processes | ISO, IEC e IEEE | Procesos de ciclo de vida y su tailoring |
| *Una Introducción a CMMI* (Axentia, 2006) | Axentia | Objetivos y prácticas de CMMI |
| Modelo verbal «Grupo06 – herramienta de análisis financiero FinAnalyze» | Curso Calidad de Software | Enunciado oficial de requisitos |
| BABOK v3, *A Guide to the Business Analysis Body of Knowledge* | IIBA | Técnicas de especificación de requisitos |
| ISO/IEC/IEEE 15939, Systems and software engineering, Measurement process | ISO, IEC e IEEE | Base de la medición (cláusula 8.7) |
| Ley 1581 de 2012 (Colombia) | República de Colombia | Protección de datos personales |
| Cuota de proveedores de nube en Colombia (wmtips.com, 2026) y «Linux, cada vez más vigente en las empresas colombianas» (Enter.co, Red Hat) | Fuentes públicas | Criterio de referencia para la plataforma del entorno de pruebas |
| ISO/IEC 25010:2011, Systems and software engineering, SQuaRE, System and software quality models | ISO e IEC | Modelo de calidad del producto y de la calidad en uso (cláusula 6.5) |
| ISO/IEC 25023:2016, SQuaRE, Measurement of system and software product quality | ISO e IEC | Medidas de calidad del producto (cláusula 6.5) |
| ISO/IEC 25022:2016, SQuaRE, Measurement of quality in use | ISO e IEC | Medidas de calidad en uso (cláusula 6.5) |
| Basili, V., Caldiera, G. y Rombach, H. D. (1994), *The Goal Question Metric Approach* | Referencia académica | Definición de objetivos, preguntas y medidas de producto y de proceso |
| Jones, C. (2011), *Software Defect Removal Efficiency* | Referencia pública | Referente externo de la meta y del umbral de eficacia de detección de defectos (cláusula 8.7) |
 
*Desviación justificada.* La ISO/IEC/IEEE 16326:2009 se apoya en ISO/IEC 12207:2008 e ISO/IEC 15288:2008, mientras el proyecto usa la 12207:2017. La edición 2017 reorganiza los procesos: reúne en el proceso de aseguramiento de la calidad (6.3.8) lo que la edición 2008 repartía en los procesos de apoyo de aseguramiento de la calidad del software (7.2.3), auditoría (7.2.7) y resolución de problemas (7.2.8), y traslada la gestión de documentación (7.2.1) a la gestión de la información (6.3.6). El equipo mantiene la estructura de la 16326 y relaciona sus apartados con los procesos de la edición 2017, como se hizo en los pasos 4 a 7. Las demás adaptaciones (tailoring) de las normas están en cada apartado de este plan.
 
## 3. Definiciones
 
| Término | Definición |
|---|---|
| ACT | Actividad del cronograma, registrada como Issue (ACT-01 a ACT-44) |
| AFP / UFP | Puntos de función ajustados / sin ajustar (Análisis de Puntos de Función) |
| CPM / PERT | Método de la ruta crítica / técnica de estimación con tres valores (optimista, más probable y pesimista) |
| EDT | Estructura de desglose del trabajo (WBS) |
| FPA | Análisis de Puntos de Función |
| HIT | Hito del proyecto (HIT-0 a HIT-4) |
| MOD | Módulo del sistema (MOD-00 a MOD-06) |
| PMP | Plan de Gestión del Proyecto |
| RF / RNF | Requisito funcional / requisito no funcional |
| RSG | Riesgo del proyecto (RSG-01 a RSG-05) |
| CPI / SPI | Índices de desempeño del costo y del cronograma (valor ganado dividido entre el costo real, o entre el valor planificado) |
| Línea base | Versión aprobada de un artefacto, que solo se cambia con control de cambios |
| SLA | Acuerdo de nivel de servicio con un proveedor |
| Staging | Entorno de pruebas donde se integra el producto antes de desplegarlo |
| SUS | Escala de usabilidad del sistema (System Usability Scale) |
| VAF | Factor de ajuste del valor del FPA |
 
## 4. Contexto del proyecto
 
### 4.1 Modelo de proceso
El proyecto sigue un modelo de ciclo de vida iterativo e incremental. El incremento recorre siempre la misma secuencia: análisis y definición de requisitos, diseño de arquitectura y componentes, implementación y pruebas del backend, implementación del frontend, integración y pruebas del sistema, y despliegue y transición. Cada incremento selecciona un conjunto de funcionalidades, las desarrolla en ese orden y las verifica antes de sumarlas a la versión acumulada. Por eso se eligió este modelo: el sistema tiene componentes separables, el trabajo cabe en los seis meses con entregas parciales y los problemas se detectan en cada ciclo y no al final.
 
El flujo de información va de los requisitos a las decisiones de diseño y de ahí a la construcción y las pruebas. Los hitos coinciden con el cierre de la fase de inicio y con la entrega de cada versión (V1 a V4), y en cada uno se establece una línea base de requisitos, de diseño y de código, y se revisa el avance. La fase de inicio (HIT-0) valida y congela la línea base de requisitos, define la arquitectura global y el modelo de datos base, y prepara la infraestructura y las herramientas; el alcance, los riesgos, la estimación y el cronograma ya forman parte de la línea base del plan. La terminación se cubre en el plan de cierre (cláusula 6.7). Tres procesos clave se caracterizaron con ISO 12207 y CMMI: integración y pruebas del sistema, análisis y definición de requisitos, y diseño de arquitectura y componentes. Esa caracterización es el *tailoring* del proceso estándar para este proyecto.
 
### 4.2 Plan de mejora del proceso
Al cerrar cada incremento, el equipo se reúne para evaluar el proceso: compara lo estimado con lo real, revisa los defectos y los riesgos materializados, y decide qué cambia en el incremento siguiente. Los problemas recurrentes se analizan hasta su causa raíz y las mejoras se registran como acciones en Issues. Dado el tamaño del equipo y del proyecto, las mejoras se implementan dentro del propio proyecto, sin iniciativas organizacionales.

Además de esa revisión, el plan de mejora tiene dos mecanismos. El primero es formal: cuando un indicador de proceso (cláusula 8.7) cruza su umbral de alerta, el responsable del proceso abre un ciclo PDCA con el disparo, un diagrama de Ishikawa, los cinco porqués, una hipótesis de causa raíz, un plan de acción con responsables y plazos, la ejecución, la verificación contra la meta y, si la mejora funciona, su estandarización en los activos del proyecto. El primer ciclo se simuló sobre la eficacia de detección de defectos del proceso de integración y pruebas: llevó el valor de 70 % a 91,7 % y estandarizó el uso de un conjunto de datos de prueba adversos en la integración (página E2-04a-Ciclo-PDCA de la wiki).

El segundo mecanismo son tres prácticas continuas que mejoran el proceso en pasos pequeños: pruebas automatizadas de regresión y validación de contratos con revisión por pares (técnica, proceso de integración y pruebas), revisión cruzada con lista de control y compuerta de validación previa al diseño (de gestión, proceso de análisis y definición de requisitos) y revisión técnica de decisiones de arquitectura y de la trazabilidad de los requisitos no funcionales (técnica, proceso de diseño). Cada una impacta KPI definidos en la cláusula 8.7 (página E2-05a-Practicas-Mejora-Continua de la wiki).
 
### 4.3 Plan de infraestructura
La gestión se apoya en GitHub: la wiki como repositorio documental, los Issues para requisitos, riesgos y actividades, el Project para las vistas de seguimiento y GitHub Actions para generar el mapa de procesos. El desarrollo usa Python, JavaScript, D3.js y SQL. Se necesitan tres entornos:
 
| Entorno | Descripción |
|---|---|
| Desarrollo | Equipos personales de los integrantes, con Windows 11 de 64 bits |
| Pruebas (*staging*) | Servidor virtual con Linux en la nube de Amazon Web Services (AWS), donde se integran el backend, la base de datos y el frontend |
| Destino | Donde se despliega la versión aprobada; usa la misma plataforma que el staging, para que lo probado sea lo entregado |
 
*Decisión de referencia para propósitos académicos.* La plataforma del staging se escogió por ser la más usada en el mercado colombiano, según la información pública disponible: AWS concentra cerca del 59 % de los servicios en la nube detectados en sitios de Colombia, frente al 25 % de Google Cloud y el 8 % de Azure, y Linux es el sistema que dominan los servidores de nube y el que usan las grandes empresas del país (Red Hat reporta que 995 de las 1.000 mayores compañías colombianas usan código abierto). No encontramos una cifra específica de cuota de sistemas operativos de servidor para Colombia, así que la elección es un criterio de referencia y no un dato medido. En esta simulación no se contrata ni se factura infraestructura real: si el proyecto fuera real, el alojamiento se presupuestaría o lo aportaría la empresa cliente, con un cambio de presupuesto según la cláusula 6.4. Los demás servicios de terceros (ERP, sistema contable, correo) no se compran, porque el alcance los excluye.
 
### 4.4 Métodos, herramientas y técnicas
 
| Actividad | Método o herramienta |
|---|---|
| Especificar | Historias de usuario con criterios Dado/Cuando/Entonces, requisitos no funcionales con métrica y umbral, BABOK v3, Issues de GitHub |
| Estimar | Análisis de Puntos de Función, Planning Poker, PERT y ruta crítica |
| Diseñar | Modelado y documentación de arquitectura, modelo de datos, interfaces |
| Construir | Python (backend, validación de datos con Pydantic), JavaScript y D3.js (frontend), SQL |
| Probar e integrar | Pruebas automatizadas y manuales contra los criterios de aceptación, pruebas de carga e integración en staging |
| Documentar y entregar | Wiki de GitHub, versionado con Git |
| Modificar y mantener | Control de cambios mediante Issues y revisión de los cambios |
 
### 4.5 Plan de aceptación del producto
Cada requisito funcional se acepta cuando se cumplen los criterios de aceptación escritos en su Issue, y cada requisito no funcional cuando se alcanza el umbral medible definido. Los umbrales clave son: tiempo de respuesta de máximo 2 s, 1000 usuarios simultáneos, disponibilidad del 99,9 %, SUS de al menos 80, funcionamiento sin fallos en al menos el 98 % de las sesiones, alertas entregadas en máximo 5 minutos en el 95 % de los casos, y un porcentaje mínimo del 95 % de registros importados sin transformación manual. Los métodos son la prueba, la demostración, el análisis y la inspección. La verificación se hace en el proceso de integración y pruebas del sistema, y la aceptación de cada versión se registra al cierre de su hito con el docente o monitor, que actúa como el adquirente.
 
*Adaptación al contexto académico.* La norma pide un acuerdo formal de los criterios de aceptación firmado por ambas partes. Este plan define los criterios, y el acuerdo firmado se formaliza en el contrato del proyecto, que sigue a este plan.
 
### 4.6 Organización del proyecto
 
**4.6.1 Interfaces externas.**
 
| Entidad | Relación con el proyecto |
|---|---|
| Docente o monitor | Adquirente hipotético y alta gerencia: aclara dudas, revisa y acepta cada hito, y autoriza el uso de la reserva de gestión |
| Empresa cliente (PYME de comercio electrónico) | Usuaria final; aporta acceso a sus sistemas y su historial financiero |
| Proveedores de servicios | Servicio de correo electrónico para las alertas, ERP, sistema contable y plataforma de comercio electrónico con pasarela de pagos, que aportan la empresa o el proveedor |
 
No hay organización matriz ni subcontratistas.
 
**4.6.2 Interfaces internas.** El equipo es de cuatro integrantes sin subunidades; todos desarrollan y revisan. Para los procesos de apoyo (configuración, aseguramiento de la calidad, verificación y validación) no hay áreas separadas: los asume el mismo equipo, con revisión cruzada para que nadie revise su propio trabajo.
 
**4.6.3 Autoridades y responsabilidades.**
 
| Proceso o actividad | Responsable |
|---|---|
| Gestión de riesgos | Juan Mateo Mayorga |
| Estimación, cronograma y presupuesto | Tomás Ospina |
| Análisis y definición de requisitos | Andrés Felipe Muñoz |
| Diseño de arquitectura y componentes | Tomás Ospina |
| Integración y pruebas del sistema | Alejandro Pérez |
| Dirección y aprobación del proyecto (rol de gerente de proyecto, por supuesto académico, cláusula 8.1) | Docente o monitor |
| Aprobación del PMP y de cada hito | Equipo y docente o monitor |
 
Los responsables de cada riesgo (RSG-01 a RSG-05) se indican en la cláusula 8.3. Todos los integrantes participan en la estimación, la revisión cruzada y la sustentación.
 
## 5. Planificación del proyecto
 
### 5.1 Inicio del proyecto
 
**5.1.1 Plan de estimación.** El esfuerzo se estima con dos técnicas independientes sobre los mismos requisitos. El Análisis de Puntos de Función da 375 puntos sin ajustar, un VAF de 1,09 y 408,75 puntos ajustados, que a 10 horas por punto equivalen a 4.087,5 horas-persona. El Planning Poker da 254 puntos de historia (1 punto = 8 horas), es decir 2.032 horas base y 2.540 horas con una sobrecarga del 25 % por gestión, arquitectura, infraestructura, despliegue y calidad. Las dos técnicas difieren un 37,9 %; por eso no se adopta una sola, sino el rango entre ambas: optimista 2.540 h, más probable 3.313,75 h (promedio de ambas) y pesimista 4.087,5 h. El valor esperado por PERT es de 3.313,75 h (20,7 meses-persona), con una desviación estándar de unas 258 horas ((pesimista − optimista) / 6), que equivale a un intervalo de entre 3.055 y 3.572 horas con una confianza aproximada del 68 %. La base de la estimación es la línea base de requisitos, la productividad declarada y la tarifa de referencia. El costo y el cronograma se re-estiman al cerrar cada hito, comparando horas, fechas y costos reales contra la línea base, y cada vez que cambie el alcance.
 
**5.1.2 Plan de personal.** El proyecto necesita cuatro personas durante las 26 semanas, cada una con una dedicación mínima de 34 horas semanales: con 30 horas la misma estimación llegaría a cerca de 29,6 semanas y superaría el plazo. Todos son integrantes del equipo y no se contrata personal. La nivelación de recursos limita el trabajo a un máximo de cuatro personas en paralelo. Los perfiles que se requieren son análisis de requisitos, diseño de arquitectura, desarrollo de backend en Python y SQL, desarrollo de frontend con JavaScript y D3.js, y pruebas. *Supuesto con propósitos académicos:* se asume que los integrantes del equipo poseen todas las habilidades requeridas para estas funciones. En un proyecto real, esto debería verificarse con un inventario de habilidades por persona.
 
**5.1.3 Plan de adquisición de recursos.** Aparte del personal, el proyecto usa GitHub, los equipos personales del equipo y servicios gratuitos o de código abierto. Las licencias y servicios de terceros (ERP, sistema contable, correo) no se compran: los aporta la empresa o el proveedor correspondiente. El único recurso que requeriría gestión es el entorno de pruebas y de destino en la nube (cláusula 4.3), que se necesita desde la integración del primer incremento (HIT-1). Al ser una simulación, se asume disponible sin compra real.
 
**5.1.4 Plan de capacitación.** Hay dos públicos.
 
*Equipo del proyecto.* Con propósitos académicos se asume que los integrantes poseen todas las habilidades requeridas, por lo que no se programa capacitación formal. Si aparece una brecha en un incremento (por ejemplo, la cola de tareas y la caché de RSG-01, las interfaces precompiladas de RSG-05 o la validación de datos de RSG-04), se cubre con una sesión corta de transferencia entre integrantes antes del incremento que usa esa tecnología.
 
*Usuarios finales de la herramienta.* Los usuarios que vayan a utilizar FinAnalyze requieren capacitación, que se imparte al desplegar cada versión y se apoya en la documentación de uso:
 
| Perfil | Contenido de la capacitación | Método |
|---|---|---|
| Administrador | Acceso con segundo factor de autenticación, gestión de usuarios, roles y permisos, parámetros de la empresa y configuración de la sincronización con el ERP y el sistema contable | Sesión guiada con práctica |
| Analista financiero | Importación de archivos CSV o Excel, selección de periodos, normalización de datos, generación de proyecciones y simulación de escenarios, e interpretación de la precisión y de los intervalos de confianza | Taller con casos reales de la empresa |
| Director financiero | Lectura del flujo de caja, horizontes de proyección y definición de los umbrales de liquidez para las alertas | Sesión breve y manual |
| Usuario final y contador | Uso del panel de indicadores, filtros favoritos, reportes y recomendaciones, y exportación a PDF y Excel | Guía de usuario y video corto |
 
Cada capacitación termina con una prueba práctica sencilla. La meta es que el usuario complete sus tareas principales sin ayuda, coherente con la puntuación de usabilidad (SUS) de al menos 80. Los materiales forman parte de la documentación técnica y de uso entregable.

La capacitación no sustituye al RNF-05: las tareas básicas que este requisito define deben poder realizarse sin ella, y la capacitación cubre las funciones avanzadas de cada perfil.
 
### 5.2 Planes de trabajo del proyecto
 
**5.2.1 Actividades de trabajo.** La EDT descompone el proyecto en la fase de inicio y cuatro incrementos, con los paquetes de trabajo de cada proceso (requisitos, diseño, backend, pruebas del backend, frontend, integración y despliegue). Se descompone en 43 actividades con dependencias y una actividad de esfuerzo continuo (ACT-44), todas registradas como Issues. Cada actividad tiene estimación PERT, predecesoras, semanas de inicio y fin, y su relación con los requisitos y riesgos. Los criterios de aceptación de cada paquete son los de los requisitos que implementa.
 
**5.2.2 Asignación del cronograma.** El proyecto inicia el 16/11/2026 (semana 1) y termina el 19/04/2027 (semana 23). Las actividades se agrupan en cinco hitos: HIT-0 (fase de inicio, 04/12/2026) y HIT-1 a HIT-4 (versiones V1 a V4, 21/01/2027, 05/03/2027, 30/03/2027 y 19/04/2027). La duración esperada es de 22,2 semanas frente al límite de 26, con una reserva de 3,8 semanas (unos 19 días hábiles), muy por encima de la desviación estándar de la ruta crítica (2,8 días). La ruta crítica incluye 36 de las 43 actividades; solo tienen holgura la infraestructura (ACT-03) y las ramas paralelas de los módulos de administración (ACT-06 a ACT-08) y de reportes (ACT-20 a ACT-22). Casi todo el trabajo queda en serie por la nivelación de recursos, así que cualquier atraso en una actividad crítica mueve la fecha de entrega. La restricción externa es el acceso de la empresa a sus sistemas y su historial, que afecta las pruebas de integración y de proyecciones.
 
**5.2.3 Asignación de recursos.** Cada actividad lleva el número de personas asignadas, con un máximo de cuatro en paralelo. Además del personal, los recursos son GitHub, los entornos de desarrollo y pruebas, y las herramientas de modelado y documentación, que no tienen costo directo.
 
**5.2.4 Asignación del presupuesto.** El presupuesto se construye a partir de las horas-persona de cada actividad y la tarifa de referencia, y se acumula semana a semana en la curva S, que es la línea base de costo.
 
| Concepto | Valor |
|---|---|
| Costo base | $149.118.750 |
| Reserva de contingencia (10 % del costo base; cubre RSG-01 a RSG-05; parte de la línea base) | $14.911.875 |
| **Línea base de costo** | **$164.030.625** |
| Reserva de gestión (5 % de la línea base; cubre riesgos no identificados; no es parte de la línea base y solo la libera el docente o monitor) | $8.201.531 |
| **Presupuesto total** | **$172.232.156** |
 
El costo de personal es el único componente: no hay viajes ni compras de licencias.
 
**5.2.5 Plan de adquisiciones.** No se prevén adquisiciones. El alcance excluye bienes y servicios de terceros y el desarrollo se apoya en herramientas gratuitas o de código abierto, por lo que no hay contratos de compra, proveedores que seleccionar ni plazos de entrega. Si durante la ejecución aparece una necesidad (por ejemplo, un servicio de alojamiento de pago), se tratará como un cambio de alcance y presupuesto con el procedimiento de la cláusula 6.2.
 
 
 
## 6. Evaluación y control del proyecto
 
### 6.1 Plan de gestión de requisitos
Los requisitos viven como Issues: cada módulo es un Issue padre y cada requisito funcional o no funcional un sub-issue, con criterios de aceptación y, para los no funcionales, métrica y umbral. La línea base de requisitos se congela al iniciar el proyecto (ACT-01) y se refina al comienzo de cada incremento (ACT-04, 15, 26 y 34).
 
Un cambio a un requisito se pide mediante un Issue de cambio que indica qué cambia, por qué y quién lo solicita. Antes de decidirlo, el responsable del proceso de requisitos (Andrés Felipe Muñoz) hace un análisis de impacto sobre el alcance, la calidad, el cronograma, el presupuesto, los recursos y los riesgos, apoyado en la trazabilidad. La trazabilidad es bidireccional: necesidad de negocio o de interesado, requisito, módulo, diseño, pruebas. Decide el equipo por consenso; si el cambio modifica el alcance, un hito o el presupuesto, lo aprueba además el docente o monitor. Las técnicas de control son la trazabilidad, el análisis de impacto, las revisiones y el prototipado de interfaces. Un requisito cambiado se mide y se informa en la revisión del hito siguiente.
 
### 6.2 Plan de control de cambios del alcance
El alcance está definido en la declaración de alcance. Se detecta trabajo fuera de alcance cuando una actividad, un Issue o una petición no se puede rastrear hasta un requisito aprobado, una necesidad o un objetivo, o cuando cae en una exclusión (reemplazar el ERP, registrar transacciones, ejecutar movimientos de dinero, aplicaciones móviles nativas, soporte posterior a la entrega). Si se detecta, se frena y se registra como solicitud de cambio, que sigue el procedimiento de la cláusula 6.1. Si se acepta, se actualizan la declaración de alcance, la EDT, el cronograma, el presupuesto y los riesgos en una nueva versión de este plan. Si se rechaza, el Issue se cierra con su justificación.
 
### 6.3 Plan de control del cronograma
Cada actividad es un Issue con fechas planificadas en la vista «Roadmap» del Project, y su avance se actualiza al menos una vez por semana. Para medir el avance se usa el valor ganado: el valor planificado sale de la curva S, y el valor ganado es el presupuesto de las actividades completadas. El índice de desempeño del cronograma (SPI) se calcula cada semana y al cierre de cada hito. Como umbral de referencia, un SPI menor a 0,9, o cualquier atraso en una actividad de la ruta crítica, obliga a analizar la causa y a decidir una acción correctiva.
 
Las acciones correctivas son, en orden: reasignar tareas entre integrantes, aplazar al incremento siguiente los requisitos de menor prioridad del incremento en curso, y consumir parte de la reserva de cronograma de 3,8 semanas. Si no alcanzan, se replanifica con el docente. Al cierre de cada incremento se revisa el plan (ACT-14, 25, 33 y 41) y se reestiman los incrementos siguientes. Cada hito se evalúa con criterios objetivos: todas sus actividades cerradas, los requisitos del incremento con sus criterios de aceptación verificados, los umbrales de calidad medidos y, para las actividades de integración, la evidencia de las pruebas con datos adversos y de carga de la cláusula 8.9, revisada en la auditoría interna de la cláusula 8.8. Sin esa evidencia la actividad de integración no se da por cerrada.
 
### 6.4 Plan de control del presupuesto
El costo real se calcula con las horas efectivamente trabajadas por actividad, registradas semanalmente, multiplicadas por la tarifa de referencia de $45.000 por hora-persona. Se compara con la curva S y se informa cada semana y al cierre de cada hito, con el índice de desempeño del costo (CPI). Como umbral de referencia, un CPI menor a 0,9 obliga a analizar la desviación y a decidir una acción (reducir alcance, reestimar o usar reservas).
 
| Reserva | Cuándo se usa | Quién la autoriza |
|---|---|---|
| Contingencia ($14.911.875, parte de la línea base) | Cuando se materializa un riesgo registrado (RSG-01 a RSG-05) | Responsable del presupuesto (Tomás Ospina) con aviso al equipo |
| Gestión ($8.201.531, fuera de la línea base) | Riesgos no identificados o cambios aprobados de alcance | Solo el docente o monitor |
 
Como no hay pagos reales, el costo es simulado: se mide en horas y se valora con la tarifa de referencia.
 
### 6.5 Plan de aseguramiento de la calidad
La calidad del producto se define con los 23 requisitos no funcionales y sus umbrales, y se controla con la verificación y la validación del proceso de integración y pruebas del sistema, además de las revisiones por pares (cláusulas 8.6 a 8.9). La calidad del trabajo se controla con la revisión cruzada: ningún artefacto se aprueba sin que lo revise otro integrante distinto de su autor.

*Calidad del producto.* Se define con la ISO/IEC 25010:2011 y se mide con la ISO/IEC 25023:2016. El equipo seleccionó siete de las ocho características: adecuación funcional, eficiencia de desempeño, compatibilidad, usabilidad, fiabilidad, seguridad y mantenibilidad. Excluyó la portabilidad porque ni los requisitos ni los riesgos la sustentan: el riesgo de indisponibilidad de la nube (RSG-03) es de continuidad del servicio y se mide en fiabilidad. Para las siete características se definieron 17 medidas, registradas como Issues [CAR-01] a [CAR-07] y [MED-01] a [MED-17] y agrupadas en la vista «Plan de Medición» del Project. Cada medida lleva la etiqueta origen:rnf si proviene de un requisito no funcional u origen:implicita si proviene de una necesidad que el levantamiento no registró; estas últimas no modifican la línea base de requisitos.

*Calidad en uso.* Se define con la ISO/IEC 25010:2011 y se mide con la ISO/IEC 25022:2016 para cuatro escenarios de uso (analista financiero, director financiero, usuario final y administrador). Se evalúan la efectividad, la eficiencia, la satisfacción (con el cuestionario SUS y una medida de confianza en las alertas) y la ausencia de riesgo, con cinco medidas. La cobertura del contexto se excluye porque el contexto de uso está acotado por el alcance (navegador web de escritorio y pantallas desde 360 px). El detalle está en la página E2-02a-Calidad-En-Uso de la wiki.

*Calidad del proceso.* Los tres procesos críticos tienen tres indicadores cada uno, con fórmula, meta y umbral de alerta (cláusula 8.7). Cuando un indicador cruza su umbral se abre un ciclo de mejora (cláusula 4.2).
 
*Evaluación de proveedores.* Los servicios externos que usa el producto o el proyecto (la API de Gmail para las alertas, la nube de AWS del entorno de pruebas y los servicios de código abierto) se evalúan antes de depender de ellos con estos criterios: disponibilidad y acuerdo de nivel de servicio, compatibilidad técnica con el diseño, documentación, costo y cumplimiento de la protección de datos (Ley 1581 de 2012). Durante la ejecución se vigila su disponibilidad con verificaciones de salud (*health checks*), y un incumplimiento se registra como desviación de calidad en un Issue.
 
### 6.6 Planes de gestión de subcontratistas
No se subcontrata ningún trabajo: el equipo desarrolla el producto completo y los servicios de terceros se usan como proveedores estándar y no como subcontratistas que aporten productos de trabajo. Por eso no hay criterios de selección ni planes de subcontrato. Si en el futuro se subcontratara algo, se tendría que redactar un plan con los mismos controles de esta cláusula y un cambio de alcance y presupuesto.
 
### 6.7 Plan de cierre del proyecto
El cierre se ejecuta en las últimas semanas del cronograma, después de la entrega de la versión V4 (19/04/2027), con las actividades ACT-41 a ACT-43.
 
| Elemento | Plan |
|---|---|
| Reasignación del personal | El equipo es académico y se libera al terminar el curso: cada integrante conserva acceso al repositorio y a la documentación |
| Archivo de materiales | Se etiqueta la versión final en el repositorio, se conserva la wiki y se exportan los Issues, el Project y las hojas de cálculo del plan |
| Reunión de cierre | Sesión de todo el equipo para revisar lo aprendido: qué funcionó, qué no y qué se haría distinto |
| Informe final | Documento con las lecciones aprendidas y el análisis de objetivos: cumplimiento de las metas del proyecto (reducir en 50 % el tiempo de análisis, mejorar en 30 % la precisión, latencia menor a 5 minutos, alertas), de los umbrales de calidad, del cronograma y del presupuesto frente a la línea base |
 
## 7. Entrega del producto
El producto se entrega por incrementos, uno por cada hito de versión (V1 a V4). En cada uno, las actividades de despliegue y transición (ACT-13, 24, 32 y 40) preparan el entorno de destino y entregan la versión aprobada tras la integración y pruebas del incremento. Antes de entregar, la versión debe haber pasado las pruebas contra los criterios de aceptación y haber alcanzado los umbrales de calidad de sus módulos; el docente o monitor la acepta al cierre del hito.
 
La información fluye así: el equipo de desarrollo entrega la versión aprobada, el responsable de integración y pruebas (Alejandro Pérez) certifica su estado y los demás integrantes preparan la documentación para el docente. La entrega es electrónica: el código se etiqueta con la versión en el repositorio y se despliega en el entorno de destino; no hay empaquetado ni envío físico. La documentación para el cliente incluye el manual de operación (instalación y utilización), la guía de mantenimiento (arquitectura, modelo de datos y API) y los materiales de capacitación de la cláusula 5.1.4. La entrega final (V4) agrupa toda la documentación y el cierre del proyecto.
 
## 8. Planes de los procesos de apoyo
 
### 8.1 Supervisión del proyecto y entorno de trabajo
La norma supone un «gerente de proyecto» que da instrucciones, fija metas y resuelve conflictos. En este proyecto ese rol de dirección y aprobación lo ejerce el docente o monitor (Albeiro Espinosa Bedoya o Edinson Andres Ariza Mendoza), de cuya firma depende la aprobación del plan y de cada hito. *Supuesto con propósitos académicos:* su papel en la asignatura y la calificación de la actividad simulan la aprobación del proyecto por parte de la alta gerencia, y por eso se le asigna esta autoridad. La ejecución del día a día no la dirige el docente: la coordinan los líderes de cada proceso y el equipo. En el equipo cada proceso tiene un líder (cláusula 4.6.3). El equipo se reúne una vez por semana para revisar avance, bloqueos y riesgos, y reparte el trabajo de la semana con base en el Project. Las metas se fijan por actividad (fechas y criterios de aceptación) y por incremento. Las diferencias de opinión son bienvenidas y se resuelven con una decisión registrada (cláusula 8.2); si no hay acuerdo en una semana, se escala al docente o monitor. Los integrantes toman decisiones técnicas dentro de su proceso, y las que afectan alcance, hitos o presupuesto se tratan con el equipo y el docente.
 
### 8.2 Gestión de decisiones
 
| Categoría | Ejemplos | Quién decide | Cómo se registra |
|---|---|---|---|
| Técnicas | Arquitectura, tecnologías, reutilizar o construir | Líder del proceso con revisión del equipo | Wiki de diseño y Issues |
| De alcance y cambios | Aceptar o rechazar un cambio de requisito | Equipo; docente si afecta alcance, hitos o presupuesto | Issue de cambio |
| De riesgo | Estrategia de respuesta y uso de la contingencia | Responsable del riesgo con el equipo | Issue del riesgo |
| De hitos | Aprobar el paso al siguiente incremento | Equipo y docente o monitor | Cierre del hito |
| De costo | Uso de reservas | Ver cláusula 6.4 | Issue y wiki de presupuesto |
 
La estrategia: se identifica la circunstancia (una evaluación, un compromiso técnico, un problema, un riesgo que supera el umbral o un nuevo hito), se plantean alternativas con criterios definidos, se eligen según su efecto en los requisitos, el costo y el plazo, y se registra la decisión con su razón. Cada decisión tiene un resultado esperado con criterio medible, y el responsable verifica su efecto en la siguiente revisión semanal. Los registros se conservan para auditar y aprender.
 
### 8.3 Gestión de riesgos
El riesgo se gestiona de forma continua con la ISO/IEC/IEEE 12207:2017 (6.3.4) y CMMI RSKM. Los riesgos se clasifican en tres categorías (técnicos y de arquitectura, de negocio y dominio, y de gestión y proyecto), se evalúan por probabilidad e impacto para obtener su severidad y se tratan con una de cuatro estrategias: evitar, mitigar, transferir o aceptar. Cada riesgo es un Issue con causa, efecto, responsable y plan de acción, y se prioriza en la vista «Registro de Riesgos».
 
| Riesgo | Probabilidad / impacto | Estrategia | Responsable | Acción principal | Plan de contingencia de referencia |
|---|---|---|---|---|---|
| RSG-01 Latencia alta en la sincronización de datos con el ERP | Media / Alto | Mitigar | Juan Mateo Mayorga | Cola de tareas (Celery y Redis) y caché | Si la latencia supera 5 minutos, se reduce la frecuencia de sincronización y se habilita la importación manual de archivos |
| RSG-02 Desviación en el algoritmo predictivo del flujo de caja | Media / Alto | Mitigar | Juan Mateo Mayorga | Intervalos de confianza y reentrenamiento | Si la precisión no mejora en 30 %, se muestra la proyección con su nivel de confianza y se reentrena con más historial |
| RSG-03 Indisponibilidad de los servicios en la nube | Baja / Alto | Transferir | Alejandro Pérez | Acuerdo de nivel de servicio con disponibilidad contratada de al menos 99,9 % mensual y verificaciones de salud | Si hay caída, se redespliega en otra región o plataforma desde la versión etiquetada |
| RSG-04 Incompatibilidad con las estructuras de datos del cliente | Alta / Medio | Evitar | Andrés Felipe Muñoz | Capa de saneamiento y validación con Pydantic | Se marcan los registros que no se pueden normalizar para que el cliente los corrija en origen |
| RSG-05 Subestimación del esfuerzo del frontend | Media / Medio | Mitigar | Tomás Ospina | Interfaces precompiladas y prototipado rápido | Se reduce el alcance de personalización de la vista y se usa la reserva de contingencia |
 
El seguimiento se hace en la reunión semanal y al cierre de cada hito: se revisa el estado de cada riesgo, se reevalúan su probabilidad e impacto, y se ajusta la respuesta. Un riesgo nuevo se registra como Issue y se comunica al equipo y al docente. El plan de reserva de contingencia está dimensionado con estos cinco riesgos.
 
*Brecha declarada.* La norma sugiere considerar riesgos de relación con el adquirente, contractuales, de personal (disponibilidad y rotación) y de aceptación del producto. El registro actual no los trata como riesgos propios. Los riesgos contractuales y de aceptación se tratan en el contrato (cláusulas 4.2, 6.4 y 7): reparten entre las partes los efectos de RSG-01 a RSG-05 y definen cuándo se puede terminar el contrato. Siguen sin registrarse como riesgos propios los de personal (disponibilidad y rotación) ni los de relación con el adquirente..
 
### 8.4 Gestión de la configuración
Se controlan en GitHub: el código, las páginas de la wiki, los Issues, las hojas de cálculo y este plan. Se aplica un enfoque graduado: se controlan formalmente los artefactos esenciales para el costo, el cronograma, la funcionalidad y la calidad. Cada hito establece una línea base con una etiqueta de versión en el repositorio y una nota en la wiki, que avisa al equipo y al docente. Para cambiar un elemento bajo control se pide mediante un Issue y se integra con una solicitud de cambio (*pull request*) revisada por un integrante distinto del autor. El control formal de cambios está a cargo del equipo, que actúa como comité de control, con el docente para los cambios de línea base que afectan el alcance, los hitos o el presupuesto. El estado de cada elemento se lleva en el Project y en el historial de GitHub. Así, cada cambio, incluidos los de requisitos, deja registro de quién lo hizo, cuándo y por qué.
 
### 8.5 Gestión de la información
Se gestionan cinco tipos de información: técnica (requisitos, diseño y código), del proyecto (plan, cronograma, presupuesto y riesgos), organizacional, del acuerdo (contrato) y del usuario (datos financieros de la empresa). La información del proyecto se representa en la wiki, los Issues, el Project y hojas de cálculo; el código, en el repositorio. Cada tipo tiene un responsable (el líder del proceso correspondiente) y se registra, almacena y comparte en GitHub; al cierre se archiva (cláusula 6.7).
 
*Protección.* Los datos personales y financieros se tratan conforme a la Ley 1581 de 2012. En el desarrollo y las pruebas se usan datos sintéticos o anonimizados, no datos reales de una empresa, y el acceso al repositorio se limita a los integrantes. El propio producto protege la información del cliente con autenticación de dos factores, encriptación de datos sensibles y control de acceso por roles. Al terminar el proyecto, los datos de prueba se eliminan.
 
**8.5.1 Documentación.**
 
| Documento | Plantilla o norma | Responsable | Revisor | Fecha de línea base |
|---|---|---|---|---|
| Requisitos (Issues) | Plantillas de requisito funcional y no funcional, BABOK v3 | Andrés Felipe Muñoz | Otro integrante | Inicio de cada incremento |
| Arquitectura, modelo de datos e interfaces | Documentación de diseño de la wiki | Tomás Ospina | Otro integrante | Inicio de cada incremento |
| Plan de gestión del proyecto | ISO/IEC/IEEE 16326:2009 | Equipo | Docente o monitor | 13/11/2026 y cada hito |
| Pruebas y verificación | Resultados en Issues | Alejandro Pérez | Otro integrante | Cierre de cada hito |
| Documentación de usuario y de operación | Guía de usuario y manual de operación | Equipo | Docente o monitor | Con cada versión |
 
**8.5.2 Comunicación y publicidad.**
 
| Interesado | Información | Medio | Frecuencia |
|---|---|---|---|
| Equipo | Avance, bloqueos, riesgos y decisiones | Reunión semanal, Project e Issues | Semanal |
| Docente o monitor | Estado del plan, informe de cada hito, cambios de alcance y solicitudes de uso de reservas | Revisión de hito y wiki | En cada hito |
| Empresa cliente (hipotética) | Versión entregada, documentación y capacitación | Entrega del incremento | En cada versión |
 
Si un asunto no se resuelve en una semana, se escala al docente o monitor. La publicidad y el mercadeo del producto están fuera del alcance del proyecto.
 
### 8.6 Aseguramiento de la calidad
El aseguramiento garantiza que el proceso y el producto cumplan lo comprometido en los requisitos, este plan y las normas aplicadas. Se hace con análisis, inspecciones, revisiones por pares y verificaciones de la lista de control antes de cada hito. Se relaciona con los demás procesos así: la verificación y validación comprueban el producto (cláusula 8.9), las revisiones y auditorías evalúan los entregables (cláusula 8.8) y la gestión de configuración controla las líneas base (cláusula 8.4). Un incumplimiento se registra como un Issue y se sigue hasta cerrarlo.
Las medidas de calidad del producto y de calidad en uso (cláusula 6.5) y los indicadores de proceso (cláusula 8.7) son las referencias objetivas de esas comprobaciones.
 
### 8.7 Medición
 
| Necesidad de información | Medida | Fuente | Frecuencia |
|---|---|---|---|
| Avance del cronograma | SPI y actividades completadas | Project y curva S | Semanal |
| Desempeño del costo | CPI y horas reales | Registro de horas | Semanal |
| Calidad de requisitos | Porcentaje de requisitos aceptados | Issues | Por hito |
| Calidad del producto | Las 17 medidas de la ISO/IEC 25023 ([MED-01] a [MED-17]) y los defectos abiertos y cerrados | Issues y pruebas del incremento | Por hito |
| Calidad en uso | Las cinco medidas de la ISO/IEC 25022 (tareas completadas, tiempo de tarea, satisfacción SUS, confianza en las alertas y errores con consecuencias económicas) | Pruebas con usuarios y cuestionarios | Al cierre de cada versión |
| Proceso de integración y pruebas | Desviación de cronograma (meta ≤ 0 días hábiles; alerta > 1), cobertura de verificación (meta 100 %; alerta < 90 %) y eficacia de detección de defectos (meta ≥ 90 %; alerta < 85 %) | Issues de actividades, de requisitos y de defectos | Por hito |
| Proceso de análisis y definición de requisitos | Completitud verificable (meta 100 %; alerta < 90 %), requisitos validados antes del diseño (meta 100 %; alerta < 90 %) y estabilidad de la línea base (meta ≤ 5 %; alerta > 10 %) | Issues de requisitos y de cambio | Por hito |
| Proceso de diseño de arquitectura y componentes | Cobertura de RNF en decisiones de diseño (meta 100 %; alerta < 90 %), decisiones críticas evaluadas (meta 100 %; alerta < 100 %) y retrabajo de diseño (meta ≤ 10 %; alerta > 20 %) | Registro de decisiones y Issues de defecto | Por hito |
| Cumplimiento de umbrales | Tiempo de respuesta, disponibilidad, SUS, precisión, tiempo de análisis, latencia de alertas y porcentaje de importación automática. La latencia y la importación automática se miden con el conjunto de datos de prueba adversos y la prueba de carga de la cláusula 8.9, de forma automatizada en cada solicitud de integración, y se informan por hito | Pruebas y mediciones del incremento, ejecutadas en el pipeline de integración continua | Por hito |
| Estado de riesgos | Probabilidad, impacto y estado | Issues RSG | Por hito |

Un indicador que cruza su umbral de alerta dispara un ciclo de mejora (cláusula 4.2). Las metas y los umbrales de estabilidad de la línea base y de retrabajo de diseño son referencias propuestas por el equipo; los de eficacia de detección se apoyan en Jones (2011). Los valores de la Entrega 2 son simulados porque el sistema aún no está construido.
 
Cada medida se valida con otro integrante antes de informarse y se usa para decidir (cláusula 8.2). Los datos siguen la información de medición de la ISO/IEC 15939.
 
### 8.8 Revisiones y auditorías
 
| Actividad | Cuándo | Participantes |
|---|---|---|
| Revisión de avance interna | Semanal | Equipo |
| Revisión por pares | Antes de cada línea base y de cada solicitud de cambio | Autor y otro integrante |
| Revisión de hito | Al cierre de HIT-0 a HIT-4 | Equipo y docente o monitor |
| Auditoría interna de calidad | Antes de cada hito de versión, con lista de control que exige la evidencia de las pruebas con datos adversos y de carga (cláusula 8.9) | Un integrante que no lideró el proceso auditado |
| Revisión del cálculo de indicadores | Al cierre de cada hito, antes de informar los valores de la cláusula 8.7 | Un integrante distinto del líder del proceso |
 
Ningún organismo externo aprueba o regula un producto del proyecto.
 
### 8.9 Verificación y validación
La verificación comprueba que el producto cumple los requisitos y la validación que sirve para su uso. El alcance abarca el sistema completo por incrementos: pruebas del backend, integración y pruebas del sistema y revisión de los umbrales de calidad (proceso de integración y pruebas del sistema). Las técnicas de verificación son la trazabilidad, las revisiones por pares y de hito, y el prototipado; las de validación, la prueba, la demostración, el análisis y la inspección, incluyendo flujos de usuario simulados. Se usan pruebas automatizadas con los marcos de prueba de Python y JavaScript. En cuanto a la independencia, quien desarrolla un componente no es quien lo verifica: los integrantes se revisan entre sí, y el docente o monitor valida cada versión al cierre de su hito.

Las pruebas de integración incluyen un conjunto de datos adversos (campos nulos, formatos de fecha y de moneda mezclados y lotes de 10.000 transacciones) y una prueba de carga de 1000 usuarios con respuesta de 2 segundos o menos (RNF-01 y RNF-02); su resultado es condición para generar la versión candidata de cada incremento.
 
## 9. Planes adicionales
La norma indica que los planes adicionales suelen documentarse en el plan de desarrollo de software (SDP) y en el plan de ingeniería de sistemas (SEMP). En este proyecto el SDP corresponde a la definición del ciclo de vida y a las páginas de caracterización de los procesos de requisitos, diseño e integración y pruebas. No hay SEMP, porque el producto es solo software, sin hardware que desarrollar.
 
| Plan | Aplica | Dónde está |
|---|---|---|
| Seguridad y privacidad | Sí | Requisitos no funcionales de seguridad (autenticación de dos factores, encriptación, nivel 3 de seguridad); protección de datos en la cláusula 8.5 |
| Instalación y despliegue | Sí | Cláusula 7 y actividades de despliegue |
| Capacitación de usuarios | Sí | Cláusula 5.1.4 |
| Integración | Sí | Proceso de integración y pruebas del sistema |
| Conversión de datos | Parcial | Importación y normalización de datos del cliente (módulo de integración de datos); no hay migración de sistemas heredados |
| Transición | Sí | Actividades de despliegue y transición de cada versión |
| Mantenimiento y soporte | No | El soporte posterior a la entrega final está fuera del alcance; durante el proyecto, los cambios se atienden en menos de 24 horas |
| Instalaciones o equipos especiales | No | No se requieren |
 
## Materia final
 
**Anexos.** El detalle de los artefactos que sustentan este plan está en la wiki y el repositorio del proyecto (alcance, requisitos, riesgos, estimación, presupuesto, cronograma y caracterización de procesos). Se citan solo como referencia: este plan los resume y es autosuficiente.
 
**Índice.** Se omite, por ser opcional en la norma.
 
## Brechas y limitaciones declaradas
 
| Tema | Brecha o limitación |
|---|---|
| Interesados reales | No hay cliente real: el docente o monitor actúa como adquirente, alta gerencia y autoridad de aprobación |
| Coordinación del proyecto | El rol de gerente de proyecto lo ejerce el docente o monitor como supuesto académico; el equipo no tiene un gerente propio (cláusula 8.1) |
| Pagos | El calendario de pagos, por hito y simulado, está en el contrato (cláusula 3.4) |
| Aceptación formal (4.5) | Los criterios de aceptación se formalizan en el contrato (cláusula 6) |
| Riesgos | El registro no cubre riesgos de personal ni de relación con el adquirente; los contractuales y de aceptación se tratan en el contrato (cláusulas 6.4 y 7) |
| Disponibilidad | El acuerdo de nivel de servicio exigido al proveedor (≥ 99,9 %) coincide con el requisito RNF-03. Esa cifra cubre la plataforma, no al sistema completo: la disponibilidad real depende también de los servicios propios, por lo que se verifica en las pruebas del HIT-4 (cláusula 6.5 |
| Control formal de cambios | El comité de control es el propio equipo, con el docente para cambios de línea base |
| Independencia de V&V y auditorías | Las hacen los mismos integrantes, con revisión cruzada, no una unidad independiente |
| Umbrales de control | Los umbrales de SPI y CPI y las frecuencias son valores de referencia propuestos por el equipo |
| Habilidades del equipo | Se asumen completas con propósitos académicos |
| Norma de referencia | La 16326:2009 se apoya en la 12207:2008 y la 15288:2008; el proyecto usa la 12207:2017 (cláusula 2) |
| Valores de calidad y mejora | Los valores de los indicadores y del ciclo de mejora de la Entrega 2 son simulados, porque el sistema aún no está construido. Las metas y umbrales de estabilidad de la línea base y de retrabajo de diseño son referencias propuestas por el equipo |
| Medidas por necesidad implícita | Cinco de las 17 medidas de calidad del producto (MED-02, 07, 08, 13 y 16, con etiqueta origen:implicita) nacen de necesidades que el levantamiento no registró; no modifican la línea base de requisitos |
| Issues de defecto y de cambio | Como el producto no se desarrollará, el proyecto no llega a registrar Issues de defecto ni de cambio de requisitos. Las etiquetas `bug` y `cambio`, el formulario de defecto y sus campos («Detectado en» y «Origen del defecto») se describen como la convención que se aplicaría durante el desarrollo, y los valores que dependen de ellos (cláusula 8.7 y ciclo de mejora) son simulados con propósitos académicos |
