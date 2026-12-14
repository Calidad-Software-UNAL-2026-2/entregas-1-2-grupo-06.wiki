# Entrega 2 · Paso 1a — Selección de características de calidad de producto

> **Tipo de documento:** página de trabajo del equipo. Complete la tabla de la sección 1 en esta misma página. La caracterización y las medidas de cada característica seleccionada **no** van aquí: se registran como issues `[CAR-XX]` y `[MED-XX]` (sección 2).

---

## 1. Selección (ISO/IEC 25010:2011)

Seleccione **como mínimo tres (3)** de las ocho características, teniendo en cuenta los RNF de la Entrega 1, el modelo verbal y su extensión. Justifique por qué se **incluye** cada característica seleccionada y por qué se **excluye** cada una de las restantes. Cuando la justificación se apoye en un RNF, escriba su número precedido de `#`.

| Característica | ¿Se incluye? (Sí / No) | Justificación | Issue `[CAR-XX]` |
|---|---|---|---|
| Adecuación funcional |Si|FinAnalyze debe proporcionar resultados financieros correctos y proyecciones confiables. La exactitud de los indicadores y resultados constituye una necesidad central del producto (#47, #59). |[CAR-01]|
| Eficiencia de desempeño |Si|El sistema debe responder oportunamente, soportar usuarios concurrentes y procesar las alertas de flujo de caja dentro de los tiempos establecidos (#9, #10, #15, #46, #66). El tiempo que la empresa dedica al análisis (#18) se mide como eficiencia en uso en E2-02a|[CAR-02]|
| Compatibilidad |Si|FinAnalyze debe interoperar con sistemas ERP y contables para intercambiar información financiera sin transformaciones manuales innecesarias (#36), y funcionar en los navegadores y tamaños de pantalla de uso habitual para facilitar su utilización en distintos entornos de acceso (#19)|[CAR-03]|
| Usabilidad |Si|Los usuarios necesitan comprender e interpretar los indicadores financieros, navegar por los módulos y utilizar las funcionalidades de manera sencilla y accesible (#12, #13, #14)|[CAR-04]|
| Fiabilidad |Si|El sistema debe mantener su disponibilidad, recuperarse ante fallos y garantizar la continuidad y entrega correcta de las alertas financieras (#11, #17, #37, #67)|[CAR-05]|
| Seguridad |Si|FinAnalyze procesa información financiera y datos personales, por lo que necesita autenticación, control de acceso, protección de información y cumplimiento de requisitos de privacidad (#16, #26, #27, #68, #70)|[CAR-06]|
| Mantenibilidad |Si|El producto debe permitir realizar modificaciones y actualizaciones sin generar dificultades excesivas, facilitando su evolución y corrección (#69)|[CAR-07]|
| Portabilidad |No|No se identifican necesidades suficientemente sustentadas de instalación, traslado o adaptación del producto a diferentes entornos de hardware, software o infraestructura. El riesgo asociado a la disponibilidad de los servicios cloud (#73) se relaciona principalmente con la continuidad del servicio, no con la portabilidad del producto|-|

> **Nota sobre los nombres de la Entrega 1:** el formulario de RNF no usaba exactamente los nombres de la norma. Ubique cada RNF en la característica de la ISO/IEC 25010:2011 que corresponda.

## 2. Caracterización y medidas (en Issues)

Por cada característica incluida:

1. Cree un issue con el formulario **Característica de calidad** (`[CAR-XX]`): definición adaptada al dominio y necesidades o RNF que la motivan. Asigne al integrante responsable.
2. Cree **como mínimo dos (2)** medidas de la ISO/IEC 25023:2016 con el formulario **Medida de calidad de producto** (`[MED-XX] <Subcaracterística>: <nombre de la medida>`). Se recomienda que sean de subcaracterísticas distintas, aunque no es obligatorio.
3. Asocie cada medida a su característica como **sub-issue**. Se hace desde la medida, después de crearla: abra el issue `[MED-XX]` → en el panel derecho, **Relationships** → **Add parent** → busque el issue `[CAR-XX]` y selecciónelo.
4. Agregue a cada medida el label `origen:rnf` o `origen:implicita`.

Mínimo esperado: **3 características y 6 medidas en total**. Las necesidades implícitas **no modifican** la línea base de requisitos de la Entrega 1: se registran como tales (con el label `origen:implicita`) y muestran qué faltó en el levantamiento de requisitos.

## 3. Vista "Plan de Medición" del Project

El equipo docente ya agregó al Project del equipo la vista **Plan de Medición** (una tabla filtrada por `label:"tipo:medida-producto"`, con la columna *Labels* visible). Falta un ajuste que debe hacer el equipo, **una sola vez**:

1. Abra el Project del equipo y seleccione la pestaña **Plan de Medición**.
2. Abra el menú de la vista (la flecha junto al nombre de la pestaña) → **Group by** → **Parent issue**.
3. Pulse **Save** para guardar la vista.

Así se ven todas las medidas agrupadas bajo su característica, y se distingue a simple vista cuáles provienen de un RNF y cuáles son necesidades implícitas. Una medida que aparece en el grupo *No Parent issue* aún no se ha asociado a su característica.
