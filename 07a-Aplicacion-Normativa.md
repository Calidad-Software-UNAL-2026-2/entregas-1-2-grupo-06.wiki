# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Identifique qué procesos del ciclo de vida del proyecto (caracterizados en [[03a-Mapa-Procesos-Caracterizacion]]) están involucrados en la gestión de calidad, riesgos y ruta crítica. Complete las tres tablas siguientes.

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

|Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles requisitos) | Cómo se involucra
-- | -- | --
Análisis y definición de requisitos | RNF-01 al RNF-23 | Identifica, documenta y establece los criterios de aceptación de los requisitos no funcionales, asegurando que las características de calidad sean medibles y trazables
Diseño de arquitectura y componentes | RNF-01, RNF-02, RNF-03, RNF-07, RNF-08, RNF-09, RNF-10, RNF-11, RNF-12, RNF-13, RNF-17, RNF-18, RNF-19, RNF-21, RNF-22, RNF-23 | Define las decisiones arquitectónicas necesarias para cumplir el rendimiento, la disponibilidad, la escalabilidad, la seguridad, la interoperabilidad y la mantenibilidad del sistema
Gestión de infraestructura y herramientas | RNF-02, RNF-03, RNF-07, RNF-09, RNF-10, RNF-12, RNF-21, RNF-23 | Proporciona y configura los recursos tecnológicos necesarios para soportar la concurrencia, disponibilidad, seguridad y recuperación de los servicios
Implementación del backend | RNF-01, RNF-02, RNF-03, RNF-07, RNF-08, RNF-09, RNF-10, RNF-11, RNF-12, RNF-13, RNF-14, RNF-15, RNF-16, RNF-17, RNF-18, RNF-20, RNF-21, RNF-22, RNF-23 | Implementa la lógica de negocio, los cálculos financieros, las integraciones, los controles de seguridad y el procesamiento de alertas, atendiendo los criterios de rendimiento y fiabilidad
Pruebas del backend | RNF-01, RNF-02, RNF-03, RNF-07, RNF-08, RNF-09, RNF-10, RNF-11, RNF-12, RNF-14, RNF-15, RNF-16, RNF-17, RNF-20, RNF-21, RNF-22, RNF-23 | Verifica mediante pruebas funcionales, de rendimiento, seguridad y exactitud que los servicios y cálculos del backend cumplan los umbrales establecidos
Implementación del frontend | RNF-01, RNF-04, RNF-05, RNF-06, RNF-08, RNF-09, RNF-11, RNF-18, RNF-19 | Desarrolla las interfaces y mecanismos de interacción, considerando tiempos de respuesta, usabilidad, accesibilidad, compatibilidad con navegadores y controles de acceso
Integración y pruebas del sistema | RNF-01 al RNF-23 | Comprueba el cumplimiento de los requisitos no funcionales en el sistema integrado, incluyendo rendimiento, disponibilidad, seguridad, interoperabilidad, accesibilidad y entrega de alertas
Aseguramiento de la calidad | RNF-01 al RNF-23 | Revisa que los procesos y entregables cumplan los criterios de calidad definidos, verifica evidencias de cumplimiento y registra las desviaciones para su corrección
Despliegue y transición | RNF-03, RNF-08, RNF-09, RNF-10, RNF-11, RNF-12, RNF-17, RNF-18, RNF-21, RNF-23 | Prepara y configura el entorno de producción, verifica las condiciones de operación y seguridad, y facilita la transición del sistema a su entorno de uso|


### 1.2 Procesos vs. riesgos

|Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra
-- | -- | --
Gestión de riesgos | RSG-01, RSG-02, RSG-03, RSG-04, RSG-05 | Identifica, analiza, prioriza y realiza seguimiento a los riesgos del proyecto Coordina la aplicación de las estrategias de respuesta y verifica la efectividad de los planes de mitigación, transferencia y prevención
Gestión y dirección del proyecto | RSG-02, RSG-03, RSG-05 | Supervisa los riesgos que pueden afectar los objetivos del proyecto, facilita la toma de decisiones y asigna los recursos necesarios para responder a desviaciones importantes
Planificación, seguimiento y gestión de la configuración | RSG-02, RSG-05 | Realiza seguimiento al cronograma y al esfuerzo estimado, identifica desviaciones y permite ajustar la planificación ante dificultades en el desarrollo del algoritmo predictivo o de la vista web
Diseño de arquitectura y componentes | RSG-01, RSG-02, RSG-03, RSG-04 | Define soluciones arquitectónicas para reducir la latencia de sincronización, mejorar la confiabilidad del algoritmo, soportar la continuidad del servicio y validar la estructura de los datos recibidos
Gestión de infraestructura y herramientas | RSG-01, RSG-03 | Configura los recursos tecnológicos, mecanismos de monitoreo y servicios necesarios para reducir los problemas de rendimiento y detectar interrupciones en la infraestructura cloud
Análisis y definición de requisitos | RSG-02, RSG-04 | Define las condiciones esperadas para los cálculos predictivos y establece los formatos, estructuras y reglas de validación de los datos que deben recibirse desde los sistemas contables
Implementación del backend | RSG-01, RSG-02, RSG-04 | Implementa mecanismos de procesamiento asíncrono y almacenamiento en caché, desarrolla la lógica predictiva y establece validaciones de los datos para evitar errores en los cálculos financieros
Pruebas del backend | RSG-01, RSG-02, RSG-04 | Verifica el rendimiento de las consultas y servicios, evalúa la precisión de los resultados predictivos y comprueba el comportamiento del sistema ante datos incompletos o inconsistentes
Implementación del frontend | RSG-05 | Aplica prototipado temprano y utiliza componentes gráficos adecuados para reducir la incertidumbre sobre el esfuerzo requerido para desarrollar los tableros financieros y el módulo de alertas tempranas
Integración y pruebas del sistema | RSG-01, RSG-02, RSG-03, RSG-04 | Comprueba el comportamiento conjunto de las integraciones contables, los cálculos predictivos y los servicios del sistema, identificando fallos de rendimiento, disponibilidad o procesamiento de datos
Despliegue y transición | RSG-03 | Configura y verifica el entorno de producción, los mecanismos de monitoreo y las condiciones de disponibilidad del proveedor cloud para reducir el impacto de posibles interrupciones|


### 1.3 Procesos vs. ruta crítica del cronograma

|Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra
-- | -- | --
Gestión y dirección del proyecto | ACT-14, ACT-25, ACT-33, ACT-41, ACT-43 | Participa en las revisiones de cierre de cada incremento, la toma de decisiones sobre el avance del proyecto y el cierre definitivo. Los retrasos en estas actividades afectan directamente la fecha de entrega
Gestión de decisiones y cambios | ACT-14, ACT-25, ACT-33, ACT-41 | Evalúa los resultados de cada incremento y coordina los ajustes y la replanificación necesarios para continuar con el siguiente ciclo de desarrollo
Análisis y definición de requisitos | ACT-01, ACT-04, ACT-15, ACT-26, ACT-34 | Establece y refina la línea base de requisitos al inicio del proyecto y de cada incremento. Su finalización habilita las actividades posteriores de diseño e implementación
Diseño de arquitectura y componentes | ACT-02, ACT-05, ACT-16, ACT-27, ACT-35 | Define la arquitectura global y diseña los componentes de cada incremento. Es una actividad predecesora de las tareas de implementación que se encuentran en la ruta crítica
Implementación del backend | ACT-09, ACT-17, ACT-28, ACT-36 | Desarrolla los servicios y la lógica del backend de los módulos correspondientes. Su finalización permite continuar con las pruebas y actividades posteriores del incremento
Pruebas del backend | ACT-10, ACT-18, ACT-29, ACT-37 | Verifica el funcionamiento de los servicios del backend y habilita la continuación del desarrollo e integración de los módulos correspondientes
Implementación del frontend | ACT-11, ACT-19, ACT-30, ACT-38 | Desarrolla las interfaces de los módulos y constituye una dependencia para la integración y las pruebas del sistema de cada incremento
Integración y pruebas del sistema | ACT-12, ACT-23, ACT-31, ACT-39, ACT-42 | Integra los componentes de cada incremento y verifica el funcionamiento conjunto. La última actividad verifica los requisitos no funcionales transversales antes de la entrega final
Despliegue y transición | ACT-13, ACT-24, ACT-32, ACT-40 | Despliega las versiones de cada incremento y realiza su transición. Estas actividades habilitan las revisiones de cierre y la continuidad del proyecto
Aseguramiento de la calidad | ACT-42 | Verifica los requisitos no funcionales transversales y documenta las evidencias de cumplimiento necesarias para la entrega final|


