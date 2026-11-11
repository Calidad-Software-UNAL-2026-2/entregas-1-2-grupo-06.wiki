# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Identifique qué procesos del ciclo de vida del proyecto (caracterizados en [[03a-Mapa-Procesos-Caracterizacion]]) están involucrados en la gestión de calidad, riesgos y ruta crítica. Complete las tres tablas siguientes.

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

|Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles requisitos) | Cómo se involucra
-- | -- | --
Análisis y definición de requisitos | RNF-01 al RNF-23 | Identifica, documenta y establece los criterios de aceptación de los requisitos no funcionales, asegurando que las características de calidad sean medibles y trazables.
Diseño de arquitectura y componentes | RNF-01, RNF-02, RNF-03, RNF-07, RNF-08, RNF-09, RNF-10, RNF-11, RNF-12, RNF-13, RNF-17, RNF-18, RNF-19, RNF-21, RNF-22, RNF-23 | Define las decisiones arquitectónicas necesarias para cumplir el rendimiento, la disponibilidad, la escalabilidad, la seguridad, la interoperabilidad y la mantenibilidad del sistema.
Gestión de infraestructura y herramientas | RNF-02, RNF-03, RNF-07, RNF-09, RNF-10, RNF-12, RNF-21, RNF-23 | Proporciona y configura los recursos tecnológicos necesarios para soportar la concurrencia, disponibilidad, seguridad y recuperación de los servicios.
Implementación del backend | RNF-01, RNF-02, RNF-03, RNF-07, RNF-08, RNF-09, RNF-10, RNF-11, RNF-12, RNF-13, RNF-14, RNF-15, RNF-16, RNF-17, RNF-18, RNF-20, RNF-21, RNF-22, RNF-23 | Implementa la lógica de negocio, los cálculos financieros, las integraciones, los controles de seguridad y el procesamiento de alertas, atendiendo los criterios de rendimiento y fiabilidad.
Pruebas del backend | RNF-01, RNF-02, RNF-03, RNF-07, RNF-08, RNF-09, RNF-10, RNF-11, RNF-12, RNF-14, RNF-15, RNF-16, RNF-17, RNF-20, RNF-21, RNF-22, RNF-23 | Verifica mediante pruebas funcionales, de rendimiento, seguridad y exactitud que los servicios y cálculos del backend cumplan los umbrales establecidos.
Implementación del frontend | RNF-01, RNF-04, RNF-05, RNF-06, RNF-08, RNF-09, RNF-11, RNF-18, RNF-19 | Desarrolla las interfaces y mecanismos de interacción, considerando tiempos de respuesta, usabilidad, accesibilidad, compatibilidad con navegadores y controles de acceso.
Integración y pruebas del sistema | RNF-01 al RNF-23 | Comprueba el cumplimiento de los requisitos no funcionales en el sistema integrado, incluyendo rendimiento, disponibilidad, seguridad, interoperabilidad, accesibilidad y entrega de alertas.
Aseguramiento de la calidad | RNF-01 al RNF-23 | Revisa que los procesos y entregables cumplan los criterios de calidad definidos, verifica evidencias de cumplimiento y registra las desviaciones para su corrección.
Despliegue y transición | RNF-03, RNF-08, RNF-09, RNF-10, RNF-11, RNF-12, RNF-17, RNF-18, RNF-21, RNF-23 | Prepara y configura el entorno de producción, verifica las condiciones de operación y seguridad, y facilita la transición del sistema a su entorno de uso|


### 1.2 Procesos vs. riesgos

|Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra
-- | -- | --
Gestión de riesgos | RSG-01, RSG-02, RSG-03, RSG-04, RSG-05 | Identifica, analiza, prioriza y realiza seguimiento a los riesgos del proyecto. Coordina la aplicación de las estrategias de respuesta y verifica la efectividad de los planes de mitigación, transferencia y prevención.
Gestión y dirección del proyecto | RSG-02, RSG-03, RSG-05 | Supervisa los riesgos que pueden afectar los objetivos del proyecto, facilita la toma de decisiones y asigna los recursos necesarios para responder a desviaciones importantes.
Planificación, seguimiento y gestión de la configuración | RSG-02, RSG-05 | Realiza seguimiento al cronograma y al esfuerzo estimado, identifica desviaciones y permite ajustar la planificación ante dificultades en el desarrollo del algoritmo predictivo o de la vista web.
Diseño de arquitectura y componentes | RSG-01, RSG-02, RSG-03, RSG-04 | Define soluciones arquitectónicas para reducir la latencia de sincronización, mejorar la confiabilidad del algoritmo, soportar la continuidad del servicio y validar la estructura de los datos recibidos.
Gestión de infraestructura y herramientas | RSG-01, RSG-03 | Configura los recursos tecnológicos, mecanismos de monitoreo y servicios necesarios para reducir los problemas de rendimiento y detectar interrupciones en la infraestructura cloud.
Análisis y definición de requisitos | RSG-02, RSG-04 | Define las condiciones esperadas para los cálculos predictivos y establece los formatos, estructuras y reglas de validación de los datos que deben recibirse desde los sistemas contables.
Implementación del backend | RSG-01, RSG-02, RSG-04 | Implementa mecanismos de procesamiento asíncrono y almacenamiento en caché, desarrolla la lógica predictiva y establece validaciones de los datos para evitar errores en los cálculos financieros.
Pruebas del backend | RSG-01, RSG-02, RSG-04 | Verifica el rendimiento de las consultas y servicios, evalúa la precisión de los resultados predictivos y comprueba el comportamiento del sistema ante datos incompletos o inconsistentes.
Implementación del frontend | RSG-05 | Aplica prototipado temprano y utiliza componentes gráficos adecuados para reducir la incertidumbre sobre el esfuerzo requerido para desarrollar los tableros financieros y el módulo de alertas tempranas.
Integración y pruebas del sistema | RSG-01, RSG-02, RSG-03, RSG-04 | Comprueba el comportamiento conjunto de las integraciones contables, los cálculos predictivos y los servicios del sistema, identificando fallos de rendimiento, disponibilidad o procesamiento de datos.
Despliegue y transición | RSG-03 | Configura y verifica el entorno de producción, los mecanismos de monitoreo y las condiciones de disponibilidad del proveedor cloud para reducir el impacto de posibles interrupciones|


### 1.3 Procesos vs. ruta crítica del cronograma

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
| | | |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

A partir de las tres tablas anteriores, seleccione un mínimo de tres (3) procesos que podrían representar la causa raíz de un posible fallo de calidad, cronograma o riesgo.

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| | | |

> Por cada proceso de esta tabla, cree una página de caracterización a partir del molde [[07b-Molde-Caracterizacion-Proceso]] — cree una página nueva (Wiki → New Page) con el nombre `07c-Proceso-<Nombre>` (luego `07d-Proceso-<Nombre>`, y así sucesivamente) y copie en ella el contenido del molde y enlácela desde esta tabla y desde `_Sidebar.md`.
