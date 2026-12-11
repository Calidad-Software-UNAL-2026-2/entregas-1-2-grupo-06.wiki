# Entrega 2 · Paso 5a — Prácticas de mejora continua

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 5 se documenta en esta página.

---

Seleccione **como mínimo tres (3) prácticas** que el equipo aplicará en el proyecto, con **al menos una técnica y una de gestión**. Cada práctica se elige porque **impacta al menos un KPI del Paso 3**. Fuentes de referencia: lo visto en clase y las prácticas del CMMI (incluidas las de los ejercicios de *tailoring* de la Entrega 1).

| Práctica | Naturaleza (técnica o de gestión) | Descripción de cómo se aplicará en el proyecto | Proceso que refuerza (mapa de procesos) | KPI que impacta (y enlace a su página `E2-03b-KPI-<Proceso>` o la que corresponda) |
|---|---|---|---|---|
| **Pruebas automatizadas de regresión y validación de contratos (CI / Pair Testing)** *(Basada en CMMI VE SP 3.1 y PI SP 2.1)* | **Técnica** | Antes de fusionar cualquier *Pull Request* hacia la rama principal, el desarrollador ejecuta una batería automatizada de pruebas unitarias, de esquema (Pydantic) y de integración en GitHub Actions, complementada con sesiones breves de revisión cruzada por pares (*Pair Testing*) sobre los casos borde de cada módulo antes del cierre de la actividad (`ACT-XX`). | [Integración y pruebas del sistema](07c-Proceso-Integración-y-pruebas-del-sistema) | **`KPI-3. Eficacia de detección de defectos (DDE)`** y **`KPI-2. Cobertura de verificación del incremento`** — [E2-03b-KPI-Proceso Integración y pruebas del sistema](E2-03b-KPI-Proceso-Integración-y-pruebas-del-sistema) |
| | | | | |
| | | | | |

> **Recuerde:** el PDCA (Paso 4) es la mejora formal y se activa cuando un indicador se desvía. Estas prácticas son hábitos que mejoran el proceso en pasos pequeños y constantes, y hacen más efectivos los ciclos formales.
