# Paso 3 — Mapa de Procesos y Modelo de Ciclo de Vida

## 1. Qué se hace aquí y qué se hace en GitHub Actions

Esta página es el lugar donde se caracteriza el **mapa de procesos completo** del proyecto: procesos **estratégicos**, **de apoyo** y **clave/misionales**.

El workflow de GitHub Actions (`.github/workflows/mapa-procesos-*.yml`), que genera `docs/mapa-procesos.md`, **solo representa los procesos clave/misionales** — es decir, los procesos técnicos del ciclo de vida del software (p. ej. Requisitos, Diseño, Implementación, Testing). Los procesos estratégicos y de apoyo **no se representan ahí**: se caracterizan únicamente en esta página.

En resumen:

| Tipo de proceso | Dónde se caracteriza |
|---|---|
| Estratégico | Solo aquí |
| De apoyo | Solo aquí |
| Clave / misional | Aquí **y** en `docs/mapa-procesos.md` (vía el workflow de Actions) |

## 2. Selección y tailoring de procesos

De los procesos del ciclo de vida de la **ISO/IEC/IEEE 12207:2017**, seleccione los pertinentes al alcance del proyecto, clasificándolos en las tres categorías anteriores, y justifique brevemente por qué se incluye cada uno (*tailoring*). No es necesario citar textualmente ninguna cláusula en este paso — eso solo aplica al Paso 7.

## 3. Molde de caracterización (copiar y pegar por cada proceso)

Use este bloque una vez por cada proceso seleccionado, sin importar su tipo:

```
### Proceso: <Nombre del proceso>

- **Tipo:** Estratégico / De apoyo / Clave
- **Justificación de la selección:** <por qué se incluye este proceso en el tailoring del proyecto>
- **Entradas:** <...>
- **Actividades:** <...>
- **Salidas:** <...>
- **Recursos:** <...>
```

### 3.1 Procesos estratégicos

### Proceso: Gestión y dirección del proyecto

* **Tipo:** Estratégico
* **Justificación de la selección:** Se incluye para establecer la orientación general del proyecto, coordinar el trabajo del equipo y garantizar que las actividades de desarrollo estén alineadas con los objetivos de FinAnalyze.
* **Entradas:** Objetivos del proyecto, alcance definido, necesidades de los interesados, disponibilidad del equipo y restricciones del proyecto.
* **Actividades:** Definir responsabilidades, establecer lineamientos de trabajo, coordinar al equipo, tomar decisiones generales y supervisar el cumplimiento de los objetivos.
* **Salidas:** Directrices del proyecto, responsabilidades asignadas, decisiones de dirección y seguimiento general del cumplimiento de los objetivos.
* **Recursos:** Integrantes del equipo, documentación del proyecto, GitHub Wiki y GitHub Projects.

### Proceso: Gestión de decisiones y cambios

* **Tipo:** Estratégico
* **Justificación de la selección:** Se incluye debido a que FinAnalyze puede requerir modificaciones durante su desarrollo, especialmente por ajustes en los requisitos financieros, funcionalidades, alcance o prioridades. Este proceso permite evaluar los cambios antes de incorporarlos.
* **Entradas:** Solicitudes de cambio, nuevos requerimientos, resultados de pruebas y problemas identificados durante el desarrollo.
* **Actividades:** Registrar las solicitudes, analizar su impacto en el alcance, tiempo y recursos, evaluar su viabilidad, aprobar o rechazar los cambios y comunicar las decisiones al equipo.
* **Salidas:** Solicitudes de cambio evaluadas, decisiones documentadas, requisitos actualizados y ajustes en la planificación.
* **Recursos:** Equipo del proyecto, GitHub Issues, GitHub Projects, documentación de requisitos y registros de decisiones.

---

## 3.2 Procesos de apoyo

### Proceso: Planificación, seguimiento y gestión de la configuración

* **Tipo:** De apoyo
* **Justificación de la selección:** Se incorpora para organizar las actividades del proyecto, distribuir el trabajo y controlar el avance frente al cronograma de seis meses, al mismo tiempo que controla las versiones de los elementos del sistema, evita pérdidas de información y mantiene la trazabilidad de los cambios realizados durante el desarrollo.
* **Entradas:** Alcance del proyecto, requisitos, actividades identificadas, disponibilidad de los integrantes, duración estimada de seis meses, código fuente, documentos, archivos de configuración y modificaciones realizadas por los integrantes del equipo.
* **Actividades:** Estimar el esfuerzo de las actividades, establecer prioridades, asignar responsables, definir fechas de entrega, revisar avances, identificar desviaciones, administrar el repositorio, organizar ramas de trabajo, registrar cambios mediante commits, gestionar versiones y mantener actualizados los elementos del proyecto.
* **Salidas:** Cronograma del proyecto, asignación de actividades, registro de avances, informes de seguimiento, ajustes a la planificación, repositorio actualizado, historial de cambios, versiones controladas y elementos de configuración organizados.
* **Recursos:** Equipo de desarrollo, Git, GitHub, GitHub Projects, GitHub Issues, GitHub Wiki, cronograma y documentación del proyecto.

