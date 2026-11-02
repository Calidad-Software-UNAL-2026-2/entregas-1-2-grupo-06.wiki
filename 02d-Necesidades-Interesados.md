# Paso 2.3 — Necesidades de los Interesados

_Derivadas de los actores y las necesidades de negocio: qué necesita
cada actor para que se cumpla la necesidad de negocio._

| ID | Interesado | Necesidad | Relacionada con (necesidad de negocio) |
|---|---|---|---|
| NI-1 | Administrador | Configurar y programar la sincronización automática con el ERP (Enterprise Resource Planning) y sistema contable para consolidar información sin intervención manual. | Relacionado con N-1, N-4 |
| NI-2 | Administrador | Gestionar usuarios, roles y parámetros de la empresa para controlar el acceso y adaptar el sistema. | Relacionado con N-1 |
| NI-3 | Analista | Generar proyecciones, simular escenarios variando supuestos y comparar resultados históricos para elegir mejores alternativas de manera eficiente | Relacionado con N-2, N-3 |
| NI-4 | Analista | Normalizar fuentes de datos a un modelo común para calcular KPIs coherentes y generar informes detallados. | Relacionado con N-1 |
| NI-5 | Director financiero | Visualizar el estado del flujo de caja (histórico y actual) y seleccionar horizontes de proyección (corto, mediano y largo plazo). | Relacionado con N-1, N-3 |
| NI-6 | Director financiero | Definir umbrales mínimos de flujo de caja y recibir alertas automáticas por correo y en el sistema cuando se corra riesgo de liquidez. | Relacionado con N-5 |
| NI-7 | Usuario final | Acceder a gráficos interactivos y KPIs en tiempo real con capacidad de guardar filtros favoritos. | Relacionado con N-2, N-4 |
| NI-8 | Usuario final | Recibir reportes periódicos y recomendaciones basadas en datos directamente en el sistema. | Relacionado con N-1, N-2 |
| NI-9 | Contador | Exportar reportes generados por el sistema hacia formatos estándar (PDF, Excel) para utilizarlos en sus propios procesos. | Relacionado con N-2 |

> Los requisitos funcionales y no funcionales (desglose de estas
> necesidades) se gestionan como **Issues**: cada módulo es un issue padre
> (`tipo:modulo`) y sus requisitos son sub-issues (`tipo:funcional` /
> `tipo:no-funcional`). Se listan, agrupados por módulo, en la vista
> "Registro de Requisitos" del GitHub Project — no en esta página.
