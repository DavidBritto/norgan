# Backlog inicial (no estimado ni aprobado)

Prioridades: P0 relevamiento y seguridad básica; P1 candidatos al primer incremento; P2 evolutivos. Repriorizar con cliente. Cada fila puede convertirse en issue.

| ID | Épica / historia | Prioridad candidata | Dependencia | Aceptación resumida |
|---|---|---|---|---|
| DISC-01 | Relevamiento dirección y cuatro entidades | P0 | Acceso | AS-IS, fuentes y responsables validados |
| DISC-02 | Sistemas existentes y exportaciones | P0 | DISC-01 | Muestra conciliada por fuente |
| DISC-03 | Variables contables y fiscales | P0 | DISC-01 | Criterios aprobados por contador |
| DISC-04 | Volumen, red, hardware y TCO | P0 | DISC-01 | Mediciones y alternativas documentadas |
| CORE-01 | Identidad, permisos por unidad y obra | P1 | DISC-01 | Pruebas de acceso cruzado negativo |
| CORE-02 | Auditoría, persistencia y eventos | P1 | CORE-01 | Corrección y reintento trazables |
| CORE-03 | CI/CD, backup y alertas | P1 | DISC-04 | Despliegue y restauración de ensayo |
| MKT-01 | Importación ventas/caja/stock | P1 | DISC-02 | Totales conciliados, sin duplicados |
| MKT-02 | Módulo caja/stock propio si justificado | P2 | DISC-02 | Flujo y excepción aceptados |
| COR-01 | Pedido y despacho con constancia | P1 | CORE-02 | Pedido y egreso conciliados |
| COR-02 | Recepciones y transferencias | P1 | COR-01 | Salida, tránsito, recepción y faltantes |
| HOR-01 | Orden, insumos y costos de lote | P1 | DISC-01 | Fórmulas validadas por técnico |
| HOR-02 | Calidad, merma y despacho | P2 | HOR-01 | Incidencia y entrega trazadas |
| OBR-01 | Presupuesto versionado y etapas | P1 | CORE-01 | Línea base, hitos y cambios visibles |
| OBR-02 | Avance horario configurable | P1 | OBR-01 | Aviso, respuesta, ausencia y offline probados |
| OBR-03 | Herramientas y uso/desasignación | P1 | CORE-02 | No doble asignación y recepción auditada |
| OBR-04 | Asistencia no biométrica | P2 | DISC-01 | Eventos y revisión autorizada |
| OBR-05 | Lector de huella opcional | P2 | OBR-04 + evaluación privacidad | Alternativa, minimización y aprobación |
| INT-01 | Facturación y conciliación fiscal | P2 | DISC-03 | Resultado autorizado, rechazo e incierto |
| INT-02 | Integración y sincronización | P1 | DISC-02/04 | Reintentos, conflictos y trazabilidad |
| GER-01 | Indicadores por unidad | P1 | Flujo piloto + DISC-03 | Totales y frescura comprobados |
| GER-02 | Consolidación financiera | P2 | GER-01 | Internos eliminados según criterio aprobado |
| OPS-01 | UAT, rendimiento, recuperación | P1 | CORE-03 + piloto | Umbrales pactados y evidencia |
| OPS-02 | Transferencia y capacitación | P1 | OPS-01 | Responsable opera y restaura sin autor |

Para tablero GitHub Projects sugerido: Por relevar → Backlog → Ready → En progreso → Revisión → UAT → Done; bloqueados con motivo. Campos: unidad, épica, prioridad, sprint, hito comercial, estado de evidencia, responsable y criterio de aceptación. No crear issues masivos ni fechas antes de validar.