### Proceso: Gestión de riesgos

* **Tipo:** De apoyo
* **Justificación de la selección:** Se incluye para identificar y tratar situaciones que puedan afectar el cumplimiento de los objetivos del proyecto, como retrasos, errores en los cálculos financieros, problemas de integración, pérdida de información o incumplimiento de requisitos de calidad.
* **Entradas:** Alcance del proyecto, cronograma, requisitos, recursos disponibles, restricciones técnicas y situaciones identificadas durante el desarrollo.
* **Actividades:** Identificar riesgos, analizar su probabilidad e impacto, priorizarlos, definir estrategias de tratamiento, asignar responsables y realizar seguimiento a su evolución.
* **Salidas:** Registro de riesgos, análisis de impacto, planes de mitigación y seguimiento de riesgos.
* **Recursos:** Equipo del proyecto, GitHub Projects, documentación de riesgos y herramientas de comunicación.

### Proceso: Gestión de infraestructura y herramientas

* **Tipo:** De apoyo
* **Justificación de la selección:** Se incorpora para disponer de los entornos y herramientas tecnológicas necesarias para desarrollar, ejecutar, probar e integrar los componentes de FinAnalyze.
* **Entradas:** Requisitos técnicos, arquitectura del sistema, necesidades de desarrollo, herramientas seleccionadas y recursos tecnológicos disponibles.
* **Actividades:** Preparar los entornos de desarrollo, configurar las herramientas, organizar las dependencias, administrar los recursos tecnológicos y verificar que los entornos permitan ejecutar y probar la solución.
* **Salidas:** Entornos de desarrollo configurados, herramientas disponibles, dependencias organizadas y documentación.
* **Recursos:** Equipos de desarrollo, Python, JavaScript, D3.js, SQL, Git, GitHub y herramientas de ejecución y pruebas.

### Proceso: Aseguramiento de la calidad

* **Tipo:** De apoyo
* **Justificación de la selección:** Se incluye para establecer y verificar criterios de calidad durante el desarrollo de FinAnalyze, teniendo en cuenta aspectos como rendimiento, seguridad, confiabilidad, usabilidad y cumplimiento de los requisitos.
* **Entradas:** Requisitos funcionales y no funcionales, criterios de aceptación, arquitectura, código fuente, resultados de pruebas y estándares de calidad definidos para el proyecto.
* **Actividades:** Definir criterios de calidad, revisar los productos de trabajo, verificar el cumplimiento de requisitos, identificar defectos, registrar no conformidades y hacer seguimiento a las acciones correctivas.
* **Salidas:** Registros de revisión, resultados de evaluación, defectos identificados, acciones correctivas y evidencias del cumplimiento de los criterios de calidad.
* **Recursos:** Equipo de desarrollo, requisitos, documentación técnica, herramientas de pruebas, GitHub Issues y criterios de calidad del proyecto.

---

## 3.3 Procesos clave / misionales

### Proceso: Análisis y definición de requisitos

* **Tipo:** Clave
* **Justificación de la selección:** Se incluye porque permite comprender las necesidades de la PYME y de los usuarios de FinAnalyze, transformándolas en requisitos que orientan el diseño y la implementación del sistema.
* **Entradas:** Modelo verbal del proyecto, necesidades del negocio, necesidades de los interesados, actores identificados y extensión del modelo verbal.
* **Actividades:** Identificar necesidades, analizar el problema financiero, especificar requisitos funcionales y no funcionales, revisar su consistencia, establecer prioridades y organizar los requisitos por módulos.
* **Salidas:** Requisitos funcionales y no funcionales documentados, módulos identificados, criterios de aceptación y requisitos priorizados.
* **Recursos:** Equipo de análisis y desarrollo, modelo verbal, BABOK v3 como referencia, GitHub Issues, GitHub Projects y GitHub Wiki.

### Proceso: Diseño de arquitectura y componentes

* **Tipo:** Clave
* **Justificación de la selección:** Se incorpora para establecer la estructura técnica de FinAnalyze y definir cómo se organizan sus componentes, cómo se almacena la información y cómo se comunican el backend y el frontend.
* **Entradas:** Requisitos funcionales y no funcionales, módulos del sistema, restricciones técnicas y tecnologías seleccionadas.
* **Actividades:** Definir la arquitectura general, diseñar la estructura de la base de datos, establecer la separación entre frontend y backend, especificar las interfaces de comunicación y definir la organización de los componentes.
* **Salidas:** Diseño de arquitectura, modelo de datos, especificación de interfaces de comunicación y diseño de componentes.
* **Recursos:** Equipo de desarrollo, documentación de requisitos, Python, JavaScript, D3.js, SQL y herramientas de modelado y documentación.

### Proceso: Implementación del backend

