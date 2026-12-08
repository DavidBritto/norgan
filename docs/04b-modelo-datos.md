# 04b — Modelo de datos por módulo y fronteras externas [P]

Este documento desagrega el modelo conceptual mínimo de [04-arquitectura.md](04-arquitectura.md) en dominios independientes dentro del monolito modular (ADR-001/ADR-002).

## Regla de aislamiento entre módulos
1. Cada módulo es dueño exclusivo de su esquema/tablas en PostgreSQL; **no existen escrituras directas entre módulos** ni claves foráneas cruzadas que acoplen ciclos de vida.
2. Los vínculos entre módulos y con sistemas externos se resuelven por **identificadores lógicos** (`unit_id`, `personal_id`, `documento_id`, `correlation_id`), **interfaces de aplicación explícitas** y **eventos en `OUTBOX_EVENTO`**.
3. Toda corrección financiera o de stock es **compensatoria e inmutable** (sin `DELETE` ni sobreescritura silenciosa de historia).

---

## 1. Núcleo transversal y entidades externas a los módulos

### Núcleo transversal (compartido por el plano de plataforma)
- `UNIDAD`: identidad jurídica/CUIT y tipo (`market`, `corralon`, `hormigonera`, `constructora`).
- `SEDE` / `DEPOSITO`: ubicación física perteneciente a una `UNIDAD`.
- `USUARIO` y `ASIGNACION_ROL`: identidad de acceso y permisos acotados por `UNIDAD`, `SEDE` y `PROYECTO`.
- `ADJUNTO`: referencia a objetos privados (fotos de remito, comprobantes) en almacenamiento de objetos.
- `AUDITORIA`: traza inmutable (`actor`, `acción`, `unidad`, `antes/después`, `fecha`, `motivo`).
- `OUTBOX_EVENTO`: cola transaccional para propagar eventos de dominio con `event_id`, `source`, `unit_id`, `entity_id`, `version`, `occurred_at`, `schema_version` y `correlation_id`.

### Entidades externas al sistema
- `CLIENTE_EXTERNO`: comprador común de Neo Market o Corralón (separado del padrón interno de personal).
- `PROVEEDOR`: abastecedor de mercadería, áridos, cemento o herramientas.
- `ARCA` / `ADAPTADOR_FISCAL`: servicio externo de autorización de comprobantes legales.
- `SISTEMA_LEGADO_MARKET`: POS existente en Neo Market (si se integra por exporte/API según ADR-003).
- `MEDIO_PAGO_EXTERNO`: pasarelas QR, transferencias y tarjetas.
- `DISPOSITIVO_ASISTENCIA`: reloj/lector local en obra; nunca envía plantillas biométricas crudas, solo evento mínimo (`personal_id`, `timestamp`, `tipo`, `sede`).

---

## 2. Modelos Entidad-Relación por módulo

### A. Comercio (Neo Market)
Dueño de turnos de caja, ventas, stock comercial y conciliación POS/fiscal. Referencias externas: `CLIENTE_EXTERNO`, `SISTEMA_LEGADO_MARKET`, `ARCA` y módulo **Personal y Cuentas Corrientes** (cuando la venta es anotada).

```mermaid
erDiagram
  TURNO_CAJA ||--o{ VENTA : agrupa
  TURNO_CAJA ||--|| CIERRE_TURNO : genera
  PRODUCTO_MARKET ||--|| STOCK_MARKET : controla
  VENTA ||--|{ DETALLE_VENTA : contiene
  PRODUCTO_MARKET ||--o{ DETALLE_VENTA : incluido_en
  VENTA ||--|{ PAGO_VENTA : cobra_con
  VENTA ||--o| COMPROBANTE_FISCAL : emite
```

### B. Corralón y Logística
Dueño de depósitos, reservas, despachos y entregas. Referencias externas: `PROVEEDOR`, `CLIENTE_EXTERNO`, **Obras** / **Hormigonera** (por transferencias o consumos internos) y **Personal y Cuentas Corrientes** (retiros anotados).

```mermaid
erDiagram
  DEPOSITO ||--o{ STOCK_DEPOSITO : almacena
  INGRESO_COMPRA ||--|{ STOCK_DEPOSITO : incrementa
  PEDIDO_CORRALON ||--|{ ITEM_PEDIDO : detalla
  ITEM_PEDIDO ||--o{ RESERVA_STOCK : reserva
  PEDIDO_CORRALON ||--o{ DESPACHO : origina
  DESPACHO ||--|| REMITO_ENTREGA : documenta
  REMITO_ENTREGA ||--o{ INCIDENCIA_ENTREGA : registra
```

### C. Producción (Hormigonera)
Dueño de recetas versionadas, órdenes, lotes, calidad y mermas. Consume insumos del Corralón/depósito y despacha a Obras o clientes externos mediante referencias lógicas.

