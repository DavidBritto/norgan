# 07 — Sprint 0: interpretación y relevamiento (4–8 semanas)

Es una etapa profesional remunerada, no desarrollo gratis. Duración solicitada de uno a dos meses; calendario y acceso a personas se pactan. No comprometer fechas de producción ni precios de implementación antes de comprender procesos. Dividir en iteraciones de 1–2 semanas, con revisión semanal y actas.

| Ventana orientativa | Trabajo | Resultado verificable |
|---|---|---|
| Semana 1 | Dirección, responsables, inventario de sistemas, prioridades, acceso autorizado | Mapa de actores, objetivos, datos y registro de incertidumbres |
| Semana 2 | Neo Market: acompañar caja/cierre, compras/stock si aplica, exportes | AS-IS, muestras anonimizadas, conciliación y prueba de extracción |
| Semana 3 | Corralón: seguir pedido, depósito, despacho/recepción y excepciones | AS-IS, evidencias, brechas y propuesta de flujo |
| Semana 4 | Hormigonera: observar orden, producción, consumos y calidad con técnico | Variables y unidades, costo preliminar, interfaces y riesgos |
| Semana 5 | Obras: presupuesto, etapas, herramientas, responsables, conectividad | Mapa del ciclo, prototipo de etapa y transferencia, viabilidad seguimiento |
| Semana 6 | Dirección/contabilidad: cierres, movimientos internos, KPIs | Diccionario de métricas y reglas de consolidación |
| Semana 7 | Prototipos, pruebas integraciones, mediciones, AWS MCP, privacidad | Alternativas técnicas con evidencias, estimación de TCO y backlog |
| Semana 8 | Validación, priorización y propuesta contractual | TO-BE firmado, piloto, criterios de aceptación y calendario de entregas |

En 4 semanas: combinar actividades de 1–2, 3–4, 5–6 y 7–8 con acceso suficiente; si no, extender hasta 8 mediante acuerdo. No eliminar validaciones esenciales. Si hay más incertidumbres, documentar y renegociar el alcance, no fingir certeza.

## Preguntas comunes (por unidad)
¿Quién opera y quién aprueba? ¿Qué turnos, sedes, equipos, red y permisos? ¿Cuál es el proceso normal y qué excepciones ocurren? ¿Qué sistema, proveedor, licencia, API/export, archivos y campos existen? ¿Quién es dueño del dato? ¿Qué datos históricos y calidad? ¿Cuántos usuarios, operaciones pico, adjuntos y cortes? ¿Qué pérdidas/retrabajos se pueden medir? ¿Cómo se verifica el cierre? ¿Qué ocurre sin Internet o energía? ¿Qué controles no deben cambiar? ¿Qué indicadores y acciones concretas necesita gerencia?

### Específicas
- Market: caja, stock, facturación, medios de pago, devoluciones, proveedores, costos, cierres, exportes; verificar si basta integración de solo lectura y cómo registrar compras anotadas del personal en cuenta corriente.
- Corralón: reserva/despacho, reparto, depósitos, entregas parciales, confirmaciones, devoluciones y fotos; relación con hormigonera y obras; retiros anotados en cuenta corriente de personal.
- Hormigonera: órdenes, insumos, m³, recetas autorizadas, medición y costos, producción, despacho, calidad y merma; quién valida estimaciones; dispositivos y protocolos.
- Obras: contratos, presupuesto y revisiones, cronograma/ruta crítica, hitos y responsables, asignación de equipos, inventarios y transferencias, método de medición, horarios, conectividad y aceptación de reportes. Alta de personal (nombre, DNI, edad, oficio, plazo de pago semana/quincena/mes) y escalas salariales por oficio. Biometría solo con validación de necesidad y privacidad.
- Dirección/contador: unidades jurídicas/CUIT, centros de costo, impuestos, criterio contable, transferencias, estados y cierres, permisos y reportes; topes de cuenta corriente, compensación inter-unidad y encuadre laboral/fiscal del descuento en liquidación de haberes. Solicitar revisión fiscal/laboral cuando corresponda.

## Evidencia y salida
Entrevistas con actas, diagramas AS-IS por entidad y TO-BE propuesto, observación de casos normales y excepción, muestras anonimizadas y conciliadas, catálogo de integraciones y riesgos, métricas de línea base y prueba de red, matriz de permisos, decisiones ADR y backlog trazable. Cada requisito tiene ID, origen, responsable, estado y criterio de aceptación. Finalizar con firma del patrocinador y dueños de proceso; si falta acceso o dato, marcar bloqueado. No almacenar muestras reales en GitHub.
