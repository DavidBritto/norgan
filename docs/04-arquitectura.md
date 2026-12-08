# 04 — Arquitectura candidata [P]

## Decisión inicial
Monolito modular con API versionada, interfaz web adaptable (PWA si offline aporta valor), PostgreSQL transaccional, trabajador asíncrono y almacenamiento de objetos. No prescribir lenguaje hasta evaluar habilidades, integraciones y equipos; Python puede reutilizar componentes existentes si se auditan. No comenzar con microservicios, Kubernetes, data lake ni IA obligatoria. Separar dominios desde el código y extraer servicios solo por necesidad medida. PostgreSQL se propone por transacciones, integridad, conciliación y consultas; NoSQL no es intrínsecamente más rápido y se evalúa solo por patrón de acceso.

```mermaid
flowchart TD
  U[Usuarios con rol y unidad] --> W[Web adaptable]
  W --> A[API y autorización por recurso]
  subgraph MOD[Backend modular]
    A --> M[Comercio]
    A --> C[Corralón y logística]
    A --> H[Producción]
    A --> O[Obras y herramientas]
    A --> P[Personal y cuentas corrientes]
    A --> T[Transferencias y conciliación]
    A --> R[Consulta gerencial]
  end
  M & C & H & O & P & T --> DB[(PostgreSQL: dominios separados)]
  DB --> OB[Outbox transaccional]
  OB --> Q[Cola y trabajador asíncrono]
  Q --> PR[(Modelo de lectura y agregados)]
  PR --> R
  EX[Sistemas vigentes y dispositivos] --> AD[Adaptadores API o CSV]
  AD --> A
  Q --> DL[Cola de errores y reintentos]
  A --> OBJ[(Adjuntos privados)]
  A & Q --> LOG[Auditoría, métricas y alertas]
```

Bases/esquemas por unidad o ámbito según aislamiento jurídico y operativo. En un PostgreSQL compartido, claves de unidad obligatorias, restricciones compuestas, autorización en servidor y RLS como defensa adicional (pruebas de aislamiento, rol de app sin bypass). Si aislamiento contractual exige bases separadas, adaptar. No permitir escrituras directas entre módulos; interfaces explícitas. Gerencia consume vistas/agregados, no modifica transacciones. Separar datos sensibles de asistencia. Identidad, catálogos, unidades de medida y monedas comunes solo cuando estén aprobados.

## Modelo conceptual mínimo
Ver desagregación por módulo, núcleo transversal y fronteras externas en [04b-modelo-datos.md](04b-modelo-datos.md), y los estándares transversales de escalabilidad, seguridad y velocidad en [04c-estandares-diseno.md](04c-estandares-diseno.md).

```mermaid
erDiagram
  UNIDAD ||--o{ SEDE : contiene
  USUARIO ||--o{ ASIGNACION_ROL : tiene
  UNIDAD ||--o{ ASIGNACION_ROL : delimita
  UNIDAD ||--o{ MOVIMIENTO : registra
  UNIDAD ||--o{ PROYECTO : gestiona
  OFICIO ||--o{ PERSONAL : categoriza
  PERSONAL ||--|| CUENTA_CORRIENTE : habilita
  UNIDAD ||--o{ CONSUMO_CC : origina
  CUENTA_CORRIENTE ||--o{ CONSUMO_CC : acumula
  PERSONAL ||--o{ LIQUIDACION_PAGA : liquida
  LIQUIDACION_PAGA ||--o{ CONSUMO_CC : salda_en_cero
  PROYECTO ||--o{ PRESUPUESTO_VERSION : posee
  PROYECTO ||--o{ ETAPA : planifica
  ETAPA ||--o{ AVANCE : registra
  ETAPA ||--o{ ASIGNACION_RECURSO : requiere
  RECURSO ||--o{ ASIGNACION_RECURSO : asignado
  RECURSO ||--o{ EVENTO_USO : registra
  UNIDAD ||--o{ TRANSFERENCIA : origina
  TRANSFERENCIA ||--o{ EVENTO_TRANSFERENCIA : traza
  UNIDAD ||--o{ EVENTO_INTEGRACION : emite
```
No es esquema físico. Definir destino de transferencia, trazabilidad por ID, moneda y decimal exacto, zonas horarias (persistencia UTC, vista local), inventario por sede, costos versionados y reglas de anulación; historiales inmutables con correcciones compensatorias. Evitar operaciones destructivas. Cada evento incluye event_id, source, unit_id, entity_id, version, occurred_at, received_at, schema_version, correlation_id y payload mínimo; idempotencia por fuente+ID; validación y cuarentena. Versionar contratos y pruebas de compatibilidad. No exportar datos personales innecesarios.

## Alternativas de despliegue
```mermaid
flowchart LR
  subgraph SITE[Sede con operación offline requerida]
    UI[Terminal o dispositivo] --> EDGE[Servicio local o cola persistente]
    EDGE --> LDB[(Datos locales mínimos)]
    LDB --> SYNC[Sincronizador autenticado]
  end
  subgraph CLOUD[AWS candidato]
    GW[Entrada HTTPS] --> APP[API en contenedores]
    APP --> DB[(RDS PostgreSQL)]
    APP --> S3[(S3 privado)]
    APP --> Q[SQS si se justifica]
    Q --> WORK[Trabajador]
    WORK --> DB
    APP & WORK --> OBS[CloudWatch]
    DB --> BK[Backups y recuperación]
  end
  SYNC -->|TLS, idempotencia, reintentos| GW
  WEB[Usuarios con conectividad] --> GW
  MG[Gerencia] --> GW
```
- Nube: opción preferente si conectividad y costos cumplen. ECS/Fargate o EC2 (comparar operación), RDS, S3, CloudWatch; identidad administrada o IdP elegido, Secrets Manager/KMS cuando aplique. ALB o entrada equivalente, VPC, DB privada. SQS y EventBridge solo si la carga lo requiere. Alternativa Lambda/API Gateway para procesos intermitentes si encaja; no mezclar sin justificación.
- Híbrido: solo sedes con necesidad de continuidad o dispositivos LAN; servidor local con UPS, soporte y cola persistente, AWS como plano central. Definir dueño de cada dato y reglas de conflicto. Nunca replicación bidireccional indiscriminada. Un inventario global offline no se promete: asignar stock local/reservas o restringir operaciones que no se puedan validar. Facturación offline según reglas fiscales vigentes.
- Local: viable si infraestructura, red, backup externo, acceso gerencial seguro y responsable TI existen; no abrir DB a Internet. Comparar TCO y recuperación. No depende únicamente de volumen de datos: también continuidad, conectividad, latencia, privacidad, costo, habilidades y dispositivos.

## Reportes
Inicio con consultas indexadas, agregados por período y unidad y exportes CSV; separar consultas de reportes de las rutas críticas. Réplica de lectura o almacén analítico únicamente con evidencia de carga; refresco incremental, cortes y reconciliación. Datos históricos de sistemas legados: preservar fuente, mapear IDs, pruebas de totales y migración reversible. Gerencia recibe estado de frescura, no falsa visión en tiempo real.