```mermaid
erDiagram
  RECETA_VERSION ||--|{ COMPONENTE_RECETA : define
  RECETA_VERSION ||--o{ ORDEN_PRODUCCION : parametriza
  ORDEN_PRODUCCION ||--|{ LOTE_PRODUCCION : produce
  LOTE_PRODUCCION ||--|{ CONSUMO_INSUMO : consume
  LOTE_PRODUCCION ||--o{ CONTROL_CALIDAD : evalua
  LOTE_PRODUCCION ||--o{ MERMA_REPROCESO : ajusta
  LOTE_PRODUCCION ||--o{ DESPACHO_HORMIGON : entrega
```

### D. Obras y Herramientas
Dueño del proyecto, presupuesto versionado, etapas, seguimiento horario, herramientas y asistencia aprobada. **No liquida sueldos**: expone asistencia/horas aprobadas al módulo de Personal.

```mermaid
erDiagram
  PROYECTO ||--|{ PRESUPUESTO_VERSION : versiona
  PRESUPUESTO_VERSION ||--|{ PARTIDA_PRESUPUESTO : desglosa
  PROYECTO ||--|{ ETAPA : planifica
  ETAPA ||--o{ AVANCE_ETAPA : registra
  HERRAMIENTA ||--o{ ASIGNACION_HERRAMIENTA : asigna
  ETAPA ||--o{ ASIGNACION_HERRAMIENTA : utiliza
  ASIGNACION_HERRAMIENTA ||--o{ EVENTO_USO : traza
  ETAPA ||--o{ ASISTENCIA_APROBADA : imputa_horas
```

### E. Personal y Cuentas Corrientes
Dueño del padrón de constructora (alta ágil con `nombre`, `DNI`, `edad`, `oficio`, `plazo_pago`: semana/quincena/mes), escala por oficio, cuenta corriente compartida como cliente en Neo Market y Corralón, y liquidación que descuenta consumos, paga el neto y salda la cuenta en `0`.

```mermaid
erDiagram
  OFICIO ||--o{ PERSONAL : categoriza_y_tarifa
  PERSONAL ||--|| CUENTA_CORRIENTE : habilita_cliente
  CUENTA_CORRIENTE ||--o{ CONSUMO_CC : acumula_en_periodo
  PERSONAL ||--o{ LIQUIDACION_PAGA : liquida
  LIQUIDACION_PAGA ||--o{ CONSUMO_CC : descuenta_y_salda_cero
  LIQUIDACION_PAGA ||--o{ COMPENSACION_INTERNA : genera_credito_a_unidad
```

### F. Transferencias y Conciliación
Coordina movimientos internos entre unidades/obras sin duplicar existencias ni facturación legal, y centraliza incidencias de conciliación.

```mermaid
erDiagram
  TRANSFERENCIA ||--|{ DETALLE_TRANSFERENCIA : detalla
  TRANSFERENCIA ||--o{ EVENTO_TRANSFERENCIA : traza
  TRANSFERENCIA ||--o{ INCIDENCIA_CONCILIACION : abre_si_difiere
```

### G. Consulta Gerencial (Modelo de lectura / CQRS liviano)
Sin tablas transaccionales propias: materializa proyecciones de solo lectura alimentadas por `OUTBOX_EVENTO` para mostrar rentabilidad, caja consolidada, movimientos internos y frescura de datos (ADR-006).

```mermaid
erDiagram
  AGREGADO_DIARIO_UNIDAD ||--o{ MOVIMIENTO_INTERNO_CONSOLIDADO : separa_de_venta_externa
  COSTO_MARGEN_OBRA ||--o{ ESTADO_SINCRONIZACION : informa_frescura
```

---

## 3. Matriz de fronteras y contratos externos

| Módulo origen | Contrato / referencia externa | Destino | Propósito de aislamiento |
|---|---|---|---|
| **Neo Market / Corralón** | Consulta síncrona por `DNI` / `personal_id` + validación de tope; registra `CONSUMO_CC` con `origen_unidad_id` y `comprobante_id` | **Personal y CC** | Evita duplicar padrón de clientes/empleados y asegura cobro por compensación interna. |
| **Personal y CC** | Lee `ASISTENCIA_APROBADA` por período; emite `CuentaCorrienteSaldadaEnCero` y `COMPENSACION_INTERNA` | **Obras**, **Neo Market**, **Corralón**, **Gerencia** | Evita que Obras liquide haberes o que Market/Corralón cierren caja con deuda abierta. |
| **Hormigonera** | Solicitud y recepción de insumos vía `TRANSFERENCIA` | **Corralón** y **Obras** | Evita descontar dos veces cemento o áridos del mismo depósito. |
| **Comercio / Corralón** | `VENTA` / `DESPACHO` referencia `cliente_externo_id`, `proveedor_id` y `comprobante_fiscal_id` | **Externos (`ARCA`, `SISTEMA_LEGADO`)** | Aísla timeouts o caídas fiscales sin frenar la operación física. |
| **Todos los módulos** | Publican `OUTBOX_EVENTO` idempotente | **Consulta Gerencial** | Reportes consolidados con frescura explícita y cero escrituras sobre el origen. |
