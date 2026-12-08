# 09b — Plan de infraestructura AWS (global y por módulo) y demanda técnica [P]

Plan de infraestructura alineado con [04-arquitectura.md](04-arquitectura.md), [04c-estandares-diseno.md](04c-estandares-diseno.md), [09-aws-mcp.md](09-aws-mcp.md) y [09c-costos-y-servicios-nuevos.md](09c-costos-y-servicios-nuevos.md), validado contra disponibilidad regional y guías de arquitectura vía **AWS MCP**.

> **Estado**: propuesta técnica sin despliegue ni cotización final. No se crearon recursos ni se asumen volúmenes reales hasta medirlos en Sprint 0.

## 1. Hallazgos previos y disponibilidad verificada

- **Regiones evaluadas (AWS MCP `get_regional_availability`)**: tanto `sa-east-1` (São Paulo) como `us-east-1` (N. Virginia) tienen disponibilidad confirmada (`isAvailableIn`) para `AWS::ECS::Service`, `AWS::RDS::DBInstance`, `AWS::RDS::DBProxy`, `AWS::SQS::Queue`, `AWS::S3::Bucket`, `AWS::ElastiCache::ReplicationGroup`, `AWS::Cognito::UserPool` y `AWS::Events::EventBus`. La elección final depende de latencia medida desde las sedes vs. TCO en Pricing Calculator.
- **Base fiscal reutilizable (`/home/david/git/facturita`)**: proyecto Python `>=3.13` (`uv`, `pydantic`, `zeep`, `cryptography`) con generación de clave RSA/CSR (`cert.py`, `cli.py`) y autenticación WSAA ante ARCA (`wsaa.py`). Falta implementar emisión de comprobantes (WSFE), adaptación a venta de mostrador (Neo Market) y depósito por SKU (Corralón). No existe `/git/MiQr` en el entorno local.

---

## 2. Infraestructura global (plataforma compartida)

```mermaid
flowchart TB
  U[Web / PWA / Cajas / Edge] -->|HTTPS TLS| CF[CloudFront + WAF]
  CF --> ALB[ALB en VPC pública]
  COG[Amazon Cognito + MFA] -.->|JWT por usuario y unidad| ALB
  ALB --> ECS[ECS Fargate: API Monolito Modular]
  ECS --> VAL[(ElastiCache Valkey)]
  ECS --> PROXY[RDS Proxy]
  PROXY --> RDS[(RDS PostgreSQL Multi-AZ + RLS)]
  ECS --> S3[(S3 Privado + KMS)]
  ECS --> SEC[Secrets Manager: DB y certs ARCA]
  RDS -->|Outbox| SQS[SQS + DLQ]
  EB[EventBridge Scheduler] --> SQS
  SQS --> WRK[ECS Fargate Workers]
  WRK --> PROXY
  WRK --> S3
  ECS & WRK --> OBS[CloudWatch + CloudTrail + Budgets]
  GH[GitHub Actions OIDC] -.->|Deploy IaC sin claves fijas| ECS
```

### Estándares globales (Well-Architected + AWS MCP)
- **Red y seguridad**: VPC privada para ECS Fargate, RDS y ElastiCache; subredes públicas solo para ALB/NAT. Secrets Manager con rotación para DB y resguardo cifrado (KMS) de certificados ARCA. CI/CD con GitHub Actions vía OIDC.
- **Base de datos y caché**: RDS PostgreSQL con **RLS por `unit_id`**, backups automáticos + PITR, y **RDS Proxy** para multiplexar conexiones y reducir failover a `<1 s`. **ElastiCache (Valkey)** con timeouts cortos (`100–500 ms`) y fallback a DB ante fallos.
- **Asincronía**: `SQS` + `DLQ` para desacoplar procesos externos/pesados y escalar workers por profundidad de cola; `EventBridge` para disparos horarios y cierres de período.

---

## 3. Demanda técnica supuesta (escenarios de partida)

| Perfil | Usuarios concurrentes | Operaciones transaccionales pico | Eventos/día estimados | Adjuntos (fotos/remitos) |
|---|---:|---:|---:|---:|
| **Piloto (1–2 módulos)** | 10–15 | ~5–10 req/s | ~2.000 | ~50 MB/día |
| **Operación (todas las unidades)** | 40–60 | ~25–40 req/s | ~10.000 | ~200 MB/día |
| **Crecimiento / Picos** | 100+ | ~80–120 req/s | ~50.000 | ~1 GB/día |

*Nota: los picos reales se concentran en horarios de caja (Market), despacho matutino (Corralón), ticks horarios (Obras) y cierre semanal/quincenal/mensual (Liquidación).*

---

## 4. Infraestructura y demanda por módulo

| Módulo | Perfil de demanda técnica | Servicios AWS asignados | Estrategia de resiliencia y velocidad |
|---|---|---|---|
| **Comercio (Neo Market)** | Alta sensibilidad a latencia en caja (`p95 < 500 ms`); ráfagas en hora pico; dependencia externa de ARCA (`facturita`). | ECS Fargate (API mostrador) + Valkey (catálogo/precios) + SQS `cola-fiscal-arca` + Secrets Manager (`.crt`/`.key` ARCA). | La venta en caja confirma stock local y encola facturación ARCA en SQS; si ARCA da timeout, no frena la fila. |
| **Corralón y Logística** | Concurrencia media; reservas ACID de stock por SKU/depósito; carga frecuente de fotos de remitos/entregas. | ECS Fargate + RDS PostgreSQL (reservas/despachos) + S3 (URLs prefirmadas directas desde cliente) + Edge/cola local solo si sede tiene red inestable. | Subida directa a S3 evita saturar workers API con binarios; reservas idempotentes evitan doble descuento. |
| **Producción (Hormigonera)** | Bajo volumen transaccional por lotes; alta criticidad de integridad en recetas y consumos de insumos. | ECS Fargate + RDS PostgreSQL + SQS (eventos de consumo hacia Corralón/Transferencias). | Recetas versionadas inmutables y conciliación asíncrona de mermas/costos sin bloquear planta. |
| **Obras y Herramientas** | Ráfagas horarias predecibles (ej. 20 etapas × 8h); conectividad intermitente en obra; fotos de avance. | EventBridge Scheduler (disparo horario) + ECS Workers + S3 (adjuntos) + PWA offline-first. | Captura local cifrada en dispositivo ante falta de red; sincronización idempotente al reconectar. |
| **Personal y Cuentas Corrientes** | Lecturas muy frecuentes desde Market/Corralón (validar DNI y tope); picos puntuales en liquidación semanal/quincenal/mensual. | Valkey (caché de estado habilitado y saldo disponible) + RDS PostgreSQL (ACID `CONSUMO_CC` y `LIQUIDACION_PAGA`) + SQS (compensación interna). | Invalidación de caché al anotar consumo; transacción ACID única al liquidar, pagar neto y dejar CC en `0`. |
| **Transferencias, Conciliación y Gerencia** | Procesamiento continuo en segundo plano; consultas analíticas pesadas al cierre del día/mes. | ECS Workers (consumidores de `OUTBOX_EVENTO` en SQS + DLQ) + vistas materializadas en RDS (réplica de lectura solo si hay evidencia de carga). | Cero consultas pesadas sobre tablas transaccionales de caja; tablero muestra frescura de datos explícita. |
