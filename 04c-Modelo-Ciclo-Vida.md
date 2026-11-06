# Paso 4.4 — Modelo de Ciclo de Vida

_Definición formal del modelo de ciclo de vida del proyecto (p. ej.
cascada, paralelo, iterativo, incremental, etc.), a partir del mapa de
procesos generado en el Paso 3 (ver `docs/mapa-procesos.md`)._

## Modelo seleccionado

Para el desarrollo de FinAnalyze se selecciona un modelo de ciclo de vida iterativo e incremental.
El enfoque incremental permite construir el sistema progresivamente mediante entregas parciales, en las que cada incremento incorpora nuevas funcionalidades hasta completar el alcance definido para el proyecto. Por su parte, el enfoque iterativo permite revisar, probar y ajustar los componentes desarrollados a partir de los resultados obtenidos en cada ciclo.

## Orden y relación entre los procesos seleccionados

De acuerdo con el mapa de procesos generado en el Paso 3, los procesos clave se organizan en la siguiente secuencia:

**Análisis y definición de requisitos:** se identifican, analizan y priorizan las necesidades funcionales y no funcionales que serán atendidas en el incremento. Sus resultados establecen las funcionalidades y criterios de aceptación que orientan las siguientes actividades.

**Diseño de arquitectura y componentes:** a partir de los requisitos seleccionados, se define la estructura del sistema, el modelo de datos, la separación entre frontend y backend y las interfaces de comunicación necesarias.

**Implementación del backend:** se desarrolla la lógica de negocio, los servicios, las API y la conexión con la base de datos, de acuerdo con el diseño establecido.

**Pruebas del backend:** se verifica el funcionamiento de los servicios, las API y los cálculos financieros mediante pruebas que permiten identificar y corregir defectos antes de avanzar con su integración.

**Implementación del frontend:** una vez disponibles y verificados los servicios requeridos del backend, se construyen las interfaces, formularios, dashboards y componentes gráficos que permitirán la interacción de los usuarios con el sistema.

**Integración y pruebas del sistema:** se conectan los componentes del frontend y backend y se ejecutan pruebas de integración y de sistema para comprobar su funcionamiento conjunto y el cumplimiento de los requisitos establecidos.

**Despliegue y transición:** cuando el incremento ha sido integrado y verificado, se prepara el entorno de ejecución, y se entrega la versión aprobada, y la documentación correspondiente.

Esta secuencia se repite para los diferentes incrementos del proyecto. En cada ciclo se selecciona un conjunto de funcionalidades, se desarrolla siguiendo el orden establecido y se verifica antes de incorporarlo a la versión acumulada del sistema.


## Justificación

Consideramos que el modelo iterativo e incremental es adecuado para FinAnalyze debido a la naturaleza del sistema y a la posibilidad de desarrollar sus funcionalidades de manera progresiva. La herramienta contempla diferentes componentes, como la gestión de información financiera, los indicadores y dashboards, los análisis y proyecciones, la generación de informes y el módulo de alertas tempranas de flujo de caja. Desarrollar estas funcionalidades mediante incrementos permite organizar el trabajo, verificar cada componente y reducir el riesgo de detectar problemas únicamente al finalizar el proyecto. Además, el enfoque iterativo facilita realizar ajustes en los requisitos, diseños y funcionalidades a medida que se obtienen resultados de las pruebas y se revisa el comportamiento del sistema.
Este modelo permite distribuir el desarrollo dentro del tiempo estimado del proyecto, de aproximadamente seis meses, mediante entregas parciales que facilitan el seguimiento del avance y la validación progresiva del mismo.
