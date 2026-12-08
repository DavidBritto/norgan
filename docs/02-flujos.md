# 02 — Flujos operativos independientes y convergencia

Todos los diagramas muestran caminos candidatos [P], basados en necesidades [I]. Las excepciones y la frecuencia son [V]. Ningún diagrama representa el proceso vigente verificado.

## Neo Market
```mermaid
flowchart TD
  U[Cajero o administrativo] --> A[Autenticación y apertura de turno]
  A --> B{Sistema existente suficiente?}
  B -->|Sí| C[Operar en sistema existente]
  B -->|No, con aprobación| D[Módulo propio: catálogo y ventas]
  D --> E[Registrar productos y cantidades]
  E --> E1{Modalidad de pago}
  E1 -->|Contado, QR, transferencia o tarjeta| F{Venta confirmada?}
  E1 -->|Cuenta corriente personal| E2[Identificar trabajador por DNI en padrón compartido]
  E2 --> E3{Habilitado y dentro de tope?}
  E3 -->|No| G[Anular intento o resolver excepción]
  E3 -->|Sí| E4[Anotar consumo en cuenta corriente del período]
  E4 --> H
  F -->|No| G
  F -->|Sí| H[Registrar venta y movimiento de stock]
  H --> I[Flujo fiscal autorizado]
  C --> J[Exportación o API autorizada]
  I --> K[Cierre y conciliación de turno]
  J --> L[Validar, deduplicar y conciliar]
  K --> L
  L --> M[Indicadores de ventas, caja, stock, cuenta corriente y margen]
  M --> N[Gerencia de unidad]
  M --> O[Consolidación central]
  L -->|Error| P[Cola de incidencias y corrección auditada]
```

Compras, recepción, devoluciones, merma, promociones, inventario y método de costo: confirmar qué existe y quién autoriza. No duplicar stock ni ventas en dos sistemas. Caja física, QR, transferencia, tarjetas y otras modalidades solo si están disponibles. Facturación conforme a normativa aplicable a todas las ventas; no discriminar obligación por medio de pago.

## Corralón
```mermaid
flowchart TD
  A[Cajero o administrativo] --> B[Pedido y verificación de disponibilidad]
  B --> C{Stock disponible?}
  C -->|No| D[Reabastecer o informar faltante]
  C -->|Sí| E[Reserva o venta según proceso]
  E --> E1{Modalidad}
  E1 -->|Cliente externo / obra| F[Preparar materiales en depósito]
  E1 -->|Cuenta corriente personal| E2[Validar trabajador por DNI y tope del período]
  E2 -->|Rechazado| D
  E2 -->|Aprobado| E3[Anotar consumo en cuenta corriente] --> F
  F --> G[Control de cantidades y responsable]
  G --> H{Retiro o entrega?}
  H -->|Retiro| I[Constancia de retiro]
  H -->|Entrega| J[Asignar despacho y transporte]
  J --> K[Constancia de entrega]
  I & K --> L{Hay diferencia?}
  L -->|Sí| M[Incidencia y resolución autorizada]
  L -->|No| N[Confirmar movimiento de stock]
  M --> N
  N --> O[Conciliar pedido, despacho, factura y cobro]
  O --> P[Indicadores de stock, entregas y rentabilidad]
  P --> Q[Gerencia de unidad y consolidación]
  R[Compra o ingreso de materiales] --> S[Recepción y verificación] --> T[Movimiento de ingreso] --> B
```
Fotos o constancia digital [P]; estudiar si sustituyen WhatsApp o solo lo complementan. Cámara IP existente según relato: no integrar video continuo sin justificación. Definir momento exacto de reserva, egreso y reversión; no descontar dos veces. Stock insuficiente, devoluciones y entregas parciales requieren reglas.

## Hormigonera
```mermaid
flowchart TD
  A[Administrativo o responsable de producción] --> B[Pedido y volumen requerido]
  B --> C[Orden y fecha programada]
  C --> D[Receta o parámetros aprobados por técnico]
  D --> E[Estimar insumos y capacidad]
  E --> F{Insumos disponibles?}
  F -->|No| G[Solicitud de abastecimiento] --> E
  F -->|Sí| H[Autorizar producción]
  H --> I[Registrar lote, cantidades reales y responsable]
  I --> J[Control técnico y de calidad]
  J --> K{Conforme?}
  K -->|No| L[Incidencia y tratamiento definido por técnico]
  K -->|Sí| M[Despacho o suministro a obra]
  M --> N[Confirmar entrega y consumos]
  L --> O[Registrar merma o reproceso autorizado]
  O & N --> P[Conciliar costo real y teórico]
  P --> Q[Reportes de producción, rendimiento y margen]
  Q --> R[Gerencia y consolidación]
```
Recetas, dosificación, tolerancias, resistencia, unidades, balanzas y calibración [V]. El software no define mezclas estructurales ni reemplaza controles profesionales. Costos de transporte, energía, mano de obra, mantenimiento e indirectos se incluyen solo según modelo aprobado.

## Obras: resumen
```mermaid
flowchart TD
  A[Administrativo o jefe de obra] --> B[Presupuesto versionado]
  B --> C[Plan y etapas autorizadas]
  C --> D[Asignar personal, materiales y herramientas]
  D --> E[Ejecutar etapa]
  E --> F[Solicitar avance periódico]
  F --> G[Registrar avance, consumos, tiempos e incidencias]
  G --> H{Validación del responsable}
  H -->|Corregir| G
  H -->|Continuar| E
  H -->|Etapa completada| I[Verificar entregable y costos]
  I --> J{Quedan etapas?}
  J -->|Sí| D
  J -->|No| K[Cierre técnico y financiero]
  K --> L[Rentabilidad y desvíos para gerencia]
```
Ver [detalle de obras](03-obras.md).

