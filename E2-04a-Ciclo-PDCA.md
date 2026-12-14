# Entrega 2 · Paso 4a — Ciclo PDCA
 
> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 4 se documenta en esta página.
>
> Se simula **un (1) ciclo PDCA** sobre uno de los procesos críticos del Paso 3, elegido por el equipo, y se documenta directamente en esta página. 
 
---
 
## 0. Disparo
 
* **Proceso crítico elegido y por qué:** **Integración y pruebas del sistema** [[E2-03b-KPI-Proceso-Integración-y-pruebas-del-sistema]]. Se elige este proceso porque es el de mayor peso normativo en [[07a-Aplicacion-Normativa]] (32 de 219 relaciones) y actúa como la principal barrera de calidad antes del despliegue. En él confluyen el backend en Python, la base de datos SQL y el frontend en JavaScript/D3.js, materializando los riesgos `RSG-01` (#71) y `RSG-04` (#74) y protegiendo los RNF más estrictos (`RNF-01` ≤ 2 s, `RNF-02` 1000 usuarios, `RNF-17` ≥ 95 % de importación automática y `RNF-22` alertas ≤ 5 min).
* **Momento del cronograma en que ocurre:** Al cierre de la actividad **ACT-12 (#87)** — *Integración y pruebas del sistema del Incremento V1 (módulos MOD-01 y MOD-02)*, actividad en ruta crítica con holgura 0 justo antes de la revisión de hito con el docente.
* **KPI que cruzará su umbral de alerta:** **`KPI-3. Eficacia de detección de defectos (DDE)`** [[E2-03b-KPI-Proceso-Integración-y-pruebas-del-sistema]].
* **Qué pasó:** Durante la ejecución de `ACT-12 (#87)`, al aplicar la actividad normativa de verificación de interfaces (`ISO 12207 § 6.4.8.3.b.3` / `CMMI PI SP 2.1`) y pruebas de sistema (`ISO 12207 § 6.4.9.3.b` / `CMMI VE SP 3.1`), el equipo probó el entorno de *staging* utilizando únicamente un conjunto de datos simulados limpios y de bajo volumen. Con ello detectó y registró **7 issues con etiqueta `bug`** (`D_eq = 7`). Sin embargo, durante la revisión de hito con el docente, al ejecutar un lote contable realista exportado desde un ERP de PYME, emergieron **3 defectos críticos no detectados previamente** (`D_esc = 3`): caída del conector por campos nulos en facturas (`RSG-04` #74, incumpliendo el `RNF-17` de ≥ 95 % de importación sin transformación manual) y degradación de respuesta a 3,8 segundos bajo concurrencia (`RSG-01` #71, violando el `RNF-01` de ≤ 2 s). Aplicando la fórmula del indicador:
  $$\text{DDE} = \frac{D_{\text{eq}}}{D_{\text{eq}} + D_{\text{esc}}} \times 100 = \frac{7}{7 + 3} \times 100 = 70\%$$
* **Valor observado del KPI (línea base del ciclo):** **70 %** (`D_eq = 7`, `D_esc = 3`).
* **Umbral de alerta del KPI:** **< 85 %** (Meta: **≥ 90 %**).
* **Por qué es una señal real de desviación y no una variación normal:** De acuerdo con la justificación del `KPI-3`, el umbral de **85 %** corresponde al promedio de eficiencia de remoción de defectos de la industria (Capers Jones, 2011) y la meta del proyecto es **≥ 90 %**. Un valor de **70 %** cae 15 puntos por debajo del umbral de alerta, evidenciando una causa especial (falta de escenarios adversos de ERP y de pruebas de estrés previas al cierre de la actividad) y no una fluctuación aleatoria normal del proceso.
 
---
 
## 1. Planificar
 
### 1.1 Diagrama de Ishikawa
 
 
<img width="1017" height="602" alt="Diagrama_Ishikawa drawio" src="https://github.com/user-attachments/assets/364adb41-6c57-4570-9c00-0100e9ec5f41" />
 
 
| Categoría | Causa | Explicación |
| :--- | :--- | :--- |
| **Personas** | Sesgo de confirmación en las pruebas de integración | Los desarrolladores del backend diseñaron los casos de prueba basándose en los mismos supuestos felices (*happy path*) con los que programaron los *endpoints*, omitiendo escenarios anómalos reales de las PYME. |
| **Proceso** | Ausencia de una *checklist* obligatoria de criterios de salida antes del hito | El procedimiento definido en [[07c-Proceso-Integración-y-pruebas-del-sistema]] exigía verificar cada requisito en su Issue, pero no obligaba a ejecutar un lote de datos sucios ni pruebas de estrés antes de dar por cerrada la actividad `ACT-12 (#87)`. |
| **Herramientas** | Uso exclusivo de *mocks* estáticos y datos sintéticos limpios | El entorno local de integración carecía de un generador de datos con anomalías (nulos, formatos de fecha mixtos, alta concurrencia) y no contaba con ejecución automatizada de pruebas de carga en GitHub Actions. |
| **Datos / Entorno** | Subestimación de la heterogeneidad de los esquemas JSON de los ERP | Los datos de prueba del Incremento V1 asumieron estructuras contables homogéneas, sin contemplar campos opcionales vacíos ni picos de facturación propios de los ERP reales (`RSG-01` y `RSG-04`). |
 
---
 
### 1.2 Cinco porqués
 
**Causa o causas seleccionadas del Ishikawa:** *Uso exclusivo de mocks estáticos con datos limpios (Herramientas / Datos)* y *ausencia de criterios de salida obligatorios para validar anomalías y carga antes del cierre de integración (Proceso)*.
 
| # | ¿Por qué? | Respuesta |
| :---: | :--- | :--- |
| **1** | ¿Por qué escaparon 3 defectos graves hacia la revisión de hito en `ACT-12 (#87)` (`DDE = 70%`)? | Porque las pruebas de integración del Incremento V1 solo ejercitaron flujos ideales con pocos registros y esquemas JSON perfectamente estructurados. |
| **2** | ¿Por qué las pruebas de integración solo usaron datos ideales y de bajo volumen? | Porque el equipo utilizó un único archivo *mock* estático creado manualmente al inicio del desarrollo para probar la conexión básica entre Python y el frontend. |
| **3** | ¿Por qué no se incorporaron casos con campos nulos, tipos inconsistentes ni pruebas de concurrencia antes de cerrar `ACT-12`? | Porque el flujo de integración (`07c`) no exigía un conjunto de datos de prueba adversos (*edge cases*) ni un umbral de carga como condición para aprobar el cierre de la actividad. |
| **4** | ¿Por qué el proceso `07c` no contemplaba esa validación obligatoria antes de la revisión de hito? | Porque la definición inicial del proceso se centró en verificar funcionalmente cada Issue individual (`KPI-2`), sin vincular explícitamente los riesgos técnicos `RSG-01 (#71)` y `RSG-04 (#74)` a la batería de pruebas de integración. |
| **5** | **¿Por qué no estaban vinculados los riesgos técnicos a los criterios de prueba del proceso?** | **Causa raíz:** Falta de un protocolo estandarizado de datos de prueba adversos y de una compuerta de verificación (*Quality Gate* con *checklist* y pruebas automatizadas de esquema/carga) en la transición entre integración y revisión de hito. |
 
---
 
### 1.3 Hipótesis de causa raíz
 
Se agrupan las causas de **Proceso**, **Herramientas** y **Datos/Entorno** porque actúan de forma acoplada: aunque los desarrolladores quieran probar bien, la falta de una compuerta de calidad formal en `07c` junto con la inexistencia de un *dataset* de anomalías y pruebas automatizadas de carga impide detectar defectos de integración antes del hito. 
 
**Hipótesis:** *Si incorporamos un dataset estandarizado de pruebas adversas (JSON con campos nulos, tipos mixtos y picos de volumen basados en RSG-01 y RSG-04) ejecutado automáticamente mediante un workflow de GitHub Actions y verificado con una checklist de salida obligatoria antes de cerrar las actividades de integración, entonces la eficacia de detección de defectos interna (DDE) aumentará del 70 % a al menos un 90 % (meta del proyecto), superando el umbral de alerta (85 %). Se espera, además, superar el 92 %.*
 
---
 
### 1.4 Plan de acción
 
| Acción | Responsable | Plazo |
| :--- | :--- | :--- |
| **1. Construir un *dataset* maestro de pruebas adversas (`fixtures_erp_dirty.json`):** Incluir registros contables con campos nulos, monedas/fechas mal formateadas y lotes de 10.000 transacciones simultáneas para ejercitar `RSG-01 (#71)` y `RSG-04 (#74)`. | Juan Mateo Mayorga *(responsable de gestión de riesgos y dueño de RSG-01)* y Andrés Felipe Muñoz *(dueño de RSG-04)* | 3 días hábiles (previo al inicio de `ACT-23`) |
| **2. Automatizar pruebas de validación de esquema y latencia en GitHub Actions:** Configurar un *job* en el pipeline de CI que ejecute pruebas de validación estricta (Pydantic) y medición de tiempo de respuesta (< 2,0 s) contra el *dataset* adverso en cada *Pull Request*. | Alejandro Pérez *(responsable de integración y pruebas)* | 4 días hábiles |
| **3. Actualizar la *checklist* de salida del proceso `07c`:** Exigir como requisito obligatorio para cerrar cualquier actividad de integración (`ACT-23`, `31`, `39`, `42`) la evidencia de ejecución exitosa del *dataset* adverso y de carga, auditada por un par distinto al autor. | Alejandro Pérez *(responsable de integración y pruebas, líder del proceso 07c)* | 2 días hábiles |
 
* **Valor del KPI que se espera alcanzar:** `DDE ≥ 90 %` (meta del proyecto), con la expectativa de superar el `92 %`.
 
---
 
## 2. Hacer
 
El plan de acción se ejecutó como **prueba piloto** durante el desarrollo y cierre del **Incremento V2 (`ACT-23`, #98 — Integración y pruebas de los módulos MOD-03 y MOD-04)**:
 
1. Se construyó el repositorio de *fixtures* adversos con 15 escenarios de corrupción de datos reales de ERP y un lote de estrés de 10.000 registros financieros.
2. Se integró el flujo automatizado en **GitHub Actions** para correr las validaciones de esquema y latencia antes de fusionar ramas hacia `main`.
3. Al llegar a la actividad **`ACT-23 (#98)`**, el equipo aplicó la nueva *checklist* de salida antes de solicitar la revisión de hito del Incremento V2.
4. **Desviaciones ocurridas durante la ejecución:** Durante los dos primeros días del piloto, el *job* de pruebas de carga en GitHub Actions presentó falsos positivos de latencia (tiempos de 2,3 s) debido a las limitaciones de CPU de los *runners* gratuitos compartidos. El equipo ajustó la configuración levantando una instancia local aislada de base de datos en caché (Redis) dentro del contenedor de pruebas para replicar fielmente la arquitectura de producción, estabilizando las mediciones sin retrasar la fecha objetivo de `ACT-23 (#98)`.
 
---
 
## 3. Verificar
 
Al finalizar la ejecución piloto en el cierre del hito del **Incremento V2 (`ACT-23`, #98)**, se registraron los siguientes resultados de defectos:
* Defectos detectados internamente por el equipo durante integración y pruebas (`D_eq`): **11 bugs** (9 de ellos atrapados directamente por el nuevo *dataset* adverso y las pruebas automatizadas de esquema/carga).
* Defectos escapados detectados en la revisión de hito con el docente (`D_esc`): **1 bug menor** de renderizado visual en D3.js bajo resolución móvil.
* Cálculo del nuevo indicador:
  $$\text{DDE}_{\text{nuevo}} = \frac{11}{11 + 1} \times 100 = 91,67\% \approx \mathbf{91,7\%}$$
 
| Línea base | Meta | Valor nuevo (simulado) |
| :---: | :---: | :---: |
| **70,0 %** (`D_eq = 7`, `D_esc = 3`) | **≥ 90,0 %** (Umbral alerta: `< 85 %`) | **91,7 %** (`D_eq = 11`, `D_esc = 1`) |
 
* **Comparación con la línea base y con la meta:** El indicador incrementó en **+21,7 puntos porcentuales** respecto a la línea base (pasando de 70,0 % a 91,7 %), alejándose 6,7 puntos por encima del umbral de alerta (85 %) y superando en 1,7 puntos la meta exigida por el proyecto (≥ 90 %). Además, los defectos críticos vinculados a la ingesta de datos y latencia se redujeron a cero en la revisión de hito.
* **¿Se confirma la hipótesis?** **Sí, frente a la meta del proyecto.** (91,7 % ≥ 90 %). La combinación de datos de prueba adversos estandarizados, automatización en GitHub Actions y una compuerta de verificación obligatoria eliminó la fuga de defectos críticos de integración y elevó la eficacia de detección por encima del 90 %. La expectativa adicional de 92 % no se alcanzó, por 0,3 puntos porcentuales; el DDE se seguirá midiendo en `ACT-31`, `ACT-39` y `ACT-42` para comprobar que la mejora se sostiene.
 
---
 
## 4. Actuar
 
Dado que la mejora fue suficiente y superó la meta establecida (`91,7 % ≥ 90 %`), se estandarizan los siguientes cambios en los activos del proyecto para los incrementos restantes (`ACT-31 #106`, `ACT-39 #114` y `ACT-42 #117`):
 
| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
| :--- | :--- |
| **Definición del proceso [[07c-Proceso-Integración-y-pruebas-del-sistema]] (Sección 4 — Narrativa de implementación consolidada)** | En la verificación de interfaces (`ISO 12207 § 6.4.8.3.b.3` / `CMMI PI SP 2.1`) se añade como entrada obligatoria la suite de datos adversos (`fixtures_erp_dirty.json`) para validar `RF-08`, `RF-09` y `RNF-17` (≥ 95 % de importación automática), y en las **Salidas** del proceso se exige adjuntar el reporte verde de pruebas de carga de 1000 usuarios (`RNF-01` ≤ 2 s, `RNF-02`) antes de generar la *versión candidata*. |
| **Plan de Gestión del Proyecto ([[08a-PMP]] — Secciones `8.7 Medición` y `8.8 Revisiones y auditorías`, en articulación con `6.3 Plan de control del cronograma`)** | En la tabla de **8.7 Medición** (*Cumplimiento de umbrales*) se formaliza la medición automatizada de latencia e importación sobre datos adversos por hito; y en **8.8 Revisiones y auditorías** se actualiza la *lista de control* de la **Auditoría interna de calidad** (ejecutada antes de cada hito `HIT-2` a `HIT-4` por un integrante distinto al líder del proceso) para exigir la evidencia de dichas pruebas como criterio objetivo de cierre en `6.3`. |
| **Plantilla de Issues de integración y defecto (`.github/ISSUE_TEMPLATE` y convención de `07c`)** | Se incorpora en la plantilla de cierre de actividades de integración (`ACT-XX`) y en los Issues de tipo `bug` una casilla obligatoria de verificación cruzada de escenarios anómalos asociados a los riesgos `RSG-01` (#71) y `RSG-04` (#74) antes de la revisión de hito. Es un cambio simulado: describe la convención que quedaría en la plantilla si el producto se desarrollara. |
| **Prácticas de Ingeniería e Integración Continua del Equipo (GitHub Actions)** | Se estandariza el uso de contenedores aislados con caché Redis dentro del pipeline de CI para evitar fluctuaciones de rendimiento en los *runners* y garantizar mediciones reproducibles de latencia en cada *Pull Request*. |
 
**Si no lo es**, registre la lección aprendida y describa el siguiente ciclo propuesto (no es necesario simularlo):
 
* **Lección aprendida:** *La expectativa de 92 % se fijó por encima de la meta sin una justificación propia y no se alcanzó. En los próximos ciclos, la hipótesis se formula contra la meta del proyecto y cualquier expectativa adicional se justifica con datos*
* **Siguiente ciclo propuesto:** *No aplica (mejora estandarizada en el flujo del proyecto).*
