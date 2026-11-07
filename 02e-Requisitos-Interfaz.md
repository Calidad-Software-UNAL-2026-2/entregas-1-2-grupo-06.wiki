# Paso 2.5 — Requisitos de Interfaz

_Interacciones con otros sistemas o servicios mencionados o inferidos
(APIs, pasarelas de pago, servicios de notificación, etc.)._

| Sistema/Servicio externo | Tipo de interacción | Justificación/Origen |
|---|---|---|
| Sistema ERP | Integración y consumo de datos mediante sincronización programada. | Se requiere para que el sistema extraiga automáticamente la información operativa de la empresa y así, pueda llevar a cabo su operación. Necesaria para requisitos RF-08 y RF-12. |
| Sistema Contable Externo | Mediante el sistema contable se podrá acceder al estado financiero de la empresa, permitiendo acceso a los datos para alimentar al dashboard y las simulaciones. | Se infiere, dado que "FinAnalyze" integra múltiples fuentes de información financiera. Además, es necesaria para el requisito funcional RF-09. |
| Plataforma de E-commerce y Pasarelas de Pagos | Se obtiene la información de las distintas transacciones monetarias que toman lugar. | Se infiere, dado que "FinAnalyze" integra múltiples fuentes de información financiera. Además, es necesaria para el requisito funcional RF-10. |
| Servicio de mensajería y/o correo electrónico | Envío de notificaciones por correo electrónico. | Requerido para la funcionalidad adicional, de enviar alertas tempranas por correo electrónico al director financiero (Se selecciona la API Gmail como servicio para el envío de estos correos). |