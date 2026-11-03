# Paso 1 — Extensión del Modelo Verbal

> Recuerda: mínimo 1 funcionalidad adicional + 1 requisito de calidad
> asociado, señalados explícitamente como decisión del equipo (no parte
> del enunciado original).

> **Aclaración explícita:** La funcionalidad, el requisito de calidad y la justificación presentados a continuación corresponden a una extensión diseñada e incorporada por decisión del equipo de desarrollo, y no formaban parte del enunciado original del proyecto FinAnalyze.


## Funcionalidad adicional propuesta por el equipo

El sistema incorporará un módulo de gestión de alertas tempranas para el flujo de caja, diseñado para evaluar de manera continua los saldos reales y las proyecciones financieras de la empresa. Esta herramienta permitirá a los directores financieros configurar umbrales y límites mínimos personalizados. Cuando las métricas financieras proyectadas o los saldos en tiempo real caigan por debajo de estos umbrales predeterminados, el sistema generará y enviara notificaciones preventivas automáticas a los roles directivos antes de que ocurra un problema de liquidez.

## Requisito de calidad asociado

Para garantizar un rendimiento y desempeño eficientes en el procesamiento de eventos, las alertas de flujo de caja deberán entregarse a los destinatarios en un tiempo máximo de 5 minutos en el 95 % de los casos, contados desde la actualización de las fuentes de datos contables o desde la ejecución de una nueva simulación financiera hasta que la alerta aparece en el sistema. Además, al menos el 99 % de las alertas generadas deberá entregarse correctamente.

## Justificación de la decisión

El enunciado identifica flujos de caja irregulares y dificultades de planificación como problemas centrales de la PYME de comercio electrónico. Este tipo de empresa enfrenta variaciones bruscas de ingresos y gastos (campañas, temporadas altas, pagos a proveedores). Aunque el sistema original permite visualizar KPIs y simular escenarios, no ofrece un mecanismo proactivo de aviso. Esta extensión transforma los datos del dashboard en acciones preventivas y apoya la meta de decisiones financieras oportunas. El equipo es consciente de que introduce riesgos propios, como falsas alarmas, fatiga de alertas y dependencia de un servicio de correo, que se tratarán en el registro de riesgos.
