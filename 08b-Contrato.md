# Paso 8.3 — Contrato

---
> Revisión cruzada · Revisor: Tomás Ospina · Fecha: 14/12/2026
> Alcance: Contrato, 08b Contrato.
> Verificado: Revisión cruzada: 08b Contrato — revisor Tomas Ospina ; sin hallazgos.
> Hallazgos: Ninguno.
> Resultado: Aprovado.

# Contrato de desarrollo de software — FinAnalyze
 
> Modelo didáctico de un contrato de desarrollo de software, elaborado con la estructura vista en clase (identificación, qué se entrega, tiempo y dinero, propiedad, calidad y conflictos). Es un ejercicio de simulación con propósitos académicos: un contrato real debe revisarse con un abogado, porque las reglas cambian según el país (en Colombia la intervención de un abogado no es obligatoria, pero las empresas como la que simulamos suelen contar con uno que revisa sus contratos). Se apoya en los procesos de adquisición (cliente) y suministro (proveedor) de ISO/IEC/IEEE 12207:2017 (cláusulas 6.1.1 y 6.1.2) y en el PMP del proyecto (08a), que es su Anexo 4.
 
---
 
## 1. Identificación de las partes
 
**Lugar y fecha:** Medellín, 13/11/2026.
 
| | Cliente (adquirente) | Proveedor (suministrador) |
|---|---|---|
| Nombre | Empresa de comercio electrónico (PYME) usuaria de FinAnalyze, representada por el docente o monitor de Calidad de Software | Grupo 06, Calidad de Software, Universidad Nacional de Colombia, Sede Medellín |
| Representante | Albeiro Espinosa Bedoya (docente) o Edinson Andrés Ariza Mendoza (monitor) | Alejandro Pérez, Andrés Felipe Muñoz, Juan Mateo Mayorga y Tomás Ospina |
| Dirección | Facultad de Minas, Sede Medellín | Facultad de Minas, Sede Medellín |
 
*Adaptación al contexto académico.* No hay una empresa cliente real. El docente o monitor ejerce el papel de adquirente, alta gerencia y autoridad de aprobación, como supuesto académico (PMP, cláusula 8.1). Como el equipo no es una persona jurídica, sus cuatro integrantes firman y responden por igual.
 
**Preámbulo.** Las PYMES de comercio electrónico analizan sus finanzas con métodos rudimentarios y datos dispersos entre el ERP, el sistema contable y las plataformas de venta. El Cliente quiere una herramienta que reduzca en 50 % o más el tiempo de análisis, mejore en 30 % o más la exactitud de las proyecciones, mantenga una latencia menor a 5 minutos entre las fuentes y el panel, y anticipe crisis de flujo de caja con alertas. El Proveedor ofrece desarrollarla. Por eso las partes celebran este contrato.
 
## 2. Qué se entrega
 
**2.1 Objeto.** El Proveedor desarrolla FinAnalyze, una herramienta web de análisis financiero para PYMES de comercio electrónico, según el Anexo 1 (especificación). Esa especificación es la base para decidir si el producto cumple.
 
**2.2 Alcance.** Incluye el diseño, el desarrollo, las pruebas y la implementación del producto en el entorno de destino, en siete módulos con 40 requisitos funcionales y 23 no funcionales, más la capacitación y la documentación de la cláusula 2.4.
 
**2.3 Exclusiones.** Quedan fuera: reemplazar el ERP o el sistema contable, registrar transacciones, ejecutar decisiones o movimientos de dinero, aplicaciones móviles nativas y el mantenimiento o soporte posterior a la entrega final. Lo único posterior a la entrega es la garantía de la cláusula 5.3.
 
**2.4 Entregables.** Son los del PMP (cláusula 1.1.3), resumidos en el Anexo 2: cuatro versiones (V1 a V4), la documentación técnica y de uso, los resultados de pruebas y la capacitación de los públicos de la cláusula 5.1.4 del PMP. La entrega es electrónica: el código se etiqueta en el repositorio y se despliega en el entorno de destino (PMP, cláusula 4.3).
 