## Personal, cuenta corriente y liquidación
```mermaid
flowchart TD
  A[RRHH o administrativo de constructora] --> B["Alta rápida: nombre, DNI, edad, oficio y plazo (semana, quincena o mes)"]
  B --> C[Asignar categoría por oficio y tarifa de paga]
  C --> D[Publicar en padrón compartido como cliente habilitado]
  D --> E[Neo Market: compras anotadas en cuenta corriente]
  D --> F[Corralón: retiros anotados en cuenta corriente]
  E & F --> G[Acumular saldo del período vigente por trabajador y unidad]
  G --> H{Cierre del plazo de pago}
  H -->|Semana / quincena / mes| I[Calcular haber según oficio y asistencia aprobada]
  I --> J[Consolidar deudas en Neo Market y Corralón]
  J --> K{Saldo cubre los descuentos?}
  K -->|Sí| L[Descontar consumos de la paga y calcular neto restante]
  K -->|No| M[Incidencia y regla de saldo remanente autorizada]
  M --> L
  L --> N[Pagar únicamente el neto restante al trabajador]
  L --> O[Compensar internamente y dejar cuentas corrientes en 0]
```

```mermaid
sequenceDiagram
  participant T as Trabajador
  participant U as Neo Market o Corralón
  participant S as Sistema (Padrón y CC)
  participant L as Liquidación Constructora
  L->>S: Alta con nombre, DNI, edad, oficio y plazo de pago
  S-->>U: Trabajador habilitado como cliente de cuenta corriente
  T->>U: Retira mercadería o materiales anotados (DNI)
  U->>S: Validar habilitación, plazo activo y tope
  S-->>U: Autorizado: registrar cargo en cuenta corriente
  Note over U,S: Saldo abierto durante la semana, quincena o mes
  L->>S: Cierre de período: consultar haberes por oficio y saldos CC
  S-->>L: Detalle de consumos Neo Market y Corralón
  L->>S: Registrar liquidación (haber - descuentos)
  L->>T: Pagar saldo neto restante
  S-->>U: Cancelar deuda y dejar cuenta corriente en 0
```
El límite de crédito por período, el tratamiento de consumos que excedan la paga, las bajas anticipadas y el encuadre laboral/fiscal del descuento en recibo quedan sujetos a validación con contador y asesor laboral en Sprint 0. No mezclar cobranzas de clientes externos con compensaciones internas de personal.

## Transferencias entre unidades o proyectos
```mermaid
sequenceDiagram
  participant A as Solicitante destino
  participant S as Sistema
  participant B as Responsable origen
  participant R as Receptor destino
  participant G as Gerencia
  A->>S: Solicitud identificada
  S->>B: Validar disponibilidad y permiso
  alt Aprobada
    B->>S: Aprobar y preparar
    B->>S: Confirmar salida
    S->>R: Notificar en tránsito
    R->>S: Confirmar cantidad y estado recibidos
    alt Diferencia
      S->>G: Incidencia pendiente de conciliación
    else Conforme
      S->>S: Consolidar transferencia sin duplicar existencias
    end
  else Rechazada
    B->>S: Motivo y cierre
  end
```
Para herramientas registrar identidad individual cuando aplique; materiales por cantidad/unidad. Transferencias económicas internas y ventas entre sociedades requieren tratamiento contable distinto; confirmar CUIT y precios de transferencia. No eliminar facturas legales en la contabilidad de origen; consolidar solo con reglas acordadas.

## Facturación y conciliación (si se integra)
```mermaid
flowchart TD
  A[Venta confirmada] --> B[Registro fiscal pendiente]
  B --> C[Validación de datos y reglas aprobadas]
  C --> D[Adaptador de facturación autorizado]
  D --> E{Resultado}
  E -->|Autorizada| F[Guardar identificador y comprobante]
  E -->|Rechazada| G[Incidencia corregible]
  E -->|Timeout o incierto| H[Consultar estado antes de reintentar]
  H --> E
  G --> C
  F --> I[Conciliar contra venta y cobro]
  I --> J[Reporte de diferencias]
```
ARCA, contingencia, puntos de venta, comprobantes, impuestos y conciliación de medios de pago: validar con contador y documentación oficial antes de implementar. Nunca generar ventas ficticias ni cambiar una factura autorizada; usar mecanismos válidos de corrección.

## Convergencia gerencial
```mermaid
flowchart LR
  A[Ventas y caja] --> E[Datos normalizados por unidad]
  B[Stock y despacho] --> E
  C[Producción y costo] --> E
  D[Avance y recursos de obra] --> E
  P[Personal, pagos y compensación CC] --> E
  E --> F{Calidad y conciliación}
  F -->|Rechazo| G[Incidencias y responsable]
  G --> E
  F -->|Aprobado| H[Modelo de reportes]
  H --> I[Resultado por unidad]
  H --> J[Caja y movimientos internos]
  H --> K[Margen y costos por obra]
  H --> L[Alertas y stock]
  H --> M[Fecha de actualización y cobertura]
  I & J & K & L & M --> N[Panel de dirección]
```
Mostrar fuente, corte, última sincronización y diferencias pendientes. Distinguir liquidez, ingresos, utilidad, costo de venta y transferencias internas; no sumar ventas internas como ingresos externos consolidados. Verificar contra cierres y contador.
