# Paso 1 — Extensión del Modelo Verbal

> Recuerda: mínimo 1 funcionalidad adicional + 1 requisito de calidad
> asociado, señalados explícitamente como decisión del equipo (no parte
> del enunciado original).

> **Aclaración explícita:** La funcionalidad, el requisito de calidad y la justificación presentados a continuación corresponden a una extensión diseñada e incorporada por decisión del equipo de desarrollo, y no formaban parte del enunciado original del proyecto FinAnalyze.


## Funcionalidad adicional propuesta por el equipo

El sistema incorporará un módulo de gestión de alertas tempranas para el flujo de caja, diseñado para evaluar de manera continua los saldos reales y las proyecciones financieras de la empresa. Esta herramienta permitirá a los directores financieros configurar umbrales y límites mínimos personalizados. Cuando las métricas financieras proyectadas o los saldos en tiempo real caigan por debajo de estos umbrales predeterminados, el sistema generará y enviara notificaciones preventivas automáticas a los roles directivos antes de que ocurra un problema de liquidez.

## Requisito de calidad asociado

Para garantizar un rendimiento y desempeño eficientes en el procesamiento de eventos, las alertas del flujo de caja deberan ser evaluadas, procesadas y entregadas a los usuarios finales en un tiempo estimado de 5 minutos ($\le 5\text{ min}$) posterior a la actualización de las fuentes de datos contables o a la ejecución de una nueva simulación financiera.

## Justificación de la decisión

En el enunciado del proyecto se especifica que la PYME de comercio electrónico enfrenta problemas significativos con flujos de caja irregulares y dificultades en la planificación a largo plazo. Aunque el sistema original contempla la visualización de KPIs y la simulación de escenarios, no incluye un mecanismo proactivo de notificación. Esta extensión fue seleccionada por el equipo para transformar los datos del dashboard en acciones preventivas, permitiendo a la administración anticiparse a crisis de liquidez.