**2.5 Tipo de contrato: precio fijo.** Se elige precio fijo porque la línea base de requisitos está validada y congelada al cierre de HIT-0 y el riesgo es predecible, que es el caso en que este tipo se recomienda. El Proveedor asume el riesgo de que el trabajo cueste más de lo previsto. No se usa costo más porcentaje del costo, porque premia el gasto, ni costo más honorario, que se reserva para trabajos muy inciertos. El precio incluye la reserva de contingencia del PMP.
 
## 3. Tiempo y dinero
 
**3.1 Plazos.** El contrato inicia el 16/11/2026 y termina con el acta de aceptación de la versión V4, prevista para el 19/04/2027. El plazo máximo es de 26 semanas, hasta el 14/05/2027. Los plazos por fase son los del PMP:
 
| Fase | Fin | Contenido | Pago |
|---|---|---|---|
| HIT-0, inicio | 04/12/2026 | Línea base de requisitos, arquitectura global e infraestructura | 10 % |
| HIT-1, versión V1 | 21/01/2027 | MOD-01 y MOD-02 (RF-01 a RF-15) | 29 % |
| HIT-2, versión V2 | 05/03/2027 | MOD-03 y MOD-04 (RF-16 a RF-28) | 26 % |
| HIT-3, versión V3 | 30/03/2027 | MOD-05 (RF-29 a RF-34) | 15 % |
| HIT-4, versión V4 y entrega final | 19/04/2027 | MOD-06 (RF-35 a RF-40) y verificación de los requisitos no funcionales transversales | 20 % |
 
**3.2 Precio.** El precio total es de **$164.030.625** (pesos colombianos), que corresponde a la línea base de costo del PMP: costo base de $149.118.750 (3.313,75 horas-persona a $45.000 por hora) más 10 % de contingencia ($14.911.875). Como no hay ganancia, no se suma honorario.
 
**3.3 Reserva de gestión.** Aparte del precio existe una reserva de gestión de $8.201.531 (5 % de la línea base), que solo libera el Cliente y solo para cambios de alcance aprobados por escrito o riesgos no identificados. El valor máximo del contrato es, entonces, de **$172.232.156**.
 
**3.4 Forma de pago.** El precio se divide en cinco pagos ligados a los hitos, con los porcentajes de la cláusula 3.1. Cada pago se hace a los 10 días hábiles de firmada el acta de aceptación del hito.
 
| Hito | Porcentaje | Valor |
|---|---|---|
| HIT-0 | 10 % | $16.403.063 |
| HIT-1 | 29 % | $47.568.881 |
| HIT-2 | 26 % | $42.647.962 |
| HIT-3 | 15 % | $24.604.594 |
| HIT-4 | 20 % | $32.806.125 |
| **Total** | **100 %** | **$164.030.625** |
 
Los porcentajes siguen el esfuerzo de cada hito en el cronograma. *Adaptación al contexto académico:* no hay pagos reales; el calendario de pagos es simulado y mide el avance económico del proyecto.
 
**3.5 Penalizaciones por retraso.** Si el Proveedor entrega un hito después de su fecha, por causas que le sean imputables, se descuenta el 1 % del valor del pago de ese hito por cada semana completa de retraso, con un tope del 10 % de ese pago. Se calcula sobre la fase retrasada y no sobre el total, para que un retraso en una fase no afecte lo ya cumplido. No hay penalización cuando el retraso se debe al Cliente (cláusula 4.2), a un cambio aprobado o al uso justificado de la reserva de cronograma que el Cliente acepte por escrito. Ejemplo: un retraso de dos semanas en HIT-1 descuenta $951.378.
 
## 4. Responsabilidades de las partes y cooperación
 
**4.1 Del Proveedor.** Ejecutar el PMP; informar el avance cada semana y al cierre de cada hito; verificar y validar cada versión antes de entregarla; registrar los riesgos y cambios como Issues; mantener la trazabilidad de cada requisito hasta su prueba; y entregar la documentación.
 
**4.2 Del Cliente.** Estas obligaciones responden a los supuestos y riesgos del PMP (RSG-02 y RSG-04):
- Dar acceso al ERP y al sistema contable (o a datos de prueba equivalentes) desde HIT-1.
- Entregar un historial financiero de al menos 12 meses para entrenar y evaluar las proyecciones.
- Entregar la línea base de su método actual de análisis, para medir las metas de 50 % de ahorro de tiempo y 30 % de mejora de precisión.
- Entregar los datos en los esquemas acordados en el Anexo 1. La limpieza de datos con campos nulos o tipos inconsistentes fuera de esos esquemas no hace parte del alcance y se trata como cambio.
- Revisar cada entrega y firmar o rechazar el acta en el plazo de la cláusula 6.2.
 