* **Tipo:** Clave
* **Justificación de la selección:** Se incluye para desarrollar la lógica principal de FinAnalyze, encargada del procesamiento de información financiera, los cálculos, las proyecciones y la prestación de servicios que serán usados por el frontend. Se prioriza su implementación antes del frontend para disponer de servicios funcionales y verificables.
* **Entradas:** Requisitos del sistema, diseño de arquitectura, modelo de datos, especificación de interfaces y tecnologías definidas.
* **Actividades:** Configurar el entorno del backend, implementar la lógica de negocio, desarrollar los servicios y API, conectar la aplicación con la base de datos, implementar las funcionalidades financieras y gestionar los mecanismos de autenticación y seguridad requeridos.
* **Salidas:** Código fuente del backend, servicios implementados, API disponibles, funcionalidades financieras desarrolladas y documentación técnica.
* **Recursos:** Equipo de desarrollo, Python, SQL, herramientas de desarrollo, Git, GitHub y entorno de ejecución.

### Proceso: Pruebas del backend

* **Tipo:** Clave
* **Justificación de la selección:** Se incorpora para verificar que la lógica financiera y los servicios desarrollados funcionen correctamente antes de utilizarlos como base para la construcción e integración del frontend.
* **Entradas:** Código fuente del backend, requisitos funcionales, criterios de aceptación, diseño de arquitectura y servicios implementados.
* **Actividades:** Diseñar y ejecutar pruebas, verificar cálculos financieros, validar respuestas de las API, comprobar el manejo de datos, identificar defectos y realizar correcciones.
* **Salidas:** Resultados de pruebas, defectos registrados, correcciones implementadas y servicios del backend verificados.
* **Recursos:** Equipo de desarrollo, herramientas de pruebas, entorno de ejecución, documentación de requisitos y GitHub Issues.

### Proceso: Implementación del frontend

* **Tipo:** Clave
* **Justificación de la selección:** Se incluye para desarrollar la interfaz mediante la cual los usuarios interactuarán con FinAnalyze, consultarán información financiera, visualizarán indicadores y utilizarán las funcionalidades disponibles en el sistema.
* **Entradas:** Requisitos de interfaz, diseño de arquitectura, especificación de las API y servicios del backend previamente implementados y verificados.
* **Actividades:** Construir las interfaces, desarrollar formularios, implementar dashboards, integrar gráficos y visualizaciones, consumir los servicios del backend y adaptar la presentación de la información a las necesidades de los usuarios.
* **Salidas:** Código fuente del frontend, interfaces implementadas, dashboards, componentes visuales y funcionalidades de interacción.
* **Recursos:** Equipo de desarrollo, JavaScript, D3.js, herramientas de desarrollo, documentación de API, Git y GitHub.

### Proceso: Integración y pruebas del sistema

* **Tipo:** Clave
* **Justificación de la selección:** Se incorpora para verificar que los componentes del backend y frontend funcionen correctamente en conjunto y que el sistema cumpla los requisitos establecidos.
* **Entradas:** Backend verificado, frontend implementado, interfaces de comunicación, requisitos funcionales y no funcionales y criterios de aceptación.
* **Actividades:** Integrar los componentes, configurar las conexiones, ejecutar pruebas de integración y del sistema, verificar los flujos de usuario, evaluar el cumplimiento de los requisitos y corregir los defectos identificados.
* **Salidas:** Sistema integrado, resultados de pruebas, defectos corregidos, registro de validaciones y versión candidata para entrega.
* **Recursos:** Equipo de desarrollo, entorno de pruebas, herramientas de integración, herramientas de pruebas, GitHub y documentación del sistema.

### Proceso: Despliegue y transición

* **Tipo:** Clave
* **Justificación de la selección:** Se incluye para preparar la entrega de FinAnalyze y dejar disponible una versión funcional del producto, junto con la documentación necesaria para su utilización y mantenimiento.
* **Entradas:** Sistema integrado y verificado, versión candidata, documentación técnica, configuración del entorno de ejecución y criterios de aceptación.
* **Actividades:** Preparar el entorno de despliegue, configurar la aplicación, entregar la versión aprobada, verificar su funcionamiento en el entorno de destino y entregar la documentación correspondiente.
* **Salidas:** Versión desplegada de FinAnalyze, documentación de instalación y utilización, registro de entrega y producto disponible para los usuarios.
* **Recursos:** Equipo de desarrollo, repositorio GitHub, entorno de despliegue, documentación técnica y herramientas de configuración.



## 4. Diagrama del mapa de procesos

<img width="1410" height="671" alt="Captura de pantalla 2026-11-07 163605" src="https://github.com/user-attachments/assets/3d9f9eac-5f1a-4557-8396-bbe3fc15ab09" />

Link: https://lucid.app/lucidchart/ad152b1a-a825-4d2c-b1b6-d7268b0bdc8e/edit?viewport_loc=-76%2C-610%2C2140%2C1122%2C0_0&invitationId=inv_7391cf69-4856-424d-a21d-98ce513a36bb
