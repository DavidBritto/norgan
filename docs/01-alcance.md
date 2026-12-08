# 01 — Alcance y actores

## Evidencia de la conversación
| Unidad | [I] Identificado | [P] Posibilidad | [V] Falta determinar |
|---|---|---|---|
| Neo Market | Se desea saber si el negocio genera dinero; conservar sistema si funciona | Integración de ventas, inventario, caja y facturación | Software, exportaciones, usuarios, stock real, medios de pago, costos y CUIT |
| Corralón | Despacho y evidencia por WhatsApp/fotos/cámara mencionados; faltan funciones según relato | Remitos, recepción, stock por depósito, entregas, trazabilidad | Flujo vigente, permisos, transportistas, dispositivos, documentos |
| Hormigonera | Consumo de cemento, obras y relación con corralón; necesidad de costos y estimación | Recetas versionadas, lotes, órdenes, rendimientos, insumos, conciliación | Proceso técnico, fórmula, sensores, balanzas, capacidad, calidad |
| Obras | Solicitud y traslado de herramientas por WhatsApp; ingenieros verifican inventario | Etapas/sprints, presupuesto, plazo, avance horario, herramientas, asistencia, alta de personal por oficio y plazo de pago | Organización, responsabilidades, cronogramas, unidades, contratos, integración, escalas por oficio y topes de descuento |
| Personal y cuenta corriente | Personal de constructora con categoría por oficio y plazo de pago; compras anotadas en Neo Market y Corralón a descontar de la paga | Padrón compartido como clientes en Neo Market y Corralón, cuenta corriente por período de pago (semana/quincena/mes) y puesta en cero al liquidar | Reglas de tope de consumo, tratamiento laboral/contable del descuento, manejo de saldo excedente y bajas |
| Gerencia | Necesidad de saber qué negocio sostiene a cuál y disponer de reportes sintéticos | Consolidación, rentabilidad, alertas, movimientos y compensaciones de cuentas corrientes entre unidades | Definiciones contables, accesos, frecuencia y criterios de aprobación |

No se documentan rumores, imputaciones personales ni interpretaciones políticas. Se registran riesgos de proceso, no culpables. No se asume venta de carne, facturación específica, número de sedes, recursos, sistemas ni volumen. Los módulos existentes de facturación son posibles antecedentes reutilizables, no dependencia obligatoria.

## Matriz de permisos candidata [P]
| Rol | Su unidad | Caja/ventas | Inventario | Obras | Consolidado | Administración |
|---|---|---|---|---|---|---|
| Cajero | asignada | crear y cerrar según permiso | consultar autorizado | no | no | no |
| Administrativo | asignada | operar/conciliar autorizado | operar autorizado | según asignación | no | no |
| Depósito/logística | asignada | no | recepciones y despachos | transferencias asignadas | no | no |
| Capataz/responsable | obra asignada | no | herramientas asignadas | informar avances, solicitar | no | no |
| Ingeniero/jefe | obras asignadas | no por defecto | aprobar según función | validar plan y calidad | reportes de obras asignadas | no |
| Gerencia unidad | asignada | revisar/aprobar | revisar/aprobar | según unidad | propia unidad | no por defecto |
| Dirección | unidades autorizadas | lectura y aprobación explícita | lectura | lectura | sí | no por defecto |
| Contabilidad | asignación formal | conciliación/exports | según necesidad | costos autorizados | autorizado | no |
| Administrador TI | configuración | no por defecto | no por defecto | no por defecto | no por defecto | identidad, configuración |

Roles son hipótesis, no organigrama real. Permisos por acción, unidad, sede, obra y recurso. Un usuario puede tener asignaciones explícitas múltiples; no hay acceso implícito a otra unidad. Separar quien solicita, quien aprueba y quien recibe cuando sea viable. No compartir cuentas; MFA para roles privilegiados; auditoría de cambios. Dirección no altera registros de origen desde el tablero.