**4.3 Cooperación y comunicación.** La reunión de seguimiento es semanal. El canal oficial es el repositorio (Issues y wiki) y el correo electrónico para avisos. Un problema que el equipo no resuelva en una semana se escala al docente o monitor, quien decide en cinco días hábiles.
 
**4.4 Control de cambios.** Todo cambio de requisitos, alcance, plazo o precio se pide por escrito mediante un Issue de solicitud de cambio, con su análisis de impacto en costo, cronograma, riesgos y calidad (PMP, cláusulas 6.1 y 6.2). Solo es válido si ambas partes lo aprueban por escrito. Si se acepta, se actualizan el PMP y el Anexo 1, y el costo se paga con la reserva de gestión o con un ajuste del precio acordado.
 
## 5. Propiedad, confidencialidad y garantía
 
**5.1 Propiedad intelectual.** El Cliente será dueño del software cuando termine el contrato y pague todo el precio. El Proveedor cede los derechos patrimoniales (usar, copiar, distribuir y explotar la obra). Los derechos morales, que reconocen la autoría, se mantienen con los autores, según el Convenio de Berna (art. 6 bis). El software de terceros y de código abierto que se use (Pydantic, Celery, Redis, D3.js y la API de Gmail) conserva su licencia.
 
**5.2 Confidencialidad y datos.** El Proveedor no divulgará la información del Cliente ni durante el contrato ni durante tres años después. Los datos personales y financieros se tratan según la Ley 1581 de 2012, y el Proveedor solo los usa para el desarrollo y las pruebas.
 
**5.3 Garantía.** Durante 30 días calendario después del acta de aceptación de la versión V4, el Proveedor corrige sin costo los defectos que hagan que el producto no cumpla el Anexo 1 o los umbrales de calidad. La garantía no incluye funciones nuevas, mantenimiento evolutivo ni soporte: son las exclusiones de la cláusula 2.3.
 
## 6. Calidad y aceptación
 
**6.1 Criterios de aceptación.** Cada requisito funcional se acepta cuando cumple los criterios de aceptación escritos en su Issue, y cada requisito no funcional cuando alcanza su umbral medible. Los umbrales clave son:
 
| Aspecto | Umbral |
|---|---|
| Tiempo de respuesta | Máximo 2 s |
| Capacidad | 1000 usuarios simultáneos |
| Disponibilidad | 99,9 % mensual |
| Usabilidad | SUS de al menos 80 |
| Fiabilidad | Sin fallos en al menos el 98 % de las sesiones |
| Alertas | Entregadas en máximo 5 minutos en el 95 % de los casos |
| Integración | Al menos 95 % de registros importados sin transformación manual |
| Precisión de proyecciones | Mejora de al menos 30 % frente al método actual del Cliente |
 
Las mediciones se hacen en el entorno de pruebas de referencia definido en el PMP (cláusula 4.3), con los datos de la cláusula 4.2. Los métodos son la prueba, la demostración, el análisis y la inspección.
 
**6.2 Procedimiento.** El Proveedor entrega la versión con sus resultados de pruebas. El Cliente la revisa en 5 días hábiles y firma el acta de aceptación o la rechaza por escrito, indicando los criterios incumplidos. Si no responde en ese plazo, se entiende aceptada. Si se rechaza, el Proveedor corrige y vuelve a entregar en 5 días hábiles. La versión solo se acepta si cumple todas las condiciones. Se pueden hacer dos reentregas por hito; con la tercera falla, aplica la cláusula 7.2.
 
**6.3 Aseguramiento de la calidad.** El Cliente puede asistir a las revisiones de cierre de hito y consultar los resultados de verificación y validación (PMP, cláusulas 6.5 y 8.9).
 
**6.4 Riesgos del producto.** Las partes conocen los riesgos del proyecto (PMP, cláusula 8.3) y reparten así sus efectos:
 
