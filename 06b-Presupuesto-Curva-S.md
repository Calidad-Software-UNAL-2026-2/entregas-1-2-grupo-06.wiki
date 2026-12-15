# Paso 6.4 — Presupuesto y Curva S

>Revisión cruzada · Revisor: Andrés Muñoz · Fecha: 14/12/2026
>Alcance: Presupuesto y Curva S, proceso 06b.
>Verificado: Revisión cruzada: E2-06b Presupuesto Curva S — revisor Andrés Muñoz; sin hallazgos.
>Hallazgos: Ninguno.
>Resultado: Aprobado.

## Costo base

| Concepto | Valor | Observaciones |
|---|---|---|
| Esfuerzo estimado (PERT) | 3.313,75 horas-persona | Estimación consolidada de [[06a-Intro-Estimacion]] |
| Tarifa de referencia | $45.000 por hora-persona | Supuesto del equipo, igual para los cuatro integrantes. Es un valor de referencia para la simulación académica |
| **Costo base** | **$149.118.750** | 3.313,75 h × $45.000 |

## Reservas

| Concepto | Valor | Justificación |
|---|---|---|
| Reserva de contingencia | $14.911.875 | 10 % del costo base de $ 149.118.750 (decisión del equipo). Cubre los riesgos identificados en el Registro de Riesgos (RSG-01 a RSG-05). Forma parte de la línea base de costo |
| Reserva de gestión | $8.201.531 | 5 % de la línea base de costo de $ 164.030.625. Cubre riesgos no identificados. No forma parte de la línea base y solo se libera con autorización del docente o monitor, que en el escenario de la licitación cumple el rol de la alta gerencia |

## Curva S

_(tabla o gráfico acumulado de costo planeado vs. tiempo — puede
adjuntarse como imagen exportada de la hoja de cálculo)_

<img width="1776" height="860" alt="FinAnalyze" src="https://github.com/user-attachments/assets/05bec513-f56c-4874-868e-577b19bee104" />

---

[FinAnalyze_Presupuesto_CurvaS.xlsx](https://github.com/user-attachments/files/34602895/FinAnalyze_Presupuesto_CurvaS.xlsx)


## Resumen y conclusión del trabajo práctico en GitHub Projects

_Síntesis breve de lo desarrollado en el Project del equipo (cronograma,
hitos, PERT, ruta crítica) para quien revise sin tener que interpretar
todo directamente desde la herramienta._

**Resumen**

| Elemento | Dónde | Resultado |
|---|---|---|
Hitos | Milestones del repositorio | 5 hitos con descripción y fecha de vencimiento: HIT-0 (fase de inicio, 04/12/2026) y HIT-1 a HIT-4 (versiones V1 a V4, la última el 19/04/2027) |
Actividades | Issues [ACT-XX] con la etiqueta actividad | 43 actividades en la red de dependencias y una de esfuerzo continuo (ACT-44), cada una con PERT, CPM y semanas de inicio y fin |
Ruta crítica | Etiqueta ruta-critica | 36 de las 43 actividades. Tienen holgura solo la infraestructura (ACT-03) y las ramas paralelas de MOD-01 (ACT-06 a ACT-08) y MOD-04 (ACT-20 a ACT-22) |
Gantt | Vista «Roadmap» del Project | Barras con los campos Start date y Target date, agrupadas por Milestone y con los hitos como marcadores
Riesgos | Issues [RSG-XX] con la etiqueta riesgo | 5 riesgos (RSG-01 a RSG-05), cada uno con responsable, estrategia y plan de acción
Presupuesto | Esta página | Línea base de costo de $ 164.030.625 y presupuesto total de $ 172.232.156, con reservas de contingencia y de gestión |

**Conclusiones**

| Tema | Conclusión |
|---|---|
Viabilidad del plazo | El plan dura 22,2 semanas esperadas frente al límite de 26, con 3,8 semanas de reserva (unos 19 días hábiles, muy por encima de la desviación estándar de la ruta crítica, de 2,8 días). Cabe en los seis meses solo con una dedicación de al menos 34 horas semanales por integrante; con 30 horas la misma estimación llegaría a unas 29,6 semanas y superaría el plazo |
Ruta crítica | La nivelación de recursos (máximo 4 personas) deja casi todo el trabajo en serie, por eso 36 de 43 actividades son críticas y cualquier atraso en ellas mueve la fecha de entrega |
Estimación | Las dos técnicas difieren un 37,9 %, por encima del umbral del 30 %. Por eso la estimación consolidada usa el rango entre ambas, y se reestima al cerrar cada incremento |
Seguimiento | Al cerrar cada incremento se compara el avance y el costo reales con la curva S y se reestiman los incrementos siguientes (ISO/IEC/IEEE 12207, 6.3.2) |