## 2. Selección consolidada (mínimo 3, principio de Pareto)

A partir de las tres tablas anteriores, seleccione un mínimo de tres (3) procesos que podrían representar la causa raíz de un posible fallo de calidad, cronograma o riesgo.

|Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección
-- | -- | --
Integración y pruebas del sistema | Calidad, riesgos y ruta crítica | Se selecciona porque es el punto donde se integran los componentes del backend y frontend y se verifica el cumplimiento de los requisitos funcionales y no funcionales. Permite detectar fallos de interoperabilidad, rendimiento y disponibilidad antes del despliegue. Su deficiencia puede materializar riesgos como RSG-01, RSG-03 y RSG-04, además de afectar actividades críticas de los incrementos.
Aseguramiento de la calidad | Calidad y riesgos | Se selecciona porque establece los criterios de calidad y verifica su cumplimiento durante el desarrollo. Una falla en este proceso puede permitir que defectos, incumplimientos de requisitos no funcionales y desviaciones permanezcan sin detectar hasta etapas posteriores, aumentando el impacto de los riesgos del proyecto.
Implementación del backend | Calidad, riesgos y ruta crítica | Se selecciona porque concentra la implementación de la lógica financiera, los servicios, las integraciones y los mecanismos de procesamiento de alertas. Los errores en esta etapa pueden afectar directamente la precisión de los cálculos, los tiempos de respuesta, la interoperabilidad y la entrega de alertas, además de retrasar las actividades posteriores del cronograma.

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| [[Integración y pruebas del sistema](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-06/wiki/07a-Aplicacion-Normativa/07c-Proceso-Integraci%C3%B3n-y-pruebas-del-sistema)](07c-Proceso-Integración-y-pruebas-del-sistema) | Calidad, riesgos y ruta crítica | Se selecciona porque es el punto donde se integran los componentes del backend y frontend y se verifica el cumplimiento de los requisitos funcionales y no funcionales. Permite detectar fallos de interoperabilidad, rendimiento y disponibilidad antes del despliegue. Su deficiencia puede materializar riesgos como RSG-01, RSG-03 y RSG-04, además de afectar actividades críticas de los incrementos. |
| [[Aseguramiento de la calidad](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-06/wiki/07a-Aplicacion-Normativa/07d-Proceso-Aseguramiento-de-la-calidad)](07d-Proceso-Aseguramiento-de-la-calidad) | Calidad y riesgos | Se selecciona porque establece los criterios de calidad y verifica su cumplimiento durante el desarrollo. Una falla en este proceso puede permitir que defectos, incumplimientos de requisitos no funcionales y desviaciones permanezcan sin detectar hasta etapas posteriores, aumentando el impacto de los riesgos del proyecto. |
| [[Implementación del backend](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-06/wiki/07a-Aplicacion-Normativa/07e-Proceso-Implementacion-del-backend)](07e-Proceso-Implementacion-del-backend) | Calidad, riesgos y ruta crítica | Se selecciona porque concentra la implementación de la lógica financiera, los servicios, las integraciones y los mecanismos de procesamiento de alertas. Los errores en esta etapa pueden afectar directamente la precisión de los cálculos, los tiempos de respuesta, la interoperabilidad y la entrega de alertas, además de retrasar las actividades posteriores del cronograma. |

> Por cada proceso de esta tabla, cree una página de caracterización a partir del molde [[07b-Molde-Caracterizacion-Proceso]] — cree una página nueva (Wiki → New Page) con el nombre `07c-Proceso-<Nombre>` (luego `07d-Proceso-<Nombre>`, y así sucesivamente) y copie en ella el contenido del molde y enlácela desde esta tabla y desde `_Sidebar.md`.
