# 04c — Estándares de diseño: escalabilidad, seguridad y velocidad [P]

Estándares técnicos transversales para todos los módulos del sistema, adaptando patrones de [system-design-primer](https://github.com/donnemartin/system-design-primer) (referencia citada: `DavidBritto/system-design-primer`) sin introducir complejidad prematura (ADR-001/ADR-002).

```mermaid
flowchart LR
  C[Cliente Web / PWA / Edge] -->|HTTPS + TLS| LB[Balanceador / Reverse Proxy]
  LB --> RL[Rate Limiting + Auth JWT/OIDC]
  RL --> API[API Stateless Modular]
  API -->|Lecturas calientes| CACHE[(Caché: catálogos, oficios, topes)]
  API -->|Transacciones ACID| POOL[Pool de conexiones]
  POOL --> DB[(PostgreSQL Primario)]
  DB -->|Replicación asíncrona solo si carga lo exige| RDB[(Réplica de lectura / Reportes)]
  DB --> OB[Outbox Transaccional]
  OB --> Q[Cola de mensajes + Backpressure]
  Q --> W[Workers Idempotentes]
  W --> RDB
  Q -->|Fallo persistente| DLQ[(Dead Letter Queue)]
  API -->|Adjuntos privados| OBJ[(S3 / URLs prefirmadas)]
```

---

## 1. Escalabilidad (crecer sin reescribir)

| Principio (`system-design-primer`) | Estándar aplicado en este proyecto | Cuándo se activa |
|---|---|---|
| **Stateless services & Horizontal scaling** | La API no guarda estado de sesión en memoria local; toda sesión/estado vive en token firmado + store/DB. Permite escalar contenedores detrás del balanceador. | Desde el piloto |
| **Load balancing & Reverse proxy** | Entrada única HTTPS con terminación TLS, health checks (`/health/live`, `/health/ready`) y compresión gzip/brotli. | Desde el piloto |
| **Database indexing & Connection pooling** | Índices compuestos por `(unit_id, fecha)` y claves de negocio (`dni`, `event_id`). Pool de conexiones (`PgBouncer` o pool acotado por instancia) para no saturar PostgreSQL. | Desde el piloto |
| **Asynchronism, Queues & Backpressure** | Tareas lentas (facturación ARCA, proyecciones gerenciales, notificaciones, procesamiento de fotos) van por `OUTBOX_EVENTO` -> cola -> workers con límite de concurrencia y `DLQ`. | Desde el piloto |
| **Read replicas & CQRS liviano** | Separar lecturas pesadas (panel gerencial, conciliaciones históricas) hacia vistas agregadas o réplica de lectura para proteger las transacciones de caja y despacho. | Solo con evidencia de carga |
| **Partitioning / Archiving** | Particionar por rango temporal (`occurred_at` mensual/anual) tablas de alto crecimiento (`AUDITORIA`, `EVENTO_USO`, `AVANCE_ETAPA`, `OUTBOX_EVENTO`) antes de considerar sharding. | En crecimiento |

---

## 2. Velocidad y baja latencia

- **Caché (`Cache-Aside` con TTL acotado)**: cachear datos de alta lectura y baja mutación — catálogos de productos, tarifas por `OFICIO`, permisos de `ASIGNACION_ROL` y estado/tope de `CUENTA_CORRIENTE`. Invalidación explícita por evento ante cambios de precio, oficio o consumo.
- **Consistencia adecuada al caso (Trade-off CAP/ACID)**:
  - **Consistencia fuerte (ACID en primario)**: caja, stock reservado/descontado, consumo de cuenta corriente, liquidación y puesta en `0`.
  - **Consistencia eventual acotada**: tablero gerencial, métricas de obra e indicadores de frescura (`ESTADO_SINCRONIZACION`).
- **Consultas sin N+1 y paginación por cursor**: toda lista operativa (ventas, movimientos, consumos CC, avances) usa paginación por cursor (`keyset`) y proyección mínima de columnas; prohibido `SELECT *` en endpoints críticos.
- **Presupuesto de latencia (alineado con [05-capacidad.md](05-capacidad.md))**: p95 `< 500 ms` en API transaccional simple; p95 `< 2 s` en consultas operativas; carga de adjuntos directa a S3 vía URL prefirmada para no bloquear workers de API.
- **CDN y caché HTTP para estáticos**: activos del frontend/PWA servidos con `Cache-Control` inmutable por hash de build.

---

## 3. Seguridad (defensa en profundidad)

- **Identidad y menor privilegio**:
  - Autenticación individual obligatoria (sin cuentas compartidas); MFA obligatorio para roles privilegiados (Dirección, Contabilidad, Admin TI, RRHH).
  - Autorización en dos capas: validación explícita en API por `(usuario, unidad, sede, obra, acción)` + **Row-Level Security (RLS)** en PostgreSQL por `unit_id` como defensa adicional, con rol de aplicación sin `BYPASSRLS`.
- **Protección de borde y abuso**:
  - HTTPS/TLS obligatorio en tránsito; cifrado en reposo en DB, backups y S3.
  - **Rate limiting** por IP y por usuario/token en login, consulta de padrón por DNI y endpoints públicos o de sincronización edge.
  - Validación estricta de esquemas en entrada (tipos, longitudes, decimales exactos para dinero/cantidades) y consultas parametrizadas contra SQL injection.
- **Idempotencia y anti-duplicación**:
  - Toda operación crítica (venta, consumo CC, liquidación, transferencia, sync offline) exige `Idempotency-Key` / `event_id` único por fuente para tolerar reintentos de red sin cobrar ni descontar dos veces.
- **Datos sensibles y adjuntos**:
  - Privacidad por diseño: sin plantillas biométricas en DB central (ADR-007); secretos en Secrets Manager/KMS (nunca en Git); logs estructurados sin PII sensible ni credenciales.
  - Adjuntos (remitos, fotos) en bucket privado con URLs prefirmadas de corta duración y verificación de permiso por unidad.
- **Auditoría e inmutabilidad**:
  - Registro de `AUDITORIA` para altas/bajas de personal, cambios de tarifa por `OFICIO`, ajustes de stock, anulaciones y liquidaciones con puesta en `0`.

---

## 4. Checklist de revisión por módulo antes de producción

1. **¿Tiene índices en sus claves de consulta y `unit_id`?** (sin full-table scans en rutas de caja/despacho).
2. **¿Las operaciones mutantes críticas son idempotentes y ACID?**
3. **¿Los procesos lentos o externos (`ARCA`, reportes, fotos) están desacoplados con cola, reintentos con backoff + jitter y `DLQ`?**
4. **¿El módulo respeta RLS / aislamiento por unidad y no escribe en tablas ajenas?**
5. **¿Tiene métricas mínimas (latencia p95, tasa de error, lag de cola/sync) y pruebas de permisos cruzados?**