| Riesgo | Reparto |
|---|---|
| RSG-01, latencia de sincronización con el ERP | Del Proveedor, mientras el ERP del Cliente cumpla el ancho de banda y las consultas acordadas en el Anexo 1 |
| RSG-02, desviación del algoritmo predictivo | Del Proveedor, si el Cliente cumple el historial mínimo de la cláusula 4.2; si no, se ajusta la meta por escrito |
| RSG-03, indisponibilidad de la nube | Transferido al proveedor de nube mediante un acuerdo de nivel de servicio de al menos 99,9 % mensual |
| RSG-04, estructuras de datos incompatibles | Del Cliente, para los datos fuera de los esquemas acordados |
| RSG-05, subestimación del frontend | Del Proveedor, con cargo a la reserva de contingencia |
 
## 7. Terminación y conflictos
 
**7.1 Terminación anticipada.** Cualquiera de las partes puede terminar el contrato por incumplimiento importante de la otra, con aviso escrito y 10 días hábiles para corregirlo. Al terminar, el Cliente paga los servicios ya prestados y aceptados, valorados con las horas registradas y la tarifa de $45.000 por hora-persona, y el Proveedor entrega el trabajo realizado.
 
**7.2 Incumplimiento importante.** Del Proveedor: un retraso de más de 4 semanas sobre un hito, o la falla de la tercera reentrega de un mismo hito. Del Cliente: no dar el acceso o los datos de la cláusula 4.2 por más de 15 días, o no pagar un hito en más de 30 días.
 
**7.3 Resolución de conflictos.** Primero, negociación directa entre las partes durante 10 días hábiles. Después, mediación, con un tercero designado de común acuerdo que ayude a llegar a un acuerdo. Si falla, arbitraje en Medellín, cuya decisión es obligatoria.
 
**7.4 Ley aplicable.** Este contrato se rige por las leyes de la República de Colombia.
 
## 8. Disposiciones generales
 
- Los cambios al contrato solo son válidos por escrito y firmados por ambas partes.
- Si una cláusula resulta inválida, las demás siguen en vigor.
- Los anexos son parte del contrato. Si hay contradicción, prevalece el contrato, luego el Anexo 1 y luego el PMP.
- Ninguna parte puede ceder el contrato sin aprobación escrita de la otra.
 
## 9. Anexos
 
1. **Anexo 1, especificación:** modelo verbal «Grupo06 – herramienta de análisis financiero FinAnalyze», 40 requisitos funcionales y 23 no funcionales con sus criterios de aceptación (Issues del repositorio y vista «Registro de Requisitos») y esquemas de datos acordados.
2. **Anexo 2, entregables y cronograma:** cláusula 1.1.3 del PMP y 5.2 (hitos, actividades y ruta crítica).
3. **Anexo 3, presupuesto:** [[06b-Presupuesto-Curva-S]].
4. **Anexo 4, plan de gestión del proyecto:** [[08a-PMP]].
 
## 10. Firmas
 
| Parte | Nombre | Rol | Firma | Fecha |
|---|---|---|---|---|
| Cliente | Albeiro Espinosa Bedoya (docente) o Edinson Andrés Ariza Mendoza (monitor) | Adquirente, alta gerencia y autoridad de aprobación (simulado) | | 13/11/2026 |
| Proveedor | Alejandro Pérez | Responsable de integración y pruebas | | 13/11/2026 |
| Proveedor | Andrés Felipe Muñoz | Responsable de requisitos | | 13/11/2026 |
| Proveedor | Juan Mateo Mayorga | Responsable de riesgos | | 13/11/2026 |
| Proveedor | Tomás Ospina | Responsable de presupuesto y diseño | | 13/11/2026 |
 
---
 
## Verificación del contrato
 
Lista de control del proceso de adquisición y suministro (ISO/IEC/IEEE 12207:2017, 6.1.1 y 6.1.2):
 
| Punto de verificación | Dónde se cubre |
|---|---|
| El proveedor puede cumplir los requisitos | PMP 5.1.2 y 5.2; cláusula 3 |
| Los requisitos son coherentes y cubren las necesidades | Anexo 1; cláusula 2 |
| Hay procedimientos para cambios y para escalar problemas | Cláusulas 4.3 y 4.4 |
| Cooperación, propiedad, garantía, derechos de autor y confidencialidad | Cláusulas 4 y 5 |
| Hay criterios y procedimientos de aceptación | Cláusula 6; PMP 4.5 |
| Las condiciones de pago están claras | Cláusula 3 |
